EMML is a statically typed language, this means that variables have
types and those types do not change at runtime, for example:

```
LABEL _start START
  DECLARE POINTER Y
  SET Y 32
END
```

is an error, because 32 is an int.

the types in EMML are as follows:

- char       \: 1 byte integer
- short      \: 2 byte integer
- int        \: 4 byte integer
- long       \: 8 byte integer
- pointer    \: 8 byte pointer
- allocation \: 8 byte reference to stack array

char, short, int, and long are all `intish` types meaning that
in operations their types are treated as equivalent.
