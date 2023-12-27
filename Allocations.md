While programming a programmer may have a problem with related variables, for example
a grid of cells that will be operated on in tandom. One could act with many variables
like so:

```
START
  DECLARE INT g1
  DECLARE INT g2
  DECLARE INT g3
  DECLARE INT g4
  DECLARE INT g5
  DECLARE INT g6
  \\ operation code here \\
END
```

but that is not an optimal solution, it is messy and causes a bunch of poorly named
variables to litter the code, to solve this problem EMML implements Allocations.

Allocations are defined as a block of stack memory that is indexed by the width of a
type, similar to C arrays. One can define an allocation as so:

```
ALLOC 10 INT myalloc
```

which is ultimately of the form:

```
'ALLOC' <const int> <type> <iden>
```

this creates an allocation named myalloc that stores the width of 10 ints, meaning
that it inevitably stores 40 bytes, note that due to stack alignment the size of
the stack for the entire program will be rounded to the lowest divisor of 8 >= to
the calculated stack size of all variables in the scope.

To get any specific value in an allocation one may use the following:

```
'GETA' <expr> <iden>
```

for example:

```
GETA 5 myalloc
```

which would evaluate to the value at myalloc + 20, similar to C `myalloc[5]`

to set the value at an index of an allocation one may use `SETA` of the form:

```
'SETA' <expr> <iden> <expr>
```

i.e

```
SETA 5 myalloc 10
```

we are setting the integer at myalloc + 20 to 10, such as C `myalloc[5] = 10`