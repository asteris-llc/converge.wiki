# Converge Parameter Validation: a functional specification

This func spec describes how param validation works at three times in the
future: our first release, six months from now, and a year from now.

## Demo & First Release

### overview

there are three keys for each param: default, type, and either rules or rule,
all of which are optional

- `default`: if this is not included, then the user must provide a value
  elsewhere, either in another part of the hcl file, cli args, or env vars
- `type`: the value must either be `string` or `int`. If this is not provided,
  its value is inferred from default, or it's set to string.
- rule: this is a constraint on what values are considered valid. This block
  provides an expression, and an error message. The expression is injected into
  a validation template, which is then rendered with the value of the param. If
  the template renders a truthy string and no errors, then the param is valid.
  Otherwise, it is invalid, and an error is returned with the text from err.
  The validation template checks the type of the value first automatically.
  The expression is defined by one of two keys:
  - must
    This rule _must_ pass validation. If it fails, then the current converge
    command is aborted, and returns 2. Changes will NOT be applied.
  - warn
    This rule can pass validation with permission. If it fails, then the
    current converge command returns 1, and shows the error message. The user
    is prompted, and can override the rule.

  **NOTE**: this is mutually exclusive with rules
- rules: this takes a list of strings. Each string is treated like a "must"
  rule, which a sensible err message. All the rules must pass for this param to
  be valid.

  **NOTE**: this is mutually exclusive with rule

### string param type

This is the default type for parameters.

Functions available in rules:

- len
- empty (shorthand for `len | eq 0`)
- oneOf
- notIn (shorthand for `not oneOf`)

### int param type

This is the first type added to parameters.

Extensions

- min
- max
- range (shorthand for `and (min x) (max y)`
- isEven
- isOdd

min, max, and range are inclusive operations (>=, <=)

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

Validate takes a list of strings and injects them into this template:

```
{{ . | $expression }}
```

Because of how values are piped between expressions in go templates, function
calls in expressions take the provided value as their last argument. (aside: we
should have an internal function for rearranging these for other funcs.) Each
validation returns an error value. If a validation returns nil, then it is
valid.

## 6 Months

This is what the syntax will look like six months from now. Most of the work
will go to adding new types and extensions for them.

### decimal

Represents floating point numbers. This can be inferred, along with ints and strings.

### ipv4, ipv6, cidr

Represents IP addresses and subnets. These types are NOT inferred from the default.


### blocksize

This type represents storage capacity, either in units (MB or MiB) or % of
diskspace. This type is NOT inferred from the default value. You can use any of
the extensions that you use with ints or decimals, along with others.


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

The same invalidations apply from the [Demo](#demo-&-first-release). The list
of valid types and extensions for those types would be added to the list
output.

## 1 Year

This is what the syntax will look like one year from now. In this timeframe, I
assume that there is an easy way for users to load in third-party code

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
