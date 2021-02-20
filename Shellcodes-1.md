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

```
$ nasm exit_shellcode.nasm -o exit_shellcode.bin
```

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

In [TODO: link to tools session], we learned to disassemble using `objdump`. By default, `objdump` expects a proper `ELF` executable and complains about our raw file:

```
$ objdump -M intel -d exit_shellcode.bin
objdump: exit_shellcode.bin: file format not recognized
```

```
$ objdump -D -b binary -m i386:x86-64 -M intel exit_shellcode.bin

test.bin:     file format binary


Disassembly of section .data:

0000000000000000 <.data>:
   0:   48 c7 c0 ff ff ff ff    mov    rax,0xffffffffffffffff
   7:   bf 2a 00 00 00          mov    edi,0x2a
   c:   b8 3c 00 00 00          mov    eax,0x3c
  11:   0f 05                   syscall
```

* `-D`: disassemble all, not only text/code zones. In our case this means disassemble the whole file.
* `-b binary`: treat the file as not having a specific object/executable format (such as ELF, COFF, Mach-O or PE).
* `-m i386:86-64`: the machine code inside the binary file is i386 (x86), 64 bits (usually, `objdump` gets this information from the ELF header).
* `-M intel`: display ASM using Intel assembly syntax, as opposed to AT&T assembly syntax.

We can also use `xxd` to inspect the byte values in the file, without dissasembling:

```
$ xxd exit_shellcode.bin
00000000: 48c7 c0ff ffff ffbf 2a00 0000 b83c 0000  H.......*....<..
00000010: 000f 05                                  ...
```

## 03. Tutorial: feeding machine code to a program

Now that we know how to obtain a bytestring of machine code from an assembly program, it's time to move on to the next step: injection. The simplest way is to redirect the `stdin` of the target program to the file containing our raw machine code.

```
$ ./vuln < exit_shellcode.bin
```

However, we might want to freely edit the payload directly on the command line (for example, if the program reads some other stuff). The way to do this is to use another tool, like the shell itself, to transform hexdecimal notation into binary data:

```
$ printf '\x4b\x80\x04\x08'
K�
```

Again, we can use a tool like `xxd` for the reverse operation, to verify that the binary data comes out as intended:

```
$ printf '\x4b\x80\x04\x08' | xxd -p
4b800408
```

If our machine code is contained in a file, we can use `hexdump` to obtain an escaped hexadecimal representation of its contents:

```
$ hexdump -v -e '"\\" 1/1 "x%02x"' exit_shellcode.bin
\x48\xc7\xc0\xff\xff\xff\xff\xbf\x2a\x00\x00\x00\xb8\x3c\x00\x00\x00\x0f\x05
```

Which we can then combine with some other input

```
$ printf '1\x48\xc7\xc0\xff\xff\xff\xff\xbf\x2a\x00\x00\x00\xb8\x3c\x00\x00\x00\x0f\x05' | ./vuln2
```

Or we can do this directly:

```
$ printf '1'$(hexdump -v -e '"\\" 1/1 "x%02x"' exit_shellcode.bin) | ./vuln2
```

We can then verify that the program did indeed exit with code 42:

```
$ echo $?
42
```

## 04. Challenge: "Hello, world!" shellcode

Develop a shellcode that prints `"Hello, world!\n"` to stdout, then inject it into `vuln` and trigger its execution.

After you succeed in printing the message, most likely the program will abruptly end with a _Segmentation fault_. Why is that? Can you fix your shellcode such that the program ends cleanly?

## 05. Tutorial: Debugging shellcodes

How can we **know** that our shellcode worked properly? Sometimes its external effects are not immediately visible; if it involves any system calls, we can make use of `strace`:

```
$ printf '1'$(hexdump -v -e '"\\" 1/1 "x%02x"' ../../01-tutorial-generating-machine-code/src/exit_shellcode.bin) | strace ./vuln2
execve("./vuln2", ["./vuln2"], 0x7ffdb027a9d0 /* 77 vars */) = 0
....
exit(42)                                = ?
+++ exited with 42 +++
```

A more productive approach is to use `gdb` to inspect the execution of the shellcode step by step. Load the program, break on the shellcode address, feed it the input and run:

```
$ gdb ./vuln
TODO output 
```

## 06. Challenge: /bin/sh shellcode

You are given a piece of assembly code that attempts to spawn a shell with the aid of the `execve` syscall. However, the given code is buggy and it will not work. Your task is to figure out what's wrong with it and fix it.

## 06. Challenge: shellcode on stack

Up until now we have injected code into some memory area, then used a stack-buffer-overflow vulnerability to overwrite a saved return address and hijack control flow. If we think about it, the legitimately reserved buffer space on the stack _is_ a memory area and we could perform our attack using a single read - the overflowing one.

So our payload will consist of the bytes in our shellcode, then some junk to pad the rest of the space to the saved return, then the address of the buffer itself:

TODO illustrate

Now that our shellcode is written on the stack, things become a little harder. Due to several factors (such as the fact that environment variables and command line arguments are placed by the loader on the stack), it is difficult to predict the address at which any value will be placed on the stack. For now, the binary will generously print it for us.

You can observe the volatility of the stack by changing TODO

## 07. Challenge: shellcode after saved ret

In the previous challenge, we placed our shellcode on the stack, in the space between the overflown buffer's beginning and the saved return address. However, we could switch things up and place the shellcode in the area _after_ the saved return address. This might be useful when the stack buffer is too short to hold our payload.

So our payload will consist of padding junk from the beginning of the buffer to the saved return, the address of the next stack portion, then the bytes of our shellcode.

TODO: illustrate

To recap: given a stack-buffer-overflow vulnerability we can not only hijack control flow, but also place a shellcode on the stack using the buggy read. There are two regions where we can do this:

* between the buffer start and the saved return. The number of bytes we can write here is determined by _how much space was allocated on the stack_.
* after the saved return. The number of bytes we can write here is determined by _how many bytes are read_.

If any of these regions are too small, we can try the other one. If both of them are too small, that's a problem. However, note that shellcodes are usually tiny.

## 08. Challenge: shellcode as command line arg

As mentioned in the introduction, reading from stdin or from a file isn't the only way to place content inside the memory space of a process. If we can launch the executable, we can modify its environment or command line arguments. The fact that a program might not use its arguments or environment is irrelevant, the loader can't know this, so it places them in the address space anyway.

Take the `/bin/sh` shellcode and feed it to the program as a command-line argument, then exploit the SBO to actually run it.

## 09. Challenge: shellcode in the environment

Take the `/bin/sh` shellcode and place it in the environment, then exploit the SBO to actually run it.

## Extra

### External tasks

### Reading material

["Smashing The Stack For Fun And Profit", Aleph One](http://phrack.org/issues/49/14.html) - a legendary attack paper documenting SBOs and shellcodes. As it is written in '96, the examples in it will probably _not_ work (either out-of-the-box or with some tweaks). We recommend perusing it for its historical/cultural significance, but don't waste much time on the technical details of the examples.

### Resources

[Shell-storm](http://shell-storm.org/shellcode/) - a repository of shellcodes.