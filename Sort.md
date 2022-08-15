# Sort

|                | Memory          | Compares    | Notes                                                                          | Stable? |
| -------------- | --------------- | ----------- | ------------------------------------------------------------------------------ | ------- |
| Heapsort       | Θ(1)           | Θ(N log N) | Bad caching (61C)                                                              | No      |
| Insertion      | Θ(1)           | Θ(N * N)   | Best for almost sorted and N < 15                                              | Yes     |
| Mergesort      | Θ(N)           | Θ(N log N) | Fastest stable sort                                                            | Yes     |
| Quicksort LTHS | Θ(log N)       | Θ(N log N) | Fastest sort                                                                   | No      |
| Bubble Sort    | O(N * N)        | O(1)        | really slow                                                                    | Yes     |
| counting sort  | O(N + K)        | O(N + K)    | only works for characters or integer(large range of Integer will become slow) | Yes     |
| radix sort     | O(w * N + W *K) | O(N + K)    | works for String and large Integer                                             | Yes     |

## Fundamentals of Sorting

The fundamental problem of sorting is all about ordering a collection of items. How you order these items is entirely based on the method of comparison.

```java
import java.util.Arrays;

public class Solution {
    public void sortByLength(String[] arr) {
        // Sorts a list of string by length of each string
        Arrays.sort(array, new StringCompare());
    }
}

public class StringCompare implements Comparator<String> {
    public int compare(String s1, String s2) {
        if (s1.length() > s2.length()) {
            return 1;
        } else if (s1.length() < s2.length()) {
            return -1;
        }
        return 0;
    }
}
```

### **Inversion**

An important concept in sorting is  **inversions** . An inversion in a sequence is defined as a pair of elements that are out of order with respect to the ordering relation. To understand this idea better, let's consider our earlier string example, where the ordering relation was defined by the length of the string:

\text{[“are”, “we”, “sorting”, “hello”, “world”, “learning”]}**[“are”, “we”, “sorting”, “hello”, “world”, “learning”]**

Clearly, the above list is not sorted according to the lengths of strings, but what if you had to define a metric for how “out of sort” it was? Inversions provide a way to define that. In the above unsorted list, we have the following inversions:

\text{(“are”, “we”)}**(“are”, “we”)**, \text{(“sorting”, “hello”)}**(“sorting”, “hello”)**, and \text{(“sorting”, “world”)}**(“sorting”, “world”)**

The more inversions present, the more out of order the list is. In fact, the concept of inversions introduces an alternative definition of sorting: Given a sequence of elements with n inversions, a  **sorting algorithm is a sequence of operations that reduces inversions to 0** .

### Stability

The next important concept in sorting that we will refer back to is the **stability** of sorting algorithms. The key feature of a stable sorting algorithm is that it will preserve the order of equal elements. In our earlier string example with the string length ordering comparison, our original sequence was \text{[“hello”, “world”, “we”, “are”, “learning, “sorting”]}**[“hello”, “world”, “we”, “are”, “learning, “sorting”]**

There are two valid sorts for this sequence:

1. \text{[“we”, “are”, “hello”, “world”, “sorting”, “learning”]}**[“we”, “are”, “hello”, “world”, “sorting”, “learning”]**
2. \text{[“we”, “are”, “world”, “hello”, “sorting”, “learning”]}**[“we”, “are”, “world”, “hello”, “sorting”, “learning”]**

We consider (1) to be a stable sort since the equal elements “hello” and “world” are kept in the same relative order as the original sequence.

## **Selection Sort**

Traverse the whole array to find the smallest element.  Runtime : O(N * N)

Suppose you had to sort a pile of books by their weight, with the heaviest book on the bottom and the lightest book on the top. One reasonable method of sorting is to go through your books, find the heaviest book, and then place that at the bottom. After that, you can then find the next heaviest book in the remaining pile of books and place that on top of the heaviest book. You can continue this approach until you have a sorted pile of books. This concept is exactly what the selection sort does.

## Bubble Sort

