Experience suggests that there's often a limit to how much complexity we can put into a method/lemma/function before we end up asking too much of Z3.  In Boogie/Dafny/F*, the main tool we have to cope with these limitations is to split our code into multiple methods/lemmas/functions.  This is tedious, however, since it requires duplicating a large portion of the original method signature, and it moves functionality that would logically be inline into a separate location.  Here are two potentially better approaches.

## Split with "Invariant"

If the method completes a semantic step, we can prove that, and then assume it moving forward.
```
method LotsOfWork(x:int, y:int, z:int) 
  requires x > y > z
  ensures ComplexFunction(x, y, z)
{
  // Do lots of work

  // Prove this:
  split with x > y && ModeratelyComplexFunction(x, y, z);
  // Assume it (and nothing else) from here on

  assert x > y; // Succeeds b/c it's included the invariant above
  assert y > z; // Fails, b/c this came from the requires at the entry point

  // Do lots more work
}
```
One design point to consider is whether to preserve information from the method's `requires`, particularly for immutable variables.  If there's a lot of information in the signature, it may be tedious to duplicate it and confusing to the programmer if that information is not automatically propagated across the `split`.  

## Inline `requires`/`ensures` Blocks

```
method BlockExample(x:int, y:int, z:int) 
  requires x > y > z
  ensures ComplexFunction(x, y, z)
{
  var m := 0;
  x := x + 1;
  // Do lots of work

  if (x > m) {
    block // Maybe curly braces are enough without the keyword?
      requires x > m && y > z && ModestFunction(x, y z, m);
      ensures  m > x && MediumFunction(x, y z, m);
    {
      assert x > y; // Fails, b/c not mentioned in the block's requires
    }
  } else {
    block 
      requires x <= m && x > y && ModestFunction(x, y z, m);
      ensures  m < x && MediumFunction(x, y z, m);
    {
    }
  }

  // Do lots more work
}
```

## Proof Query Preferences

If we know the branches of a proof should be provable independently, we should be able to tell Dust about it, without having to refactor each branch into a separate method.

```
datatype Many = C1(x:int) | C2(x:int) | C3(x:int) | C4(x:int) | C5(x:int)

lemma GoodMany(m:Many)
  requires P(m)
  ensures Complex(m)
{
  match m {:by_cases} // Each case is now verified via its own query.  Each can assume P(m)
    case C1(x) => ...ComplexProof1...
    case C2(x) => ...ComplexProof2...
    case C3(x) => ...ComplexProof3...
    case C4(x) => ...ComplexProof4...
    case C5(x) => ...ComplexProof5...
}
```

Often it seems to improve Z3 performance to consider a loop body separately from its surrounding context, and being able to do so without factoring out the body or retyping all of the invariants would be convenient.  Dust, in fact, [already does this automatically](https://github.com/Chris-Hawblitzel/rust/blob/f02c81e6efe374c511d80059dd56ad187504783b/verify/vir/src/sst_to_air.rs#L378).  One consequence, however, is that the loop invariants need to mention everything needed by the body.  The body *does not* inherit ambient information, e.g., from the `requires` clauses.
```
method BigLoop(x:int)
  requires x > 42
  ensures ComplexFunction(x)
{
  // Do some work
  var i := 0;
  while (i < x*x) 
    invariant I1
    invariant I2
    ...
    invariant In
  {
    // Complex loop body
  }
  // Do a bit more work
}
```


