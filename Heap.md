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


### Insertion

1. add the element to the end
2. swim the last element until to his proper location

**Swim**

1. is top ?
2. is right location?
3. swap
4. swim the parent index


### Deletion

1. swap the last element to the head
2. delete the last element
3. sink the head element

**Sink**

1. is tail?
2. is right location?
3. swap
4. sink the child index



## Built in PriorityQueue

### Initial

```java
// In Java, a Heap is represented by a Priority Queue
import java.util.Collections;
import java.util.PriorityQueue;
import java.util.Arrays;

// Construct an empty Min Heap
PriorityQueue<Integer> minHeap = new PriorityQueue<>();

// Construct an empty Max Heap
PriorityQueue<Integer> maxHeap = new PriorityQueue<>(Collections.reverseOrder());

// Construct a Heap with initial elements. 
// This process is named "Heapify".
// The Heap is a Min Heap
PriorityQueue<Integer> heapWithValues= new PriorityQueue<>(Arrays.asList(3, 1, 2));  // O(n))
```

java pq 没法设定容量，初始设定从小到大
