In EMML you may want to calculate values, for example:

```
y = 10x^2
```

could be modeled, the way we would do this is as follows

```
LABEL _start START
  DECLARE INT y
  DECLARE INT x
  \ set x to some value \
  SET x 10
  \ do calculation \
  SET y MUL 10 .MUL x x.
  EXIT y
END
```

