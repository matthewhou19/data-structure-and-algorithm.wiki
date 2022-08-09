# Sort


|                | Memory    | Compares    | Notes                             | Stable? |
| -------------- | --------- | ----------- | --------------------------------- | ------- |
| Heapsort       | Θ(1)     | Θ(N log N) | Bad caching (61C)                 | No      |
| Insertion      | Θ(1)     | Θ(N * N)   | Best for almost sorted and N < 15 | Yes     |
| Mergesort      | Θ(N)     | Θ(N log N) | Fastest stable sort               | Yes     |
| Quicksort LTHS | Θ(log N) | Θ(N log N) | Fastest sort                      | No      |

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

## heap sort




## Merge Sort



## Insertion Sort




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
