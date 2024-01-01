while programming one may find themselves in a bit of a pickle, take the following functions:

```
f(x) = x^2
g(x) = f(f(f(x)))
```

this in EMML would look like:

```

LABEL _g
  DECLARE INT X
  SET X  ARGGET 0
  SET X  MUL X X
  SET X  MUL X X
  SET X  MUL X X
  ARGSET X ARGEND
  ASM "ret"

\ to call _g use
  `ASM "call _g"` \
```

where `ARGGET 0` is the value of g given `ARGSET <x> ARGEND`

this clearly isnt ideal. So how do we do this?

Well I have distinguished the solutions to the problem as the following:

- labels : simply using labels, this is cumbersome and their is no way to return to the original label
- subroutines : a label but it can return to the original place in code with a return value
- procedures : a subroutine that takes arguments directly rather than via arg registers
- functions : a function in the pure mathematical sense, a mapping between values

procedures are what are generally used in most programming languages, but due to the
complexity introduced by stack variables i have decided that to begin with subroutines
will be getting the spotlight, the above problem can now be expressed as:
```
SUBRT INT _f START
  DECLARE INT X
  SET X  ARGGET 0
  RETURN MUL X X
END

SUBRT INT _g START
  DECLARE INT X
  SET X  ARGGET 0
  SET X  RUN _f
  ARGSET X ARGEND
  SET X  RUN _f
  ARGSET X ARGEND
  SET X  RUN _f
END
```

or shortened:

```
SUBRT INT _f START
  RETURN MUL ARGGET 0 ARGGET 0
END

SUBRT INT _g START
  ARGSET CALL _f ARGEND \ arg0 = _f(arg0) \
  ARGSET CALL _f ARGEND \ ^^^ \
  RETURN CALL _f \ return _f(arg0) \
END
```

as you can see subroutines simplify programming to an extreme degree, they are fast too, as they
need not interact with the stack.

To define subroutines more generally we use the following format:

```
'SUBRT' <type> <iden> <scope>
```

this creates a new subroutine running the code inside of scope. To return from a scope you use the
following form:

```
'RETURN' <expression>
```

where expression evaluates to the same type as the subroutine return is in