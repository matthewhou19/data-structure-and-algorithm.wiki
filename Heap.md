## Priority Queue

```java
public interface MinPQ<Item extends Comparable<Item>> {
    public void add(Item x);
    public Item getSmallest();
    public Item removeSmallest();
    public int size();
}

```

Heap is method to implement PQ.


There a lot of methods to implement PQ.

* ordered Array
* Balenced BST
* HashTable
* Heap


## Heap

Binary min-heap: Binary tree that is complete and obeys min-heap property.

* Min-heap: Every node is less than or equal to both of its children.
* Complete: Missing items only at the bottom level (if any), all nodes are as far left as possible.

 We use array to represent a heap.
