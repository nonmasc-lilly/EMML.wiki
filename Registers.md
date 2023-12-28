In EMML there are four registers
- A, equal to ch in x86,   8 bit
- B, equal to cl in x86,   8 bit
- X, equal to cx in x86,  16 bit
- E, equal to ecx in x86  32 bit

due to how ecx in x86 assembly works, writing to E will overwrite A, B, and X.

Registers allow you to temporarily move data around. An example of register usage is as the following:

```
LABEL _start
REGISTER A 10
EXIT A
```

which will set A to 10 and exit with whatever is in A, that being 10, checking on linux with echo $? will confirm that ten is returned.

You may even set a register to another register:

```
LABEL _start
REGISTER A 10
REGISTER B A
EXIT B
```

which will return 10.

The problem with these registers is that they overlap, so how best to pass variables between
scopes? As of the most recent iteration we have added the `ARGGET` and `ARGSET` keywords in
preparation for subroutines. `ARGSET` is of the following form

```
'ARGSET' (<expression> <= 6) 'ARGEND'
```

for example:

```
ARGSET 0 1 2 3 ARGEND
```

`ARGSET` sets the registers (in order) rdi, rsi, rdx, r10, r8, r9, this can also be used
to load variables into a known place for ASM directives.

`ARGGET` has the form of the following:

```
'ARGGET' <const int>
```

which will get the value of the register according to the passed index:

0. rdi
1. rsi
2. rdx
3. r10
4. r8
5. r9