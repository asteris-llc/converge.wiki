- [Value Passing as a Template Language Construct](#value-passing-as-a-template-language-construct)
  - [Cross-Referencing (prepare time)](#cross-referencing-(prepare-time))
  - [Read-effect References (check time)](#read-effect-references-(check-time))
  - [Effect References (apply time)](#effect-references-(apply-time))
- [Value-Passing Semantics](#value-passing-semantics)
  - [Call Count and Ordering Guarantees](#call-count-and-ordering-guarantees)
  - [Side Effects](#side-effects)
  - [Unresolvable Nodes](#unresolvable-nodes)
- [Value Passing Internals:](#value-passing-internals:)


# Value Passing as a Template Language Construct<a id="orgheadline4"></a>

Value passing will be handled at Preparer time during template
execution through the use of functions that allow access into
module-specific structures.  Value-passing can take one of three forms
as described in the sections below:

## Cross-Referencing (prepare time)<a id="orgheadline1"></a>

Cross-referencing functions similar to parameters in that it allows
access to fields of a node that are defined within the module.  For
example in [xref example](#orgtarget1) we access the destination of
`file.content.config` which is a statically accessible value that will
be available at `prepare` time.

<a id="orgtarget1"></a>

```hcl
file.content "config" {
  destination = "/etc/config/config.conf"
  contents = "config file data"
}

task {
  check = "[[ -f output]]"
  apply = "echo -n 'filename: {{xref `file.content.config.destination`}}' | tee -a output"
}
```

## Read-effect References (check time)<a id="orgheadline2"></a>

Read-effect references are values that can only be computed at runtime
but whose computation does not have an affect on the running system.
These are values that can be checked during planning and a referenced
with the `load` function [as show below](#orgtarget2).

<a id="orgtarget2"></a>

```hcl
param "iface" {
  default = "en0"
}

task "ipaddr" {
  query = "ifconfig {{param `iface`}} | grep 'inet\W' | awk '{print $2}'"
}

file.content "address" {
  destination="myaddress"
  content="{{load `task.once.ipaddr.stdout`}}"
}
```

## Effect References (apply time)<a id="orgheadline3"></a>

Effect references are values that are only available after an
effectful operation has been completed.  They are accessible with the
`results` function as shown below.

\#+name <a id="orgtarget3"></a>

```hcl
task "effectful" {
  check = "[[ -f random.md5 ]]"
  apply = "dd if=/dev/random bs=512 count=1 2>/dev/null | md5 > random.md5"
}

file.content "checksum" {
  destination = "/etc/checksums/{{results `task.effectful.stdout`}}"
  content = "{{results `task.effectful.stdout`}}"
}
```

# Value-Passing Semantics<a id="orgheadline8"></a>

## Call Count and Ordering Guarantees<a id="orgheadline5"></a>

Any call to \`xref\`, \`load\`, or \`results\` will be memoized for the
duration of the execution.  For calls to \`xref\` and \`load\` where work
may be done in \`Query\`, \`Check\`, or \`Apply\` the calls will be made
during normal graph execution.  Values are not lazily evaluated.

## Side Effects<a id="orgheadline6"></a>

Calls to \`xref\` and \`load\` are assumed to be free of side-effects and
may be executed during health checks or planning.  Calls to \`results\`
are assumed to be effectful and will not be evaulated execpt during
calls to \`apply\`.

## Unresolvable Nodes<a id="orgheadline7"></a>

All nodes are considered unresolvable at load time.  A node will be
resolvable if all of it's value dependency calls are resolvable at the
current operation level. [The table below](#orgtarget4) outlines which converge
operations support value reference types.

\#+name <a id="orgtarget4"></a>

<table border="2" cellspacing="0" cellpadding="6" rules="groups" frame="hsides">
<caption class="t-above"><span class="table-number">Table 1:</span> Converge calls and associated defined behavior for value passing</caption>

<colgroup>
<col  class="org-left" />

<col  class="org-left" />

<col  class="org-left" />

<col  class="org-left" />
</colgroup>
<thead>
<tr>
<th scope="col" class="org-left">&#xa0;</th>
<th scope="col" class="org-left">`xref`</th>
<th scope="col" class="org-left">`load`</th>
<th scope="col" class="org-left">`results`</th>
</tr>
</thead>

<tbody>
<tr>
<td class="org-left">`healthcheck`</td>
<td class="org-left">defined</td>
<td class="org-left">defined</td>
<td class="org-left">undefined</td>
</tr>


<tr>
<td class="org-left">`plan`</td>
<td class="org-left">defined</td>
<td class="org-left">defined</td>
<td class="org-left">undefined</td>
</tr>


<tr>
<td class="org-left">`apply`</td>
<td class="org-left">defined</td>
<td class="org-left">defined</td>
<td class="org-left">defined</td>
</tr>


<tr>
<td class="org-left">`graph`<sup><a id="fnr.1" class="footref" href="#fn.1">1</a></sup></td>
<td class="org-left">defined<sup><a id="fnr.1.100" class="footref" href="#fn.1">1</a></sup></td>
<td class="org-left">defined<sup><a id="fnr.1.100" class="footref" href="#fn.1">1</a></sup></td>
<td class="org-left">defined<sup><a id="fnr.1.100" class="footref" href="#fn.1">1</a></sup></td>
</tr>
</tbody>
</table>

The system behavior with relation to undefined nodes are shown as follows:

-   **`healthcheck`:** Healthcheck will evaluate `xref` and `load`
           calls. Any unresolvable nodes will be put in a warning state.
-   **`plan`:** Plan will evaluate `xref` and `load` calls.  Effectful
    dependencies from `results` will be displayed as unresolvable
    as show in [Ex 1](#orgtarget5).
-   **`apply`:** Because apply will perform effectful operations all
    value passing functions are supported.
-   **`graph`:** Nodes are displayed irrespective of references, but
    edges are shown for value passing dependencies.

\#+name <a id="orgtarget5"></a>

    root/file.content.checksum output:  Unresolvable
    
    Summary: 0 errors, 1 changes
    1 node(s) depend on effectful results and may change

# Value Passing Internals:<a id="orgheadline9"></a>

This section describes the internal implementation of value passing
with an emphasis on understanding the requirements to support value
passing at the per-module level.
