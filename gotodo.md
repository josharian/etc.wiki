* use dedicated zero register in componentgen: https://github.com/golang/go/issues/9855 (cf https://go-review.googlesource.com/4930)

* cmd/gc: better generated type equality code: https://github.com/golang/go/issues/9930

* go/doc: Unnecessary empty line in type description (#9868)
* cmd/gc: introduce CTINT64 https://github.com/golang/go/issues/4617
* go/doc: unexported error type shown https://github.com/golang/go/issues/9860
* tools/imports: added import in wrong place: https://github.com/golang/go/issues/9940
* cmd/gc: merge temporaries more aggressively: https://github.com/golang/go/issues/8740
* try to revive hopscotch hash maps?
* multifile support + tests in playground
* new iotest readers
* gofmt arrays (blocked): https://github.com/golang/go/issues/8974
* godoc src weirdness: https://github.com/golang/go/issues/9726
* vet support in playground: https://github.com/golang/go/issues/7597
* intern strings: https://github.com/golang/go/issues/5160
* git-codereview subject format: https://github.com/golang/go/issues/9958
* play with [intsets](http://godoc.org/golang.org/x/tools/container/intsets), maybe use in newgc


* https://github.com/golang/go/issues/8618
* https://github.com/golang/go/issues/10007
* https://github.com/golang/go/issues/8893
* https://github.com/golang/go/issues/10194
* https://github.com/golang/go/issues/10199

----

eg

* support `...` expansion: https://github.com/golang/go/issues/10142
* multiple refactorings in a single template: https://github.com/golang/go/issues/10143

---

string eq, cmp: asm eqstring for arm64, add pointer equality tests to cmpstring everywhere, add asm cmpstring for architectures for which it is missing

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

iOS gofmt app

Finish bool value CL, move to pgen, figure out why it makes math.Nextafter faster

---

Make 5g generate better code--reenable peephole optimization, figure out type mismatches on stack (like 6g, 8g)

Revive constant propagation

From issue 8125:

```go
type TI [3]uintptr

func G() (t TI) {
  t[0] = 1
  t[1] = 2
  t[2] = 3
  return
}
```

generates

```
"".G t=1 size=96 value=0 args=0xc locals=0x0 leaf
0x0000 00000 (8125.go:5) TEXT "".G+0(SB),16,$-4-12
0x0000 00000 (8125.go:5) FUNCDATA
$0,gclocals·0528ab8f76149a707fd2f0025c2178a3+0(SB)
0x0000 00000 (8125.go:5) FUNCDATA
$1,gclocals·3280bececceccd33cb74587feedb1f9f+0(SB)
0x0000 00000 (8125.go:5) MOVW $0,R0
0x0004 00004 (8125.go:5) MOVW $0,R1
0x0008 00008 (8125.go:5) MOVW R1,"".t+0(FP)
0x000c 00012 (8125.go:5) MOVW $0,R1
0x0010 00016 (8125.go:5) MOVW R1,"".t+4(FP)
0x0014 00020 (8125.go:5) MOVW $0,R1
0x0018 00024 (8125.go:5) MOVW R1,"".t+8(FP)
0x001c 00028 (8125.go:5) MOVW $0,R0
0x0020 00032 (8125.go:5) MOVW $0,R1
0x0024 00036 (8125.go:5) MOVW R1,"".t+0(FP)
0x0028 00040 (8125.go:5) MOVW $0,R1
0x002c 00044 (8125.go:5) MOVW R1,"".t+4(FP)
0x0030 00048 (8125.go:5) MOVW $0,R1
0x0034 00052 (8125.go:5) MOVW R1,"".t+8(FP)
0x0038 00056 (8125.go:6) MOVW $"".t+0(FP),R0
0x003c 00060 (8125.go:6) MOVW $1,R1
0x0040 00064 (8125.go:6) MOVW R1,0(R0)
0x0044 00068 (8125.go:7) MOVW $"".t+0(FP),R0
0x0048 00072 (8125.go:7) MOVW $2,R1
0x004c 00076 (8125.go:7) MOVW R1,4(R0)
0x0050 00080 (8125.go:8) MOVW $"".t+0(FP),R0
0x0054 00084 (8125.go:8) MOVW $3,R1
0x0058 00088 (8125.go:8) MOVW R1,8(R0)
0x005c 00092 (8125.go:9) B ,0(R14)
```


other interesting single instructions? cf. https://go-review.googlesource.com/#/c/8356/. Maybe rotate instructions on x86?
