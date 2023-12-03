an exit command exits the program with a code 'n' similar to C 'exit' function

an example would be as so:

```
LABEL _start
EXIT 10
```

would exit with code 10, which you could check on linux by running your binary `test` and calling `echo $?` like so:

```
> ./test
> echo $?
  10
```