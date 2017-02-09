Case 1. Concrete Cogent type vs. C type

e.g.
```
struct A { 
  u8 f1;  /*@ f1 < 256 @*/
  X_c f2;
  int magic;  /*@ drop; default (-1) @*/
};
```
will generate (in Cogent)
```
data A = { U8 f1, X f2 }
new_A : (World, U8, X) -> (World, Option A)
new_A (w,x,y) = let (w',ma) = alloc_A w
                in ma
                  | Some a -> if x < 256 then a{f1=x,f2=y} else free_X b; (w',None)
                  | None   -> (w',None)
alloc_A : World -> (World, Option A)
free_A: (World, A) -> World
```
and in C
```
A_c fromCogent_A ($ty:(A) arg) {
  A_c a;
  assert (arg.f1 < 256);
  a.f1 = arg.f1;
  a.f2 = arg.f2;
  return a;
}

$ty:(A) toCogent_A (A_c arg) {
  $ty:(A) a;
  assert (arg.f1 < 256);
  a.f1 = arg.f1;
  a.f2 = arg.f2;
  a.f3 = -1;
  return a;
}

// also we might be able to generate C definitions for `alloc_A` and `free_A`.
```

NOTE: Having annotations on C types in general is not a good idea, because many of these C types are from the kernel. Doing so will imply that we have to duplicate/change the kernel files or libraries.

Case 2. Abstract Cogent type vs. C type

[@zilinc](https://github.com/zilinc) thinks this feature is questionable. Think about the reasons why you'd want to use an abstract Cogent type instead of a concrete one:
* a type which the user wants to have a customised mapping to C (e.g. `CString`, architecture dependent types);
* a type which cannot be expressed in Cogent because of the linear type system (e.g. a record in which two fields point to the same location/region, which violates linearity).

In the former case, the compiler won't have enough information on how to map, that's why we say it's customised. In the later case, having such access functions will lead to linearity violation, in the same way as you defined them in Cogent (unless we have dynamic access to Cogent's typechecker).