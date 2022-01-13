## Definition

First-in-first-out Data Structure

![](image/Queue/1642041240998.png)

## Impelmentation

### Circular Queue

leetcode 622.Design Circular Queue

## Built in Collection

[queue in java](https://docs.oracle.com/en/java/javase/11/docs/api/java.base/java/util/Queue.html)

* initiate

```java
Queue<Integer> q = new LinkedList();
```

* methods
  | col1  | return type | explaination                                                        |
  | ----- | ----------- | ------------------------------------------------------------------- |
  | offer | boolean     | insert an element, return true when success, else false             |
  | peek  | E           | return head element of the queue, but do not remove                 |
  | poll  | E           | remove head element of the queue,and return it.return null if empty |
