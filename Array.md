## concepts

- array 的比喻，光盘盒

  [Account Login - LeetCode](https://leetcode.com/explore/learn/card/fun-with-arrays/521/introduction/3221/)
- What is an Array

  > An Array is a collection of items. The items could be integers, strings, DVDs, games, books—anything really. The items are stored in neighboring (contiguous) memory locations. Because they're stored together, checking through the entire collection of items is straightforward.
  >
- An Array must be set up with certain capacity when it is created. Because computer will reserve memory for the whole Array spaces whether you use all of them or not.
- Array 具有四个特性

  - capacity was set up when array was created
  - data type was certain when array was created
  - all the elements in array was stored in neigboring memory locations
  - elements can be `accessed randomly` since each element in the array can be identified by an array `index`.

## Operation

### Insert

[Account Login - LeetCode](https://leetcode.com/explore/learn/card/fun-with-arrays/525/inserting-items-into-an-array/3244/)

1. Inserting a new element at the end of the Array.

   只需要用一个外部variable记录数组的有效位置
2. Inserting a new element at the beginning of the Array.
3. Inserting a new element at any given index inside the Array.

   后两种则需要数组整列后移,详见算法中整列后移

### Delete

1. Deleting the last element of the Array.

   1. 只需要用一个外部variable记录数组的有效位置
2. Deleting the first element of the Array.
3. Deletion at any given index.

   后两种则需要数组整列前移,详见算法中整列前移

### Array in java

[Array in java](https://github.com/matthewhou19/Java/wiki/Array-#array-in-java)

### Array in Python

## Algorithms

### 利用数组的未使用空间（一般为逆序）

因为数组具有capacity不可更改性，所以我们如果从已使用空间开始解决问题，就一定会遇到数组整列位移的难题，所以如果数组有未使用空间，优先利用未使用空间

```java
//**88. Merge Sorted Array**

class Solution {
    public void merge(int[] nums1, int m, int[] nums2, int n) {
        //新数组的末尾，用来标记位置
        int location = m + n - 1;
        // 两队列只要有一列未完
        while (m > 0 || n > 0) {
        // 当两列都还有数值时，进行比较
            if (m > 0 && n > 0) {
                if (nums1[m - 1] > nums2[n - 1]) {
                    nums1[location] = nums1[m - 1];
                    location--;
                    m--;
                } else {
                    nums1[location] = nums2[n - 1];
                    location--;
                    n--;
                }
         // 当只有第二列有数值时，将第二列一次覆盖到第一列
            } else if (n > 0) {
                nums1[location] = nums2[n - 1];
                    location--;
                    n--;
        // 当只有第一列有数值时，无需覆盖直接跳出
        } else {
                break;
            }
    
    }}
}
```

### 双头指针，如果遇到边界条件在数组中部，就可以从数组两端开始解决问题

```java
//977. Squares of a Sorted Array

class Solution {
    public int[] sortedSquares(int[] nums) {
        int[] res = new int[nums.length];
        int left = 0;
        int right = nums.length - 1;
        for (int i = nums.length - 1; i > -1; i--) {
            int squ = 0;
            if (Math.abs(nums[left]) > Math.abs(nums[right])) {
                squ = nums[left];
                left++;
            } else {
                squ = nums[right];
                right--;
            }
            res[i] = squ * squ;
        }  
        return res;
    }
}
```

### 熟练掌握整列后移技术

```java
// **1089. Duplicate Zeros**
class Solution {
    public void duplicateZeros(int[] arr) {
        for (int i = 0; i < arr.length; i++) {
           if (arr[i] == 0) {
               // 遇到0后，从零这一位开始，整行后移一位
               for (int j = arr.length - 1; j > i; j--) {
                   arr[j] = arr[j - 1];
               }
               //整行后移之后，从后移后的下一位开始计数
               i++;
           }
        }
    }
}
```

### 熟练掌握整列前移技术

```java

//27.Remove Element
class Solution {
    public int removeElement(int[] nums, int val) {
        int count = nums.length;
//  这里容易出现一个mistake，当我们整列前移一位后，数组末尾一位就是一个废弃的数值，必须将这
//这个数值抛弃掉，不然就会干扰后面的运算，这里用的方法是在循环中，使用动态边界，减少count的值
        for(int i = 0; i < count; i++) {
            if (nums[i] == val) {
                if(i != nums.length - 1) {
                    for (int j = i + 1; j < nums.length; j++) {
                        nums[j - 1] = nums[j];
                    }
                    i--;
                }
                count--;
            }
        }
        return count;
    }
}
```

### 双指针顺序（一前一后）

生指针的本质，其实是读取和写入进行分离，快指针读取，慢指针写入

```java

// 26 remove duplicated number
class Solution {
    public int removeDuplicates(int[] nums) {
        //如果长度为零则无法实现快慢
        if (nums.length == 0) return 0;
        // 快指针
        int n = 1;
        // 慢指针
        int i = 0;
        //读取循环
        while(n < nums.length) {
            if (nums[n] == nums[i]) {
         
                n++;
            } else {
        //不一样时才写入
                i++;
                nums[i] = nums[n];
                n++;
            }
        }
        return i + 1;
    }
}
```

26， 941

### 指针行程的总和，应与数组长度相等·

```java
941. Valid Mountain Array
class Solution {
    public boolean validMountainArray(int[] arr) {
        if(arr.length < 3) return false;
        //左
        int l = 0; 
        //右
        int r = arr.length - 1;
        while (l < arr.length - 1 && arr[l + 1] > arr[l] ) {
            l++;
        }
        // 提前判断 ，如果 l走完了全程，或者压根没走，都return false
        if (l == 0 || l == arr.length - 1) return false;
        while (arr[r - 1] > arr[r] && r > 1) {
            r--;
        }
        if (l == r) return true;
        return false;
    }
}
```

### 双指针窗口

注意窗口成立的边界条件，当窗口成立，继续expand窗口，当窗口不成立，如何调整

```java
// 487 Max Consecutive Ones II
class Solution {
    public int findMaxConsecutiveOnes(int[] nums) {
        int left = 0;
        int right = 0;
        /窗口条件
        int zerosInWindow = 0;
        int max = 0;
        while (right < nums.length) {
            if (nums[right] == 0) {
                zerosInWindow++;
            }
            // 窗口不成立，调节窗口
            while(zerosInWindow == 2){
                if (nums[left] == 0) {
                    zerosInWindow--;
                }
                left++;
            }
            //调节后观测窗口
            max = Math.max(max, right - left + 1);
            //expand窗口
            right++;
        }
        return max;
    }
}
```

### Array in place 问题，关键在于利用哪里的空间，并且尽量留住信息

利用空间

```java
//977. Squares of a Sorted Array

class Solution {
    public int[] sortedSquares(int[] nums) {
        int[] res = new int[nums.length];
        int left = 0;
        int right = nums.length - 1;
        for (int i = nums.length - 1; i > -1; i--) {
            int squ = 0;
            if (Math.abs(nums[left]) > Math.abs(nums[right])) {
                squ = nums[left];
                left++;
            } else {
                squ = nums[right];
                right--;
            }
            res[i] = squ * squ;
        }  
        return res;
    }
}
```



### 用 array 代表Direction

```java
///286. Walls and Gates
class Solution {
    public void wallsAndGates(int[][] rooms) {
        // 四个方向
        int[][] directions = new int[][]{{1, 0},{0, 1}, {-1, 0}, {0, -1}};
        Queue<int[]> q = new LinkedList<int[]>();
        int GATE = 0;
        int INF = Integer.MAX_VALUE;
        int m = rooms.length;
        int n = rooms[0].length;
        for (int i = 0; i < m; i++) {
            for(int j = 0; j < n; j++) {
                if (rooms[i][j] == GATE) {
                    q.add(new int[]{i, j});
                }
            }
        }
        while(!q.isEmpty()){
            int[] curr = q.poll();
            for (int[] direction : directions) {
                // 每一个新方向迈出一步后的index
                int row = curr[0] + direction[0];
                int col = curr[1] + direction[1];
                if (row >= 0 && col >= 0 && row < m && col < n) {
                    if(rooms[row][col] == INF) {
                        rooms[row][col] = rooms[curr[0]][curr[1]] + 1;
                        q.add(new int[]{row, col});
                    }
                }
            }
        } 
    }
}
```

### 留存信息

- 一个格子留存两个 整数的信息   a * n + b = x  , 利用x除以a的余数和商来获取信息
- 一个格子里的整数，既要标记格子，又要


### 待解决问题

循环数组

单指针顺序

单指针逆序
