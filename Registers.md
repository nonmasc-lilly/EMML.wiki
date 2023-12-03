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