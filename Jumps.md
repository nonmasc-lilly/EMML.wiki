jumps in EMML are the exact same as jumps in x86_64 assembly, as in they compile 1 to 1, similar to how labels work:

`jmp label` in x86 is the same as `JUMP label` in EMML

this means that JUMP changes the flow of execution to the address of the label provided, such that:

```
LABEL alt_end
EXIT 2

LABEL _start
JUMP alt_end
EXIT 0
```

will exit with code 2 and not code 0

To use a jump its label must be specified somewhere for your linker to link the assembly generated, for example:

```
LABEL _start
JUMP do_something
EXIT 0
```

without do_something defined will not link, but will compile.

see the page on Labels for more info on labels