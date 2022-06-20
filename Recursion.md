# Concept

> Recursion is an approach to solving problems using a function that calls itself as a subroutine.

The trick is that each time a recursive function calls itself, it reduces the given problem into subproblems. The recursion call continues until it reaches a point where the subproblem can be solved without further recursion.

A recursive function should have the following properties so that it does not result in an infinite loop:

1. A simple `base case` (or cases) — a terminating scenario that does not use recursion to produce an answer.
2. A set of rules, also known as `recurrence relation` that reduces all other cases towards the base case.

Note that there could be multiple places where the function may call itself.

# Alogorithms

## head - tail recursive

344. Reverse String

## head - head recursive

24. Swap Nodes in Pairsc

## 传递队尾element

206.Reverse Linked List

## Memorization

[Memoization](https://en.wikipedia.org/wiki/Memoization) is an optimization technique used primarily to **speed up** computer programs by **storing** the results of expensive function calls and returning the cached result when the same inputs occur again. (Source: wikipedia)

```java
import java.util.HashMap;

public class Main {

  HashMap<Integer, Integer> cache = new HashMap<Integer, Integer>();

  private int fib(int N) {
    if (cache.containsKey(N)) {
      return cache.get(N);
    }
    int result;
    if (N < 2) {
      result = N;
    } else {
      result = fib(N-1) + fib(N-2);
    }
    // keep the result in cache.
    cache.put(N, result);
    return result;
  }
}
```

70. Climbing Stairs

## 序列化与recursion

428. Serialize and Deserialize N-ary Tree

## Devide and Conquer

A divide-and-conquer algorithm works by ***recursively*** breaking the problem down into ***two*** or more subproblems of the same or related type, until these subproblems become simple enough to be solved directly [**[1]**](http://en.wikipedia.org/wiki/Divide-and-conquer_algorithm). Then one combines the results of subproblems to form the final solution.


1.** Divide.** Divide the problem {S}**S** into a set of subproblems: \{S_1, S_2, ... S_n\}**{**S**1****,**S**2,**.**.**.**S**n****} where {n \geq 2}**n**≥**2**, *i.e.* there are usually more than one subproblem.

2. **Conquer.** Solve each subproblem recursively.

3.** Combine. **Combine the results of each subproblem.



218. The Skyline Problem


## Backtracking

template

```python
def backtrack(candidate):
    if find_solution(candidate):
        output(candidate)
        return
  
    # iterate all possible candidates.
    for next_candidate in list_of_candidates:
        if is_valid(next_candidate):
            # try this partial candidate solution
            place(next_candidate)
            # given the candidate, explore further.
            backtrack(next_candidate)
            # backtrack
            remove(next_candidate)
```
