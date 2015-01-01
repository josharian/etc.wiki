Go issues I might want to work on:

Compiler, linker, runtime
----
* allocauto sorting, using gc types info to make better reuse of temporaries and reduce number of distinct gc stack maps

New vet checks
----
unkeyed struct literals: https://github.com/golang/go/issues/9421

vet perf
----
fewer import syscalls: https://github.com/golang/go/issues/8284

codereview
----
fix "fixes" commit messages: 9273