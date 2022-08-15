# Trie


| col1                 | Amortized averagecol | Worst casecol | Best case (miss) | Memory  |
| -------------------- | -------------------- | ------------- | ---------------- | ------- |
| Hash Table           | Θ(L)*               |               |                  | Θ(NL)  |
| BST                  |                      | Θ(L log N)   | Θ(1)            | Θ(NL)  |
| Trie (array map)     |                      | Θ(L)         | Θ(1)            | Θ(NLR) |
| Trie (HashMap)       |                      | Θ(L)         | Θ(1)            | Θ(NL)  |
| Trie (TreeMap)       |                      | Θ(L log R)   | Θ(1)            | Θ(NL)  |
| Ternary Search Tries |                      | Θ(NL)        | Θ(1)            | Θ(NL)  |


Typically, a trie is used to `store strings`. Each Trie node represents `a string` (`a prefix`). Each node might have several children nodes while the paths to different children nodes represent different characters. And the strings the child nodes represent will be the `origin string` represented by the node itself plus `the character on the path`.



It is worth noting that the `root` node is associated with the `empty string`.

One important property of Trie is that all the descendants of a node have a common prefix of the string associated with that node. That's why Trie is also called `prefix tree`.


Trie is widely used in various applications, such as **autocomplete**, **spell checker,** etc. We will introduce the practical applications in later chapters.

## API

```java
public interface Trie {
    public void insert(String word);
    //Returns true if the string word is in the trie (i.e., was inserted before), and false otherwise.
    public boolean search(String word);

    //Returns true if there is a previously inserted string word that has the prefix, and false otherwise.
    public boolean startsWith(String prefix);

    public String longestPrefixOf(String  word);

    public List<String> keysWithPrefix(String prefix);
}
```



## Implementation



### Array
