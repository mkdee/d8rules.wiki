D8Rules is a library and DSL for defining, working with and generating sets of infinite dates.

Often we need to work with or need to generate date schedules, calendar sets or lists of public holidays. D8rules provides the ability to define infinite date schedules and work with those sets.

The infinite sets of dates can then be intersected via an or (|) operator or intersected by an and (&) operator.

It provides fast forward and backward iteration of infinite dates and allows rules to be defined, reused and overloaded.

## Example
    holidays = */1/1 | */1/26 | skip(easter,*/4/25) | */4/25 | */12/25 | */12/26
    skip(holidays, weekend)

Written in C# and using Antlr for the grammar/lex conversion, the library is fast, light weight and pluggable.