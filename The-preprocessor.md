In EMML preprocessing is defined as any compilation steps that change the code before parsing. As of yet there are two preprocessor steps.

- INCLUDE directives
- MACROs

INCLUDE directives have the following syntax:

```
INCLUDE "name of file to include"
```

and copy pastes the contents of file a into file b, take for example the following code

```
/ <file a> /
LABEL finish
EXIT 2
```

```
/ <file b> /
INCLUDE "file a"
LABEL _start
JUMP finish
```

this will exit with code 2.


MACROs in EMML are simply lexer copy paste, similar to C, for example:

```
MACRO %true  1 MEND
MACRO %false 0 MEND

LABEL _start
JUMP _0 IF %true
EXIT %false

LABEL _0
EXIT %true
```

this evaluates to:

```
LABEL _start
JUMP _0 IF 1
EXIT 0

LABEL _0
EXIT 1
```

the syntax is as follows:

```
MACRO <name> <tokens> MEND
```