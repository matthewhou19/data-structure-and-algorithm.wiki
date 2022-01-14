![](image/2D Array/1642198587817.png)# Initial

```java
System.out.println("Example I:");
        int[][] a = new int[2][5];
        printArray(a);
        System.out.println("Example II:");
        int[][] b = new int[2][];
        printArray(b);
        System.out.println("Example III:");
        b[0] = new int[3];
        b[1] = new int[5];
        printArray(b);
```


# Built in structure

In some languages, the multidimensional array is actually `implemented internally as a one-dimensional array` while in some other languages, there is `actually no multidimensional array` at all.

## C++

**C++ stores the two-dimensional array as a one-dimensional array.**

![1642198587817.png](image/2D Array/1642198587817.png)
