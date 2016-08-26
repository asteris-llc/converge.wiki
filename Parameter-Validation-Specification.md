# Converge Parameter Validation: a functional specification

This func spec describes how param validation works at three times in the
future: our first release, six months from now, and a year from now.

## Demo & First Release

### Overview

The param configuration allows users to declare values that are:

- immutable, as in, they will not be altered during converge operations
- easily referenced in other parts of your converge configuration, using the `param` keyword

Params are configured in an HCL block, with the following fields: default,
type, and either rule or rules. All of these are optional.

- `default`: if this is not included, then the user must provide a value
  elsewhere, either in another part of the hcl file, cli args, or env vars
- `type`: the value must either be `string` or `int`. If this is not provided,
  its value is inferred from default, or it's set to `string`.
- rule: this is a constraint on what values are considered valid. This is a
  block, and you provide an expression, with either the `must` or `warn` field,
  and an error message, in `err`
  - `must` field
    This rule _must_ pass validation. If it fails, then the current converge
    command is aborted, and returns 2. Changes will NOT be applied.
  - `warn` field
    This rule can pass validation with permission. If it fails, then the
    current converge command returns 1, and shows the error message. The user
    is prompted, and can override the rule.

  **NOTE**: this is mutually exclusive with rules
- rules: this takes a list of strings. Each string is treated like a "must"
  rule, which a sensible err message. All the rules must pass for this param to
  be valid.

  **NOTE**: this is mutually exclusive with rule

### Param types: string and int

#### string

This is the default type for parameters.

Functions available in rules:

| Name    | Description                                                                |  Rule Example                   |
| ------- | -------------------------------------------------------------------------- | ------------------------------- |
| `len`   | Counts number of chars in the string, returns an int                       | `len |  ne 4`                   |
| `empty` | this is a shorthand for `len |  eq 0`                                      | `len |  not empty`              |
| `oneOf` | checks the value for membership in a space-separated list of other strings | `oneOf apple blackberry cherry` |
| `notIn` | this is a shorthand for `not oneOf`                                        | `notIn lions tigers bears`      |

#### int

This is the first type added to parameters. Like `string`, this type can be
inferred from the default value.

Functions available in rules:

| Name     | Description                                 | Rule Example   |
| -------- | ------------------------------------------- | -------------- |
| `min`    | is the same as `param.Value >= arg`         | `min 45`       |
| `max`    | is the same as `param.Value <= arg`         | `max 8`        |
| `range`  | this is shorthand for `and (min x) (max y)` | `range 4 12`   |
| `isEven` | is the same as `param.Value % 2 == 0`       | `len | isEven` |
| `isOdd`  | this is shorthand for `not isEven`          | `len | isOdd`  |

### Examples

These snippets should validate:

```
param "name" { }
# type is string

param "quorum" {
    type = int

    rule "odd-number" {
        warn = "isOdd"
        err = "use an odd number of nodes for fault tolerance"
    }

    rule "whole-number" {
        must = "min 1"
        err = "you have to have at least one control node!"
    }
}

param "blocksize" {
    default = 128,
    # type is inferred from default
    rules = [
        "range 50 512",
    ]
}

param "hostname" {
    # type defaults to string
    rules = [
        "len | range 5 25",
    ]
}

param "cipher" {
    rules = [
        "oneOf Rijndael Serpent Twofish",
        "notIn DES Blowfish",
    ]
}


```


Along with params that don't pass validation, these snippets will fail with
additional errors:

```
# this throws an error:
# "float32 is an unsupported type.
# Use one of these instead:
# {{list of supported types}}"
param "unsupported_type" {
    type = float32,
    rules = [
        "isEven",
        "range 1 34",
    ]
}

# this throws an error:
# "isPrime is an unsupported extension for type int.
# Use one of these instead:
# {{list of supported extensions}}"
param "unsupported_extension" {
    default = 7,
    type = int,
    rule "check for primes" {
        must = "isPrime",
        err = "primes are magical"
    }
}
```

#### Implementation Notes for later

The expression is
  injected into a validation template, which is then rendered with the value of
  the param. If the template renders a truthy string and no errors, then the
  param is valid.  Otherwise, it is invalid, and an error is returned with the
  text from err.  The validation template checks the type of the value first
  automatically.
Validate takes a list of strings and injects them into this template:

```
{{ . | $expression }}
```

Because of how values are piped between expressions in go templates, function
calls in expressions take the provided value as their last argument. (aside: we
should have an internal function for rearranging these for other funcs.) Each
validation returns an error value. If a validation returns nil, then it is
valid.

## Future Work

This is what the syntax will look like in future versions. Most of the work
will go to adding new types and extensions for them.


| Type      | Inferred? | What it represents                                                           |
| --------- | --------- | ---------------------------------------------------------------------------- |
| decimal   | yes       | floating point numbers and percentages                                       |
| ipv4      | no        | IPv4 addresses                                                               |
| ipv6      | no        | IPv6 addresses                                                               |
| CIDR      | no        | CIDR subnet notation                                                         |
| blocksize | no        | storage capacity, in either number + unit (8MiB) or percentage of disk space |

### HCL Examples

These are valid:

```
param "dns_server" {
    default = 8.8.8.8
    type = ipv4
    # validation is implicit
}

param "vm_size" {
    default = 128MiB,
    type = blocksize,
    rules = [
        "range 50MiB 512MiB",
    ]
}
```

The same invalidations apply from the [Demo](#demo--first-release). The list
of valid types and extensions for those types would be added to the list
output.

This is an example that assumes that there is some way to load in third-party modules

```
param.ruleset "gpg_key" {
    # this assumes some loading/registering process for 3rd party code
    type = custom.GpgKey
    # $param is the value passed into the ruleset
    rule "passphrase_protected" {
        must = "custom.isPassphraseProtected $param"
        msg = "gpg key is not passphrase protected"
    }
    rule "is_signed_by_Bob" {
        must = "custom.isSignedBy $param {{param `fingerprint.bob`}}"
        msg = "Bob did not sign this key!"
    }

}

param "public_key" {
    rules = [
        "ruleset gpg_key {{file `key`}}
    ]
}
```

Users defining their own validators and types will have to write those error
messages. However, all of their messages will be prepended with "The module
loaded at line X did this..."
