# Syntax

Every pngrtrppr source file is a sequence of `stmt`s.

```ebnf
stmt
    = [ expr_9 ], ";"

expr_9
    = expr_0

expr_0
    = id
    = lit
    = "(", expr_9, ")"

id
    = /[a-zA-z]([a-zA-z0-9]*)/
```