# Sort


|                | Memory    | Compares    | Notes                             | Stable? |
| -------------- | --------- | ----------- | --------------------------------- | ------- |
| Heapsort       | Θ(1)     | Θ(N log N) | Bad caching (61C)                 | No      |
| Insertion      | Θ(1)     | Θ(N * N)   | Best for almost sorted and N < 15 | Yes     |
| Mergesort      | Θ(N)     | Θ(N log N) | Fastest stable sort               | Yes     |
| Quicksort LTHS | Θ(log N) | Θ(N log N) | Fastest sort                      | No      |

## **Selection Sort**

1. Traverse the whole array to find the smallest element.  Runtime : O(N * N)
2. Use heap sort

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
