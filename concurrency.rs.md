This is just a smattering of sketches for possible syntax in a future version of verified rust that considers concurrency. Based off of trying to reduce boilerplate in the idioms I've found while working on concurrent-linear-dafny.

```rust
// For dealing with mutexes / atomics, you have to attach invariants
// and it looks really unpleasant:
// e.g., we have this common pattern
//
// datatype S = S(mutex: Mutex<V>)
//
// predicate v_inv(v: V) { ...}
//
// Inv(s) {
//   forall v :: s.mutex.inv(v) <==> v_inv(v)
// }

type V

struct S {
  #[MutexInv((v) ->
    v_inv(v)
  )]
  mutex: Mutex<V>;

  #[ParameterizedMutexInv(
    i | 0 <= i < more_mutexes.len() ;
    more_mutexes[i] ;
    (v) -> vi_inv(v, i)
  )]
  more_mutexes: Vec<Mutex<V>>
}

// S::Inv is constructed automatically from the macros
// fn Inv(&self) -> bool {
//   (forall v :: self.mutex.inv(v) <==> v_inv(v))
//   && (forall v, i :: self.more_mutexes[i].inv(v) <==> vi_inv(v, i))
// }
//
// The ability to construct an `Inv` predicate isn't restricted in its usefulness
// to this domain, though. In general, for a big struct, we might want to intersperse
// invariants near the relevant field declarations.

// PCM stuff:

pub trait PCM: PartialOrd<Self> {
  pub fn valid(&self) -> bool;

  // We want some kind of syntactic sugar for dot.
  // `a · b` is obvious but hard to type
  // Maybe `++`?
  pub fn dot(a: &Self, b: &Self) -> Self;

  pub fn unit() -> Self;

  // usual lemmas about validity (assoc., comm., etc.)
  // (a <= b) must be equivalent to (exists c . dot(a, c) == b),
  //    but ideally will be easier to compute
}

// PCM will be auto-derivable for a struct if all fields are PCM.

// Tokens: for manipulating PCMs in ghost code

struct Token<pcm: PCM>
impl<pcm: PCM> Send for Token<pcm>

pub fn join<pcm: PCM>(a: Token<pcm>, b: Token<pcm>) -> (res: Token<pcm>)
  ensures res.get() == a.get() ++ b.get()

// We probably want a notation for tokens too. Something like ...
//    loc --> elem

// TransPCM lets us specify the transitions on the state:

pub trait TransPCM: PCM<Self> {
  fn transition(a: Self, b: Self) -> bool

  // (with the usual lemmas)
}

struct CentralState<A> {
  exc: bool;
  rc: nat;
  val: Option<A>;
}

struct RwLock<A> {
  central: Exclusive<CentralState<A>>;
  exc_pending: Exclusive<()>; 
  exc_obtained: Exclusive<()>; 
  shared_pending: nat;
  shared_obtained: A -> nat;
}

impl TransPCM for A {
  #[PCMTransition]
  fn start_exc_pending(rc: nat, val: Option<A>)
  {
    In!( CentralHandle(false, rc, val) );
    Out!( CentralHandle(true, rc, val) );
    Out!( ExcPendingHandle() );

    // any proof code needed for the invariant goes here

    // Other macros: Requires (pre-conditions for the transition)
    // Ensures (anything needed for the output to be well-formed, must be implied
    // by the pre-conditions and the inputs being Valid)
  }
}

// Another problem that comes up a lot is in the way that we pass around ghost state
// Usually it looks like this:
// In ghost-linear-dafny it looks something like this:
//
//    method m(glinear r: Token<RwLock<A>>, ghost rc: nat, ghost val: Option<A>)
//    returns (glinear r': Token<RwLock<A>>, glinear handle': Token<RwLock<A>>)
//    requires r.get() == CentralHandle(false, rc, val)
//    ensures r'.get() == CentralHandle(true, rc, val)
//    ensures handle'.get() == ExcPendingHandle
//    ensures r'.loc() == r.loc()
//    ensures handle'.loc() == r.loc()
//
// There are a bunch of things that make this annoying.
//
// 1. The 'requires' and 'ensures' are a pain, and often the easiest way to write them
//      is to have a lot of 'skolem' ghost parameters (like rc and val)
//
// 2. When a lot of this code builds up, it can be difficult to see at a glance which parts 
//      are ghost code and which aren't.
//
// 3. Threading the location variables through gets a little annoying.
//
// Regarding (2), we can start to appreciate Viper's approach a little more.
// (Since it treats resources as essentially just normal 'separation logic' assertions,
// they look like logic, not code.)
//
// That issue is mostly syntactic, and we can have a better way of passing 'glinear' arguments
// as in-arguments and out-arguments.
//
// For (1) and (3) ... I suspect we can solve this by allowing for 'implicit' arguments
// that are inferred via pattern matching?

pub fn do_transform()
implicit!(loc, rc, val);
glinear_in!(r matches loc --> CentralHandle(false, rc, val))
glinear_out!(r' matches loc --> CentralHandle(true, rc, val))
glinear_out!(handle' matches loc --> ExcPendingHandle())
{

  // implementation here
}

// Function with the exact same spec, which is implemented by calling the above
pub fn do_transform_wrapper()
implicit!(loc, rc, val);
glinear_in!(r matches loc --> CentralHandle(false, rc, val))
glinear_out!(r' matches loc --> CentralHandle(true, rc, val))
glinear_out!(handle' matches loc --> ExcPendingHandle())
{
  glinear_args!(r => r', handle')
  do_transform();
}
```