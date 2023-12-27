while programming one may want to repeat an action, for example looping over an allocation,
now one could just rewrite the action and do the operations separately for each index like so:

```
ALLOC 5 INT alloced
\set alloc values ...\
\add 1 to each value in an allocation\
SETA 0 alloced .ADD .GETA 0 alloced. 1.
SETA 1 alloced .ADD .GETA 1 alloced. 1.
SETA 2 alloced .ADD .GETA 2 alloced. 1.
SETA 3 alloced .ADD .GETA 3 alloced. 1.
SETA 4 alloced .ADD .GETA 4 alloced. 1.
```

you can likely see that this is a cumbersome waste of time, so instead we use a loop!
expressed in labels, the problem looks as so:

```
DECLARE INT I
ALLOC 5 INT alloced
\set alloc value ...\
\add 1 to each value in an allocation\
SET I 4
LABEL .loop_start
  SETA I alloced .ADD .GETA I alloced. 1.
  SET I SUB I 4
  JUMP .loop_start IF I
LABEL .loop_end
```

but this is still rather cumbersome, so what if instead we had a loop statement that
takes an expression and does something until that expression is 0, guess what, we do!

While loops are written in the following form:

`'WHILE' <expression> 'DO' <code> 'STOP'`

to put that in perspective I will rephrase the above problem with a while loop

```
DECLARE INT I
ALLOC 5 INT alloced
\set alloc value ...\
\add 1 to each value in an allocation\
SET I 4
WHILE I DO
  SETA I alloced ADD GETA I alloced 1
  SET I SUB I 1
STOP
```