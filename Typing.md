EMML is a statically typed language, this means that variables have
types and those types do not change at runtime, for example:

```
LABEL _start START
  DECLARE POINTER Y
  SET Y 32
END
```

is an error, because 32 is an int.
