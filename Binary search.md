## 3 Parts of a successful Binary Search

Binary Search is generally composed of 3 main sections:

1. ***Pre-processing*** - Sort if collection is unsorted.
2. ***Binary Search*** - Using a loop or recursion to divide search space in half after each comparison.
3. ***Post-processing*** - Determine viable candidates in the remaining space.

# **3 Templates for Binary Search**

## Template I

```java
int binarySearch(int[] nums, int target){
  if(nums == null || nums.length == 0)
    return -1;

  int left = 0, right = nums.length - 1;
  while(left <= right){
    // Prevent (left + right) overflow
    int mid = left + (right - left) / 2;
    if(nums[mid] == target){ return mid; }
    else if(nums[mid] < target) { left = mid + 1; }
    else { right = mid - 1; }
  }

  // End Condition: left > right
  return -1;
}
```

### Key Attributes:

* Most basic and elementary form of Binary Search
* Search Condition can be determined without comparing to the element's neighbors (or use specific elements around it)
* No post-processing required because at each step, you are checking to see if the element has been found. If you reach the end, then you know the element is not found

### Distinguishing Syntax:

* Initial Condition:`left = 0, right = length-1`
* Termination: `left > right`
* Searching Left: `right = mid-1`
* Searching Right: `left = mid+1`

### Usage

* Search for a unique value
* Search for a unique condition

  ```java
  //69. Sqrt(x)
  class Solution {
      public int mySqrt(int x) {
          // since mid * mid could be very large, we use long data type
          long num;

          if(x < 2) return x;
         // initial condition
          int left = 1;
          int right = x / 2 + 1; 
          while (left <= right) {
              int mid = (left + right) / 2;
              num =(long) mid * mid;
              // when left == right, num == x, we move left to mid + 1, and return right
              if (num > x) {
                  right = mid - 1;
              } else {
                  left = mid + 1;
              }

          }
          return right;
      }
  }
  ```

## Template II

左侧+

右侧不加

最后只剩一个数

如果左侧不加右侧加，则会由于除数总是round down的原因，出现mid永远到不了right的现象，因此会over time limit

Template III

左侧不加

右侧也不加

最后会剩下两个数

再逐一考虑left和right

34. Find First and Last Position of Element in Sorted Array
    y用了三种template

## Binary Search 的猜数字应用

719. Find K-th Smallest Pair Distance
720. Split Array Largest Sum

## Binary Search getKth element

[例题hard难度](https://leetcode.com/explore/learn/card/binary-search/146/more-practices-ii/1040)



### index binary search

240. Search a 2D Matrix II
