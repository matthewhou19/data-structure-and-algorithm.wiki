Definition

A binary search tree is a rooted binary tree with the BST property.

**BST Property:**

For every node X in the tree:

* Every key in the left subtree is less than X’s key.
* Every key in the right subtree is greater than X’s key.
* **No duplicate keys allowed!**

BST has potential performance issue if they are too tall. And the time complexity is depends on the hight of the tree.

We have saveral methods to reduce the hight of the tree.

* Rotate a node
  if (root.left hight > root.right hight) then we can rotate the root to the right , that can reduce the hight of root.left by 1 and increase the hight of root.right by 1. That make the tree more "balence".
* B tree (2- 3 tree of  2-3-4 tree or even more  2 - 3- 4- .....-999- 1000 tree this acturely is the java treeSet implementation);

## Red Black tree is techonology we use BST to implement a 2- 3 tree.

Any BST that maintains an isometry with a 2-3 tree has these properties:

* No node has two red links (otherwise it’d be like a 4 node).
* Every path from root to a leaf has same number of black links.
* Red links lean left (idiosyncratic to our textbook), see [Red-Black Tree](http://en.wikipedia.org/wiki/Red%E2%80%93black_tree).
* Also called a “left leaning red black binary search tree (LLRB)”.

insert  delete  red black tree  just like  think about how a 2 -3 tree will do when inserting or deleting


### Range Find

For example if we are searching for items between 76 and 561, and we are currently at a node with label 76, we should not search the left subtree. We call this process *pruning* the search. With this technique, the runtime to complete the range finding process is **Θ**(**R**+**log**N)), where R is the number of matches. Range finding is the equivalent of finding all items on a line that are between two points.


### spaital finding
