* cmd/gc: merge temporaries more aggressively: https://github.com/golang/go/issues/8740
* tools/cmd/vet: unkeyed struct literals: https://github.com/golang/go/issues/9421
* review: fix "fixes" commit messages: https://github.com/golang/go/issues/9273
* review: git checkout-index --temp bug: https://github.com/golang/go/issues/9476
* review: enforce newline after subject: https://github.com/golang/go/issues/9522
* vet: tabs in structtags: https://github.com/golang/go/issues/9500
* runtime: GC pauses with large maps: https://github.com/golang/go/issues/9477
* cmd/gc: assigning a variable in a closure doesn't count as using it: https://github.com/golang/go/issues/3059
* vet: bad assembly function names: https://github.com/golang/go/issues/9548
* multifile support + tests in playground
* new iotest readers
* gofmt arrays: 8974
* godoc src weirdness https://github.com/golang/go/issues/9726

----

Special case inlining of functions that just return an expression -- substitute the expression without temporary variables, etc. cf https://github.com/golang/go/issues/4397


----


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

---

Auto-discover what tests and benchmarks need to be run for:

* a code change. Use test coverage to map from lines to tests. Look at lines changed (vcs?). Generate test/benchmark list. 
* a compiler change. Generate objdumps of all code, look at functions changed, use test coverage to map to test/benchmark list.

---

If we unroll benchmark inner loops, does the random fluctuation due to code movement go down? If so, could have go test automatically unroll most benchmarks. (Switch on b.N to handle small b.N. For unrollable b.N, change for loop bound to `b.N / unroll`, and use unroll number blocks `{ /* test code */}`.  

---

specialize -- see also https://github.com/ncw/gotemplate and https://clipperhouse.github.io/gen/
And https://docs.google.com/document/d/1vrAy9gMpMoS3uaVphB32uVXX4pi-HnNjkMEgyAHX4N4

---

Maybe someday revive my fights against checknils and issue 7316?

* https://codereview.appspot.com/121000044/
* https://codereview.appspot.com/114630043/
* https://codereview.appspot.com/96720043/

---

Finish bool value CL, move to pgen, figure out why it makes math.Nextafter faster

Make 5g generate better code--reenable peephole optimization, figure out type mismatches on stack (like 6g, 8g)

Make iOS gofmt app

Issue 9350