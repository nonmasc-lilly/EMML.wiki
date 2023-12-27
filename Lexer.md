The lexer in programming languages is the stage before any parsing or preprocessing takes place. Here items handled by the compiler shall go here

comments in EMML are rather simple

they begin with a '\' and end with a '\', like so:

```
\ this is a comment \
```

comments will simply be ignored by the compiler

seperators in EMML are the character '.', seperators are ignored under all circumstance
in EMML, i.e:

```
LABEL _start START
  DECLARE INT C
  SET C + 10 - 12 / 3 4
  EXIT C
END
```

is the same as:

```
LABEL _start START
  DECLARE INT C
  SET C + 10 - 12 ./ 3 4.
  EXIT C
END
```

Another quirk to note, is that although EMML doesnt have semicolons to seperate statements
it is not whitespace significant this means any spaces tabs or newlines do not effect the
compiler in any way.

```
LABEL _start START EXIT 0 END
```

is the same as:

```
LABEL _start START
  EXIT 0
END
```

any formatting in this wiki is simply for aesthetic purposes