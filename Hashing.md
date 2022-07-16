## **Hashing.**

Instead of using the entire key, represent entire key by a smaller value. In Java, we hash objects with a hashCode() method that returns an integer (32 bit) representation of the object.

We use hashing techniche to help us search items in collection by its key.

`Hash Table` is a data structure which organizes data using `hash functions` in order to support `quick insertion and search`. In this article, we will take a look at the principle of the hash table.

### HashTable

The key idea of Hash Table is to use a hash function to `map keys to buckets`. To be more specific,

1. When we insert a new key, the hash function will decide which bucket the key should be assigned and the key will be stored in the corresponding bucket;
2. When we want to search for a key, the hash table will use the `same` hash function to find the corresponding bucket and search only in the specific bucket.

A **collision** resolution algorithm should solve the following questions:

1. How to organize the values in the same bucket?
2. What if too many values are assigned to the same bucket?
3. How to search for a target value in a specific bucket?

Typically, if N is constant and small, we can simply use an `array` to store keys in the same bucket. If N is variable or large, we might need to use `height-balanced binary search tree` instead.

* resizing array
* external chaining
* loader factor
* get hashcode() and modulo

### hashcode() function

java requires every object provide a method tha covert object to hashcode

hashcode()  equal()  一同更改

* 如果所有的hashcode为同一数字的倍数，那么hashcode在hashtable上的分布就会变得极其不平衡
* 如果object是可变的， 那么hashcode最好是地址
* 如果hashcode通过乘积的累加会很大，超过了Max_value那么就会产生溢出


## Application

### HashSet

duplication

### HashMap

* The first scenario to use a hash map is that we `need more information` rather than only the key. Then we can `build a mapping relationship between key and information` by hash map.

1. In the previous problems, the choice of key is comparatively straightforward. Unfortunately, sometimes you have to think it over to `design a suitable key` when using a hash table.


1. All values belong to the same group will be mapped in the same group.
2. Values which needed to be separated into different groups will not be mapped into the same group.
