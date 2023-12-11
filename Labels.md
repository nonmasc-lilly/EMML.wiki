Labels in EMML are the same as labels in C or assembly, they create an address to jump to in memory, looking at the minimal program we will see the relation between labels in EMML and assembly:

```
LABEL _start
EXIT 0
```

this will compile to the following x86_64:

```assembly
; this is boilerplate that is always generated
section .text
  global _start

; this is the start label defined in the program
_start:
  ; exit syscall
  mov rax, 0 ; setting rdi to 0
  mov rdi, rax
  mov rax, 60
  syscall
```

As you can see labels are a 1 to 1 transformation

NOTE: labels must only be used in the root scope

see the page on jumps for how labels can become useful