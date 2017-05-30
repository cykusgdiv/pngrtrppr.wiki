# Structure of pngrtrppr

(undeveloped)

Start of the file is all of the definitions for defining what the statements in PStricks map to new statements that will be written in the code. This section is terminated by "###"

(developing)

The actual code portion slightly written in PStricks but also with some extra user and standard provided commands.

# Grammar of pngrtrppr

## `for` statement

    for <var> in (<begin>, <end>, <step>) {
        ... statements
    }

where

*   `<var>` is the name of the iteration variable
*   `<begin>` is the initial value of `<var>`
*   `<end>` is the value of `<var>` at which the loop terminates
*   `<step>` is the value by which `<var>` is incremented at the end of every iteration

## `if` statement

    if (condition) {
        ... statements
    }

Just your regular `if` statement. :)