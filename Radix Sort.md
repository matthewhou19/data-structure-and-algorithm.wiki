
## Counting Sort

Suppose you have an array of one million strings, but you happen to know that there are only three unique string values in it: “cat”, “dog”, and “person”. How would you sort the array into lexicographical order? If you used merge sort or quicksort, your runtime would be proportional to N log N, where N is ~one million. Can you do better?


1. First create an int array of size three. Call it the `counts` array. It will count the total number of each type of String.
2. Iterate through your array. Every time you find a cat, increment `counts[0]` by 1. Every time you find a dog, increment `counts[1]` by 1. Every time you find a person, increment `counts[2]` by 1. As an example, the result could be this:
3. Next, create a new array that will be your sorted array. Call it `sorted`.
4. Create a new array, called `starts`, that holds the first “dog” would go in the new array?
5. Now iterate through all of your Strings, and put them into the right spot. When I find the first “cat”, it goes in `sorted[starts[0]]`. When I find the first “dog”, it goes in `sorted[starts[1]]`. What about when I find the second “dog”? It goes in `sorted[starts[1]+1]`, of course. Or, an alternative: I can just increment `starts[1]` every time I place a “dog”. Then the next “dog” will always go in `sorted[starts[1]]`.


### Radix Sort


A key realization is the following: given two three-digit numbers (say, 536 and 139), it is possible to sort these numbers using a subroutine that sorts one digits-place at a time. There are two ways to do this:

* First use the subroutine to sort everything on the least important (right-most) digit. Then sort everything on the next digit to the left. Continue, until you reach the left-most digit. This strategy requires the subroutine sorts to be stable.
* First sort everything on the most-important (left-most) place and group all the items into buckets according to the value they take on in that digit. Recursively sort each bucket on the next highest digit. After your buckets have been sorted, concatenate your buckets back together.

It is important to note that the time Radix Sort takes depends on the width of the longest element it has to sort. Radix sort is considered to run in linear time for a list of integers in Java since integers in Java have a fixed/maximum number of digits. For Strings, the sort runs in `O(N*M)` time where `N` is the number of Strings and `M` is the length of the longest String. We omit the `R` radix value in the runtime seen in lecture because it is constant for sorting within the the same radix system.
