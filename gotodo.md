Go issues I might want to work on:

Compiler, linker, runtime
----
* don't alloc on concrete/interface cmp: https://github.com/golang/go/issues/9370
* instead of concat1-5 + generic slice runtime call, generate concat functions during compilation as needed, similar to generation of alg functions. first, though, analyze source code to find instances where this matters, particularly stdlib.
* allocauto sorting, using gc types info to make better reuse of temporaries and reduce number of distinct gc stack maps
* cmd/ld -X flag only should accept even numbers of args

New vet checks
----
unkeyed struct literals: https://github.com/golang/go/issues/9421

vet perf
----
fewer import syscalls: https://github.com/golang/go/issues/8284

codereview
----
fix "fixes" commit messages: 9273