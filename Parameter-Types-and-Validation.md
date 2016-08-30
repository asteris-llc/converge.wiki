# Converge Parameter Validation: a functional specification

Owner: Sam Hatfield (@sehqlr)

Date/Version: 2016-08-29

## Demo & First Release

### Overview

The `param` configuration allows users to declare values that are:

- immutable, as in, they will not be altered during converge operations
- easily referenced in other parts of your converge configuration, using the `param` keyword
- validated with types and rules, to make sure bad inputs are not introduced into the system

A parameter's type defines the basic kind or encoding of inputs. This matches up
with type systems in programming languages in general.

A parameter's rules are additional constraints that define good inputs. Each
type has a set of rules associated with it, and are provided as template functions.

### Param types

The type of a parameter constrains what kind of data can be put into a param.
For example, if you want a param to define how many virtual machines you need,
you need that param to be an integer, not a float or your cat's name.

#### string

This is the default type for parameters.

Functions available in rules and predicates:

| Name    | Description                                              | Rule Example                    |
|---------|----------------------------------------------------------|---------------------------------|
| `len`   | Counts number of chars in the string, returns an int     | `len |  ne 4`                   |
| `empty` | this is a shorthand for `len |  eq 0`                    | `not empty`                     |
| `oneOf` | checks for value's membership in a list of other strings | `oneOf apple blackberry cherry` |
| `notIn` | this is a shorthand for `not oneOf`                      | `notIn lions tigers bears`      |

#### int

This is the first type added to parameters. Like `string`, this type can be
inferred from the default value.

Functions available in rules and predicates:

| Name     | Description                                 | Rule Example   |
|----------|---------------------------------------------|----------------|
| `min`    | is the same as `param.Value >= arg`         | `min 45`       |
| `max`    | is the same as `param.Value <= arg`         | `max 8`        |
| `range`  | this is shorthand for `and (min x) (max y)` | `range 4 12`   |
| `isEven` | is the same as `param.Value % 2 == 0`       | `len | isEven` |
| `isOdd`  | this is shorthand for `not isEven`          | `len | isOdd`  |

### param syntax

A "rule" is a more specific constraint for a parameter. They are represented as
a partial text/template expression, with the value of the parameter piped in.

Params are configured in an HCL block, like so:

```hcl
param "<name>" {
    # all of these fields are optional
    default = <value>
    description = <text>
    type = <string|int>
    rule {
       description = <description>
       must = [

       ]
       should = [

       ]
    }
}

# Example
param "goldilock's password" {
    type = int
    rule {
        must = [
            "len | range 8 12",
            "ne password",
        ]
        description = "not too long, not too short, it's juuust right"
    }

}

```

The param block may have any or none of these fields:

| Name          | Input                                    | Description                                                             | If this is omitted...                                   |
|---------------|------------------------------------------|-------------------------------------------------------------------------|---------------------------------------------------------|
| `description` | any plaintext                            | documentation for the param                                             | ???                                                     |
| `default`     | a literal value or a template expression | the value of the param, if not overridden by other config               | the user must provide a value elsewhere                 |
| `type`        | `string` or `int`                        | what kind of values can be assigned to this param                       | it's inferred from `default`, or falls back on `string` |
| `must`        | any array of predicates                  | If any fail, exit with return code 2                                    | only the type validator is processed                    |
| `should`      | any array of predicates                  | If any fail, exit with return code 1                                    | only the type validator is processed                    |

### Good HCL Examples

These snippets will validate:

```hcl
param "name" { }
# type is string

param "quorum" {
    description = "this works best with odd numbered peers"
    type = int

    should = [
        "isOdd"
    ]

    must = [
        "min 1"
    ]
}

param "blocksize" {
    default = 128,
    # type is inferred from default
    must = [
        "range 50 512",
    ]
}

param "password" {
    # type defaults to string
    should = [
        "len | range 5 25",
    ]
}

param "cipher" {
    must = [
        "oneOf Rijndael Serpent Twofish",
        "notIn DES Blowfish",
    ]
}

```


### Bad HCL Examples

Along with params that don't pass validation, these snippets will fail with
additional errors:

```hcl
# this throws an error:
# "float32 is an unsupported type.
# Use one of these instead:
# {{list of supported types}}"
param "unsupported_type" {
    type = float32,
    must = [
        "isEven",
        "range 1 34",
    ]
}

# this throws an error:
# "isPrime is an unsupported extension for type int.
# Use one of these instead:
# {{list of supported extensions}}"
param "unsupported_extension" {
    description = "primes are magical"
    default = 7
    type = int
    must = [
        "isPrime",
    ]
}
```

#### Implementation Notes for later

The expression is injected into a validation template, which is then rendered
with the value of the param. If the template renders a truthy string and no
errors, then the param is valid.  Otherwise, it is invalid, and an error is
returned with the text from err.  The validation template checks the type of
the value first automatically.  Validate takes a list of strings and injects
them into this template:

    {{ . | $expression }}

Because of how values are piped between expressions in go templates, function
calls in expressions take the provided value as their last argument. (aside: we
should have an internal function for rearranging these for other funcs.) Each
validation returns an error value. If a validation returns nil, then it is
valid.
