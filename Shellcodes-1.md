# Overview

## Stack-buffer-overflow recap

In the last session, we studied what an attacker can do to a program with a stack-buffer-overflow vulnerability: fill up the legitimately reserved space with junk, then overwrite the saved-return value with an address of their choosing. After the vulnerable function's execution ends, its final `ret` will place the attacker's chosen address into the `eip`/`rip` and execution will continue from there.

TODO: image summary / link to image summary from previous session's page

The above scenario limits the attacker to the functionality already present in the vulnerable program. If an attacker desires to spawn a shell, but no shell-spawning code is already present - tough luck! In this session we will start studying a method of overcoming this limitation: code injection.

## Code injection

If the code we want to execute is not present in the target program, we'll simply add it ourselves! We will implement our desired functionality in machine code, inject (which is just a fancy word for "write") it into the target process' memory, then force execution to jump to the beginning of our code. These steps can be succinctly summarized as: develop, inject, trigger.

### Develop

First, we need to implement our desired functionality. Our goal is to obtain _something_ that can be placed directly into the memory space of a running process and be executed; so it cannot be text representing code in C, Python, Java etc. It must be _machine code_. This might seem a very difficult task, but we'll simply use the tools we usually employ when writing code that we intend to run; in particular, we will rely on the assembler: we write ASM code to do what we want, then assemble it to obtain a string of machine code bytes.

### Inject

Once we have our string of machine code bytes, we need it to be present in the memory space of the target process. This means the program must read some input (with a `gets`, `fgets`, `fscanf`, `read` etc.). However, if we can _launch_ the program, we can also place our code in the environment or inside a command line argument; even if a program doesn't use these, the loader still places them in its address space.

### Trigger

After having placed our code inside the memory space of the target process, we need to force execution to jump at its beginning. We already know how to do that, by means of a stack-buffer-overflow, which we studied in the previous session.

## "Shellcodes"

Usually, the end-goal of an attacker is to force the program to spawn a shell, thus gaining unlimited access. This can be achieved by injecting machine code that triggers an `execve("/bin/sh", ["/bin/sh", NULL], NULL)` system call, hence the name "shellcode". However, this label is also used for any piece of injected code, even if it does not spawn a shell.

## 01. Tutorial: generating machine code

To address the first step of our code injection technique, we will start with a simple example: we want to force the program to end cleanly with an exit code of 42; more precisely we want to execute an `exit(42)` system call.

```nasm
BITS 64
    mov rdi, 42
    mov rax, 60
    syscall
```

TODO link to assembly lab and linux syscall table (for sys_exit code)

We can then use `nasm` to obtain a file with machine code:

`$ nasm exit_shellcode.nasm -o exit_shellcode.bin`

NOTE: `exit_shellcode.bin` is not an ELF:

```
$ file exit_shellcode.bin
exit_shellcode.bin: data
```

It is not an executable file at all, but simply contains a raw string of machine code bytes. You can see that it is very, very small:

```
$ wc --bytes exit_shellcode.bin
12 exit_shellcode.bin
```

## 02. Tutorial: inspecting machine code

We would also like to be able to do the reverse of this: given a file that contains a raw string of machine bode bytes, translate it back into readable assembly. This is useful to check that our assembly process was correct, as well as for analyzing files that we did not create.

In [TODO: link to tools session], we learned to disassemble with `objdump`. By default, `objdump` expects a proper `ELF` binary and complains about our raw file:

```
$ objdump -M intel -d exit_shellcode.bin
objdump: exit_shellcode.bin: file format not recognized
```


## 03. Tutorial: feeding machine code to a program

## 04. Challenge: "Hello, world!" shellcode

## 05. Challenge: /bin/sh shellcode

## 06. Challenge: shellcode on stack

## 07. Challenge: shellcode after saved ret

## 08. Challenge: shellcode as command line arg

## 09. Challenge: shellcode in the environment
