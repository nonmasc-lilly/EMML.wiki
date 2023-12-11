In EMML you will have before heard of register, if not go to the register page and have a skim.
The problem with registers in EMML is that they overlap

- A and B do not overlap
- X overlaps A and B
- E overlaps X, A and B

this of course means that without some other storage method you only have 2 variables, one if you
want a 16 or 32 bit integer. EMML solves this with stack variables, which may be used as so:

```
LABEL end
EXIT 0

LABEL _start
DECLARE INT C
SET C 10
JUMP end IF = C 10
```

this code will crash if C is not equal to 10, otherwise it will exit with 0.

We will look more closely at the line `DECLARE INT C`

- `DECLARE` creates a new variable with a type and name
- `INT` is the type for a 32 bit integer, there are the following types
  + `CHAR` an 8 bit integer
  + `SHORT` a 16 bit integer
  + `INT` a 32 bit integer
  + `LONG` a 64 bit integer
  + `POINTER` a 64 bit memory address
- `C` is the name of the variable this can be any identifier.

Next up is scopes, by default there is the root scope, without any scope identifiers
you can declare variables and they will be deleted by the end of the program. Scopes
may be defined with either `START` or `{` and ended with `END` or `}`. You must not
have labels defined in non main scopes. i.e to use a scope:

```
LABEL end
    EXIT 0

LABEL _start START
    DECLARE SHORT C
    SET C 10
    REGISTER A = C 10
    JUMP end IF C
END
```

this will simply crash if C != 10