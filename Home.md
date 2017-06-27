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


**Variables in pngrtrppr:**

Variables contain 2 things, the value and the type that is corresponds to. The type will automatically set itself to what ever it would most reasonably be. For instance:

x = 3;

makes x equal to value 3 of type int

x = "hello"; 

makes x equal to value hello of type string

x = 4.0;

makes x equal to value 4.0 of type float

**The types that you can use are:**

_int_ for integer values

_float_ for real number values

_comp_ is for complex number values(for example 8+5i)

_string_ is for strings of characters and what would be written to the PStricks and latex file

_bool_ is for a boolean value

_equation_ is for equations which behave like functions, but they have a string printable representation such as "x^2+y" but can also output a value given values for those parameters. 

_func_ is for functions which basically stores what function needs to be called. The function can be utilized by saying if f is a function which takes 2 integers and a string: f(1,2,"3");

//How to assign that an operation has
***

You do not have to worry about assigning types as they are automatically assigned, though if you need to specify what type you want something to be, then the type name and parenthesis convert an expression to a specific type. For instance:

int(x); or int(5.0) convert whatever x was and 5.0 into an int type with the change in value such that it is an integer. 

The rules for converting types are as follows with the words written in between <> denoting the type being converted:

int(<string>) will convert characters starting from the start of the string into an int until it reaches a character that cannot be an integer. For instance int("145k232") outputs 145 of type int.

note that everything following needs to be written, so will continue updating page as it gets documented and we implement the features

***
Operations and what they do with different combinations of types:
//todo, define how each value changes, and what the corresponding type is after 






***
Functions:




***
Objects:
// will describe later as this feature is implemented