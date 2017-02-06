Case 1. Concrete Cogent type vs. C type

e.g.
```
struct A { 
  u8 f1;  /*@ f1 < 256 @*/
  X_c f2;
  int magic;  /*@ drop @*/
};
```
will generate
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