Bubble sort proceeds to consider two adjacent elements at a time. If these two adjacent elements are out of order (in this case, the left element is strictly greater than the right element), bubble sort will swap them. It then proceeds to the next pair of adjacent elements. In the first pass of bubble sort, it will process every set of adjacent elements in the collection once, making swaps as necessary. The core idea of bubble sort is it will repeat this process until no more swaps are made in a single pass, which means the list is sorted.

In terms of the running time of the algorithm, bubble sort’s runtime is entirely based on the number of passes it must make in the array until it’s sorted. If the array has n**n** elements, each pass will consider (n - 1)**(**n**−**1**)** pairs. In the worst case, when the minimum element is at the end of the list, it will take (n - 1)**(**n**−**1**)** passes to get it to the proper place at the front of the list, and then one more additional pass to determine that no more swaps are needed. Bubble sort, as a result, has worst case runtime of O(n^2)**O**(**n**2**)**. The space complexity of bubble sort is O(1)**O**(**1**).

## heap sort

The key idea for in-place heapsort involves a balance of two central ideas:
(a) Building a heap from an unsorted array through a “bottom-up heapification” process, and
(b) Using the heap to sort the input array.

Heapsort traditionally uses a max-heap to sort the array, although a min-heap also works, but its implementation is a little less elegant.

Algorithm for “bottom-up heapification” of input into max-heap. Given an input array, we can represent it as a binary tree. If the parent node is stored at index i, the left child will be stored at index 2i + 1 and the right child at index 2i + 2 (assuming the indexing starts at 0).
To convert it to a max-heap, we proceed with the following steps:

1. Start from the end of the array (bottom of the binary tree).
2. There are two cases for a node
   * It is greater than its left child and right child (if any).
     * In this case, proceed to next node (one index before current array index)
   * There exists a child node that is greater than the current node
     * In this case, swap the current node with the child node. This fixes a violation of the max-heap property
     * Repeat the process with the node until the max-heap property is no longer violated
3. Repeat step 2 on every node in the binary tree from bottom-up.

A key property of this method is that by processing the nodes from the bottom-up, once we are at a specific node in our heap, it is guaranteed that all child nodes are also heaps. Once we have “heapified” the input, we can begin using the max-heap to sort the list. To do so, we will:

