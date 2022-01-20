# Concept

A string is actually an array of `unicode characters`. You can perform almost all the operations we used in an array.

# Property

## Compare Function

In C++

However, there is a problem:

> Can we use "==" to compare two strings?

It depends on the answer to the question:

> Does the language support `operator overloading`?

1. If the answer is `yes` (like C++), we `may` use "==" to compare two strings.
2. If the answer is `no` (like Java), we `may not` use "==" to compare two strings. When we use "==", it actually compares whether these two objects are the same object

```java
      System.out.println("Compared by 'compareTo':");
        System.out.println("s1 and \"Hello World\": " + (s1.compareTo("Hello World") == 0));
        System.out.println("s1 and s2: " + (s1.compareTo(s2) == 0));
        System.out.println("s1 and s3: " + (s1.compareTo(s3) == 0));
```

## Mutable or Immutable

`Immutable` means that you can't change the content of the string once it's initialized.

1. In some languages (like C++), the string is `mutable`. That is to say, you can modify the string just like what you did in an array.
2. In some other languages (like Java), the string is `immutable`. This feature will bring several problems. We will illustrate the problems and solutions in the next article.

You should be aware of `the time complexity` of these built-in operations.

For instance, if the length of the string is `N`, the time complexity of both finding operation and substring operation is `O(N)`.

Also, in languages which the string is immutable, you should be careful with the concatenation operation (we will explain this in next article as well).

Never forget to take the time complexity of built-in operations into consideration when you compute the time complexity for your solution.

# String method

* trim() return a string withoud space character at the head and tail
* split("")   may return empty string in the array !!!


## String transfer

## String to int

```java
String s="200";  
//Converting String into int using Integer.parseInt()  
int i=Integer.parseInt(s);  
```



# Alternative

1. If you did want your string to be mutable, you can convert it to ****a char ** **array** **.**

```java
public class Main {
    public static void main(String[] args) {
        String s = "Hello World";
        char[] str = s.toCharArray();
        str[5] = ',';
        System.out.println(str);
    }
}
```

**2. If you have to concatenate strings often, it will be better to use some other data structures like**  **`StringBuilder`** **. The below code runs ****in ****`O(n)`** ** complexity** **.**

```java
public class Main {
    public static void main(String[] args) {
        int n = 10000;
        StringBuilder str = new StringBuilder();
        for (int i = 0; i < n; i++) {
            str.append("hello");
        }
        String s = str.toString();
    }
}
```

# StringBuilder

[Oracle Documentation](https://docs.oracle.com/javase/7/docs/api/java/lang/StringBuilder.html)

## Constructor

* **[StringBuilder](https://docs.oracle.com/javase/7/docs/api/java/lang/StringBuilder.html#StringBuilder())** ()
* **[StringBuilder](https://docs.oracle.com/javase/7/docs/api/java/lang/StringBuilder.html#StringBuilder(java.lang.CharSequence))** ([CharSequence](https://docs.oracle.com/javase/7/docs/api/java/lang/CharSequence.html "interface in java.lang") seq)
* **[StringBuilder](https://docs.oracle.com/javase/7/docs/api/java/lang/StringBuilder.html#StringBuilder(int))** (int capacity)
* **[StringBuilder](https://docs.oracle.com/javase/7/docs/api/java/lang/StringBuilder.html#StringBuilder(java.lang.String))** ([String](https://docs.oracle.com/javase/7/docs/api/java/lang/String.html "class in java.lang") str)

## Method

* append(String)
* append(char[])
* append(char)
* append(CharSequence s, int start, int end)
* **[append](https://docs.oracle.com/javase/7/docs/api/java/lang/StringBuilder.html#append(char[],%20int,%20int))** (char[] str, int offset, int len)
* capacity()
* charAt(int index)
* delete(int start, int end)
* deleteCharAt(int index)
* indexOf(String)
* **[insert](https://docs.oracle.com/javase/7/docs/api/java/lang/StringBuilder.html#insert(int,%20java.lang.String))** (int offset, [String](https://docs.oracle.com/javase/7/docs/api/java/lang/String.html "class in java.lang") str)
* length()
* reverse()
* replace(int start, int end, String str)
* setCharAt()
* substring(int start)
* substring(int start, int end)
* toString()
