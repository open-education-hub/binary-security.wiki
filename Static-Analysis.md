# Introduction
Sometimes we are either unable or reluctant to run an unknown executable. This inability to run the file can be caused by a multitude of factors, such as not having the correct dependencies or runtimes for it. In addition, it is often unsafe to run binaries without analysing them first. Today we'll learn about one method of analysis, called **static analysis**.

Thus, static analysis allows us to understand the behaviour of the application by displaying either its assembly code or an equivalent high-level code. In order to obtain the assembly code, via a procedure called **disassembling**, currently there are two approaches being used, which we'll describe in the following sections. The high-level code, is *deduced* from the machine code, through a more complex process called **decompilation**, which sometimes might make it a bit inaccurate, when compared to the assembly code.

# Disassembling executables
There are two main strategies when it comes to disassembly. They are called **Linear Sweep** and **Recursive Traversal**. As we'll see below, the main difference between the two is their accuracy

## Linear Sweep
The first strategy that we'll look at is *Linear Sweep*. A very popular tool that uses this strategy is `objdump`. What *Linear Sweep* does is it parses the `.text` section of the executable from the beginning to the end and translates each encountered machine code instruction into its equivalent Assembly instruction. It's a fast and simple algorithm. Being so simple, however, renders it vulnerable to being mislead. This can happen in a few ways. One way is to insert an inappropriate instruction somewhere in the `.text` section. When the algorithm reaches it, it will try to interpret it as something meaningful and output a completely different Assembly code that would make no sense.

TODO: example.

In order to avoid such traps, we need to use smarter disassembly techniques, such as *Recursive Traversal*.

## Recursive Traversal
Note that, in the example above, the misleading instruction is never executed. If it were, the program would crash after receiving a `SIGILL` signal and after outputting `Illegal instruction (core dumped)`, because the CPU would not know how to decode that particular instruction. But if we run the binary above, we notice that it doesn't crash. So that instruction is nothing but dead code. As a result, it's useless to us no matter what it means. And this is where *Recursive Traversal* comes in.

This strategy doesn't start the disassembly at the beginning of the `.text` section, but at the entry point (the address of the `_start` symbol) and disassembles instructions linearly, while also considering **jumps**. Thus, when encountering code branches, the algorithm follows them and creates what's called a *Control Flow Graph (CFG)*, where each node is called a *Basic Block (BB)* and is made up of instructions that are always executed in that order, regardless of conditional jumps or function calls. Take a look at the CFG below and note the BBs and the jumps that make up the arches. 

TODO: IDA image

In conclusion, we can look at the CFG as being a DFS (recursive) traversal of the code, separated into BBs, with `ret` instructions acting as *back edges*.

# IDA
The tool that we used in order to generate the image above is called [IDA](https://www.hex-rays.com/products/ida/support/download_freeware.shtml). Next, we'll learn how to use it!

TODO: IDA tutorial  
TODO: C++  
TODO: challenges