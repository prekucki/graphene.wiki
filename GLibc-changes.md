
### elf/rtld.c

Removing support for `/etc/ld.so.preload`.

### nptl/Makefile
* Added header syscalldb.h

### x86_64/arch-fork.h

* Added flag USE_clone_FOR_fork
* if USE_clone_FOR_fork - fork is implemented as colne syscall
* if not defined USE_clone_FOR_fork - fork is implemented by fork syscall

### x86_64/lowlevellock.h

syscall to SYSCALLDB map.

### linux/x86_64/gettimeofday

Always syscall instead vdso.

### sysdeps/unix/sysv/linux/x86_64/lowlevellock.h