1. Take the maximum element at index 0 (we know this is the maximum element because of the max-heap property) and swap it with the last element in the array (this element's proper place).
2. We now have sorted an element (the last element). We can now ignore this element and decrease heap size by 1, thereby omitting the max element from the heap while keeping it in the array.
3. Treat the remaining elements as a new heap. There are two cases:
   * The root element violates the max-heap property
     * Sink this node into the heap until it no longer violates the max-heap property. Here the concept of "sinking" a node refers to swapping the node with one its children until the heap property is no longer violated.
   * The root element does not violate the max-heap property
     * Proceed to step (4)
4. Repeat step 1 on the remaining unsorted elements. Continue until all elements are sorted.

The key aspect that makes heapsort better than selection sort is the running time of the algorithm is now O(N \log N)**O**(**N**log**N**). This is a result of the fact that removing the max element from the heap, which is the central operation in the sort is a O(\log N)**O**(**lo**g**N**) operation, which has to be performed in the worst case N - 1**N**−**1** times. Note that in-place heapification is an O(N)**O**(**N**) [operation](https://stackoverflow.com/questions/9755721/how-can-building-a-heap-be-on-time-complexity), so it has no impact on the worst-case time complexity of heapsort.

In terms of space complexity, since we are treating the input array as a heap and creating no extra space (all operations are in-place), heapsort is O(1)**O**(**1**).

## Merge Sort

## Insertion Sort

Every time we encounter a book that is lighter than the book above it, we'll move the book up until it is in its appropriate place. Repeating this for the entire pile of books, we will get the books in sorted order.

This is the core intuition behind insertion sort. Given a collection of integers, you can sort the list by proceeding from the start of the list, and every time you encounter an element that is out of order, you can continuously swap places with previous elements until it is inserted in its correct relative location based on what you’ve processed thus far.

In terms of efficiency of this approach, the worst possible input is a reversed list, where every element has to be inserted at the very beginning of the list, which leads to a total of 1 + 2 + \ldots + (n - 1)**1**+**2**+**…**+**(**n**−**1**)** or O(n^2)**O**(**n**2**)** swaps. The space complexity of insertion sort is O(1)**O**(**1**). All operations are performed in-place.

Despite the O(n^2)**O**(**n**2**)** time complexity, in practice, there are a couple of advantages to insertion sort.

For one, it is a  **stable sort** . By design of its implementation, we will never swap an element later in the list with an equal element earlier in the list. But more importantly, there are cases where insertion sort may actually be the best sort.

Generally, on almost sorted arrays where the number of inversions is relatively small compared to the size of the array, insertion sort will be quite fast since the number of swaps required will be low on almost sorted arrays.

Next, insertion sort can also be the best choice on small arrays. This is more of an empirical observation based on experiments, but it is one that you should be aware of. Many sorting functions have a quick check for the size of the collection and if that value is below a threshold, the program will default to insertion sort.

## Quick Sort

Theoretical analysis:

* Best case: Θ(N log N)
* Worst case: Θ(N2)
* Randomly chosen array case: Θ(N log N) expected

### Challenge

If pivot always lands somewhere “good”, Quicksort is Θ(N log N). However, the very rare Θ(N2) cases do happen in practice, e.g.

* Bad ordering: Array already in sorted order.
* Bad elements: Array with all duplicates.

How to optimal ?

1. shuffle be quick sort
2. select left most element as pivot
3. use  TH algorithms to partition

|                            | Pivot Selection Strategy | PartitionAlgorithmcol | Worst Case Avoidance Strategy | Time to sort 1000 arrays of 10000 ints |
| -------------------------- | ------------------------ | --------------------- | ----------------------------- | -------------------------------------- |
| Mergesort                  | N/A                      | N/A                   | N/A                           | 2.1 seconds                            |
| Quicksort L3S              | Leftmost                 | 3-scan                | Shuffle                       | 4.4 seconds                            |
| Quicksort LTHS             | Leftmost                 | Tony Hoare            | Shuffle                       | 1.7 seconds                            |
| **Quicksort PickTH** | Exact Median             | **Tony Hoare**  | **Exact Median**        | 10.0 seconds                           |

### Quick Select

Use Tony Hoare Partition

Worst asymptotic performance Θ(N2) occurs if array is in sorted order.

## Sort Algoritms Bound

1. **N! ∈ Ω((N/2)N/2)**
2. log(N!) ∈ Ω(N log N)
3. N log N ∈ Ω(log(N!))

Proof:

10!

* 10 * 9 * 8 * 7 * 6 * … * 1

5 * 5

* 5 * 5 * 5 * 5 * 5

We have that N! > (N/2)N/2

* Taking the log of both sides, we have that log(N!) > log((N/2)N/2).
* Bringing down the exponent we have that log(N!) > N/2 log(N/2).
* Discarding the unnecessary constant, we have log(N!) ∈ Ω(N log (N/2)).
* From there, we have that log(N!) ∈ Ω(N log N).
* log(N!) = log(N) + log(N-1) + log(N-2) + …. + log(1)
* N log N = log(N) + log(N) + log(N) + … log(N)
* Therefore N log N ∈ Ω(log(N!))

Let TUCS be the asymptotically fastest possible comparison sorting algorithm, possibly yet to be discovered.

* Worst case run-time of TUCS, R(N) is O(N log N). Why?
* Worst case run-time of TUCS, R(N) is also Ω(N).
  * Have to at least look at every item.

How many questions would you need to ask to definitely solve the generalized “puppy, cat, dog” problem for N items?

Answer: Ω(log(N!))

Hint: For N, we have the following argument:

* Decision tree needs N! leaves.
* So we need lg(N!) rounded up levels, which is Ω(log(N!))
