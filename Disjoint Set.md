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



### **Weighted quick union.**

Rather than `connect(p, q)` making the root of `p` point to the root of `q`, we instead make the root of the smaller tree point to the root of the larger one. The tree’s *size* is the *number* of nodes, not the height of the tree. Results in tree heights of **lg**Nlg⁡N.

* `connect`: Requires only one change to `id`, but also requires root finding (worst case **lg**Nlg⁡N time).
* `isConnected` (and `find`): Requires root finding (worst case **lg**Nlg⁡N time).

Warning: if the two trees have the same size, the book code has the opposite convention as quick union and sets the root of the second tree to point to the root of the first tree. This isn’t terribly important (you won’t be tested on trivial details like these).


### **Weighted quick union with path compression.**

When `find` is called, every node along the way is made to point at the root. Results in nearly flat trees. Making **M**M calls to union and find with **N**N objects results in no more than O(Mlog∗⁡N) array accesses, not counting the creation of the arrays. For any reasonable values of **N**N in this universe that we inhabit, log∗(N) is at most 5. It is possible to derive an even tighter bound, mentioned briefly in class (known as the [Ackerman function](https://en.wikipedia.org/wiki/Ackermann_function)).


In Real world we might use hashmap instead int array to implement DS



399. Evaluate Division
