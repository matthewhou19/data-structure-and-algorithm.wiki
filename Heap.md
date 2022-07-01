## Priority Queue

```java
public interface MinPQ<Item extends Comparable<Item>> {
    public void add(Item x);
    public Item getSmallest();
    public Item removeSmallest();
    public int size();
}

```

There are multiple ways to implement a Priority Queue, such as array and linked list. However, these implementations only guarantee **O**(**1**) time complexity for either insertion or deletion, while the other operation will have a time complexity of **O**(**N**). On the other hand, implementing the priority queue with Heap will allow both insertion and deletion to have a time complexity of *O*(**lo**g**N**). So, what is a Heap?Heap is method to implement PQ


There a lot of methods to implement PQ.

* ordered Array
* Balenced BST
* HashTable
* Heap


## Heap

Binary min-heap: Binary tree that is complete and obeys min-heap property.

* Min-heap: Every node is less than or equal to both of its children.
* Complete: Missing items only at the bottom level (if any), all nodes are as far left as possible.


A Heap has the following properties:

* Insertion of an element into the Heap has a time complexity of O(\log N)**O**(**lo**g**N**);
* Deletion of an element from the Heap has a time complexity of O(\log N)**O**(**lo**g**N**);
* The maximum/minimum value in the Heap can be obtained with O(1)**O**(**1**) time complexity.

We use array to represent a heap.
