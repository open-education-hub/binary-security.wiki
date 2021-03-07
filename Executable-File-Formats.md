# Executable File Formats

TODO: add slides

## Tutorials

This session is meant to be a quick intro into how ELF files are structured from the perspective of how it all fits into creating a process. We will also analyze how the ELF structure evolves when going from object file to executable or shared library as well as how various elements get interpreted by the linker and the OS loader. After this we explore how the process looks like once it is loaded in memory as well as some basic runtime analysis principles.

We will first begin with a brief taxonomy of ELF files as well as how they are created from C source files. We will continue with the main elements that constitute an ELF file as well as how they fit in when it comes to executable files. We will then move on to explore in depth each relevant structure with a key focus on how it all goes in to the running process.

### Big Picture View

Sun Microsystems' SunOS came up with the concept of dynamic shared libraries and introduced it to UNIX in the late 1980s. UNIX System V Release 4, which Sun co-developed, introduced the ELF object format adaptation from the Sun scheme. Later it was developed and published as part of the ABI (Application Binary Interface) as an improvement over COFF, the previous object format and by the late 1990s it had become the standard for UNIX and UNIX-like systems including Linux and BSD derivatives. Depending on processor architectures, several specifications have emerged with minor changes, but for this session we will be focusing on the [ELF-32](http://www.skyfree.org/linux/references/ELF_Format.pdf) format.

**Useful References:**

*   [list](https://elinux.org/Executable_and_Linkable_Format_(ELF)) of all ELF specification formats
*   [ELF-64](http://ftp.openwatcom.org/devel/docs/elf-64-gen.pdf) specification
*   [ARM](https://developer.arm.com/documentation/ihi0044/e/) specification

![Linking View and Execution View](assets/executable-file-formats/elf-link-exec.png)
