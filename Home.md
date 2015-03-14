D8Rules (pronounced DateRules) is a library and [DSL](http://en.wikipedia.org/wiki/Domain-specific_language) for defining, working with and generating sets of infinite dates.

Often we need to work with or generate date schedules, calendar sets or lists of public holidays. D8rules provides the ability to define infinite date schedules and work with those sets.

The infinite sets of dates can then be intersected (& operator) or joined (| operator).   There are also a basic set of functions that allow dates to be adjusted.   For instance, if a holiday falls on a weekend, the following week day could be set as a public holiday. 


Written in C# and using Antlr for the grammar/lex conversion, the library is fast, light weight and pluggable.  It provides fast forward and backward iteration of infinite dates and allows rules to be defined, reused and overloaded.

## Example
The below example covers the Australian public holidays.   Please note that the date pattern is yy/mm/dd.

    holidays = */1/1 | */1/26 | skip(easter,*/4/25) | */4/25 | */12/25 | */12/26
    skip(holidays, weekend)

The code contained is for a C# based web service.   The backend uses [Antlr](http://www.antlr.org/) for parsing the text and Nunit for logging.