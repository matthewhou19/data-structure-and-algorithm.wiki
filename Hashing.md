## **Hashing.**

Instead of using the entire key, represent entire key by a smaller value. In Java, we hash objects with a hashCode() method that returns an integer (32 bit) representation of the object.

We use hashing techniche to help us search items in collection by its key.

### HashTable


The key idea of Hash Table is to use a hash function to `map keys to buckets`. To be more specific,

1. When we insert a new key, the hash function will decide which bucket the key should be assigned and the key will be stored in the corresponding bucket;
2. When we want to search for a key, the hash table will use the `same` hash function to find the corresponding bucket and search only in the specific bucket.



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
