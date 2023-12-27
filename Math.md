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

In EMML there are four basic operations:
- addition, represented by `ADD` or `+`
- subtraction, represented by `SUB` or `-`
- multiplication, represented by `MUL` or `*`
- division, represented by `DIV` or `/`

operations are of the form:

`<operation> <expression> <expression>`

i.e

`+ 10 10` = 20

one thing to note is that + and - may take pointers
(provided both arguments are pointers) while * and / will not

there are also bitwise operations in EMML, these being
- `OR`/`|`
- `AND`/`&`
- `XOR`/`^`
- `NOT`/`~`

`NOT` unlike other operations only takes one argument, that being an expression
in conclusion it is of the form:

`('NOT' | '~') <expression>`




