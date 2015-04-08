# Compiler

* Finish bool value CL, move to pgen, figure out why it makes math.Nextafter faster
* cmd/gc: merge temporaries more aggressively: https://github.com/golang/go/issues/8740
* cmd/gc: assigning a variable in a closure doesn't count as using it: https://github.com/golang/go/issues/3059
* Special case inlining of functions that just return an expression -- substitute the expression without temporary variables, etc. cf https://github.com/golang/go/issues/4397
* Make 5g generate better code--reenable peephole optimization, figure out type mismatches on stack (like 6g, 8g) (or maybe contribute to SSA project instead?)
* optimize x-x to 0: https://github.com/golang/go/issues/9350
* Conditional ops: https://github.com/golang/go/issues/10382

# Runtime

* try to revive hopscotch hash maps?

# Stdlib

* new iotest readers
* gofmt arrays: 8974
* godoc src weirdness https://github.com/golang/go/issues/9726

# goimports

* https://github.com/golang/go/issues/9197
* https://github.com/golang/go/issues/8655
* https://github.com/golang/go/issues/8637
* https://github.com/golang/go/issues/8149
* https://github.com/golang/go/issues/10339
* https://github.com/golang/go/issues/10337

# Tools

* cmd/vet: unkeyed struct literals: https://github.com/golang/go/issues/9421
* cmd/vet: bad assembly function names: https://github.com/golang/go/issues/9548

# Other

* multifile support + tests in playground
* Playground vet issue 7597
* intern strings: https://github.com/golang/go/issues/5160
* specialize -- see also https://github.com/ncw/gotemplate and https://clipperhouse.github.io/gen/ and https://docs.google.com/document/d/1vrAy9gMpMoS3uaVphB32uVXX4pi-HnNjkMEgyAHX4N4
* Make iOS gofmt app


# To categorize

---

Remove some range checks. 

* If index expr is `e % n` (`e` unsigned) or `e & mask` or `e >> n` (`e` unsigned), use the knowledge that the index is bounded to prevent some range checks. Question: Does this happen anywhere useful? I thought it would in the `integer` method in `fmt`, but the `digits` string there is passed in, so the length is not known at compile time. TODO: Write a quick `go/types` program that looks for cases in which this would be used.

* Use the boundedness of an index in a range loop:

```go
// a's type is array, slice, or string
// x is optional
for i, x := range a {
	// body does not assign new values to i
	// body does not assign new values to a
	// expressions containing a[i] are rewritten to use *hp instead
        // iff the 'a' in 'range a' and the 'a' in 'a[i]' are the same, side-effect-free expression (samesafeexpr)
}
```
See also https://codereview.appspot.com/133320043/


Maybe someday revive my fights against checknils and issue 7316?

* https://codereview.appspot.com/121000044/
* https://codereview.appspot.com/114630043/
* https://codereview.appspot.com/96720043/

---
