🐟 🐠

```js
"use veri strict";

// --> various kinds of functions
ghost function divides(v, u) { // 'ghost' == no implementation
    // --> quantifier syntax
    exists(k => k * u === v)
}
divides.pure = true;
divides.transparent = true;

function gcd(a /* : u64 */, b) // optional type hints in commetns
    // --> spec syntax
    ensures exists(k => k * return === a),
            exists(k => k * return === b),
            forall(d => (divides(a, d) && divides(b, d)) ==> d <= return)
    // (this is consistent with the 'where' clause in vanilla rust)
{
    // --> ghost variables and blocks
    var max = ghost(() => math::max(a, b));

    for c in window.math.max(a, b)..0
        decreases c
        invariant forall(cc => cc > c ==> !divides(a, c) || !divides(b, c))
    {
        // note the use of the === comparison
        if a % c === 0 && b % c === 0 {
            // --> vc assertions
            assert divides(a, c) && divides(b, c) // assert isn't a function, like 'return', semicolon optional
            return c;
        }
    }
}
gcd.pure = true;

ghost function Map() {}

/// Linear probing Hashtable
function Hashtable() {}

Hashtable.prototype.contents_from_storage = ghost function contents_from_storage(storage) { // return is implicitly ghost
    // --> map comprehension
    storage.filter_map(x => x)
}
Hashtable.prototype.contents_from_storage.pure = true;
Hashtable.prototype.contents_from_storage.transparent = true

ghost function slice_of_doubles(length) { // return is a 'slice' (dafny seq) of nats
    // --> list comprehension
    itertools.range(0, length).map(i => i * 2)
}
slice_of_doubles.pure = true;
slice_of_doubles.transparent = true;

ghost function TwoThings() {}

ghost function some_op(ghost two_things) -> ghost
    ensures return.a === two_things.a + 1,
            return.b === two_things.b
{
    // --> (no) field update syntax? just use the constructor with some fancier (de)construction syntax?
    var t = TwoThings;
    t.a = two_things.a + 1
    t.b = two_things.b;
}

// for the next example
// not transparent!
ghost function something(a /*: TwoThings */, b /*: TwoThings */) {
    // ...
}
something.pure = true;

// --> lemmas
window.proof(() => {
    ghost function something_transitive(a, b, c)
        requires something(a, b) && something(b, c)
        ensures something(a, c)
    {
        // --> calc, reveal
        calc {
            a == by { reveal something; }
            b == by { reveal something; }
            c
        }

        // --> limit proof scope (proof goes before the assertion, contrary to dafny's assert .. by)
        using(() => {
            reveal something;
        }).
        assert something(a, c) &&
               potentially_something_else(a, c)
    }

});
```