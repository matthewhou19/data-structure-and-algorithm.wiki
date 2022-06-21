## API

* `connect(int p, int q)` (called `union` in our optional textbook)
* `isConnected(int p, int q)` (called `connected` in our optional textbook)
* `find(int p)`: The `find()` method is defined so that `find(p) == find(q)` iff `connected(p, q)`. We did not use this in class, but it’s in our textbook.

## Description

* Number of elements N can be huge.

* Number of method calls M can be huge.


## Implementations


### **Quick find.**

This is the most natural solution, where each object is given an explicit number. Uses an array `id[]` of length N, where `id[i]` is the bucket number of object `i` (which is returned by `find(i)`). To connect two objects `p` and `q`, we set every object in `p`’s bucket to have `q`’s number.

* `connect`: May require many changes to `id`. Takes Θ(N) time, as algorithm must iterate over the entire array.
* `isConnected` (and `find`): take constant time.

Performing **M**M operations takes **Θ**(**M**N)**time in the worst case. If **M**M is proportional to **N**N, this results in a **Θ**(**N**2**) runtime.



### **Quick union.**

An alternate approach is to change the meaning of our `id` array. In this strategy, `id[i]` is the parent object of object `i`. An object can be its own parent. The `find()` method climbs the ladder of parents until it reaches the root (an object whose parent is itself). To connect `p` and `q`, we set the root of `p` to point to the root of `q`.

* `connect`: Requires only one change to `id[]`, but also requires root finding (worst case **Θ**(**N**) time).
* `isConnected` (and `find`): Requires root finding (worst case **Θ**(**N**)time).

Performing **M**M operations takes **Θ**(**N**M)) time in the worst case. Again, this results in quadratic behavior if **M**M is proprtional to **N**N.
