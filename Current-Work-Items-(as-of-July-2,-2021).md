# Big Items
- Compiling our code [Bryan]
	- Erasing ghost/annotations
	- Two steps of erasure (spec, then code)
- Dedicated syntax
	- Keeping Rust-like syntax
	- Ideally via parser generator
		- Ideally in Rust
- Datatypes, and (mutable) references (inout) [Andrea, [design doc](Language-Design,-Equality-and-References)]
- Traits
	- Needs design work
- Module functors?
	- Do in our own language and then encode in Rust?

# Small-Medium Items
- Mutually recursive functions [Bryan]
	- SCC computation, so we don't need functions topologically sorted in the file
- Pattern matching [Andrea]
- Hoist statements out of expressions
- Currently not handling variable shadowing
- Collections [if you pick this up, talk to Andrea about the `View` trait]
	- Vec, Seq, HashSet, Map
- Modules + datatype hiding
	- Datatype with all private fields should be abstract type elsewhere
	- Per module verification

# Long-Term
- Interactive debugging
- Decreases for `while` loops
- Benchmark performance and pick a reasonable multiplier when setting Z3's `rlimit`.


