## Functional Programming In Java

### Functional Interface

Originally, the term **Functional Interface** was introduced in Java 8.
In a nutshell, a **Functional Interface** is an interface that contains only **one** *abstract* method:
```java
@FunctionalInterface /* Annotation is Optional */
interface Executable {
    void execute();
} 
```
Since Java 8, it has been allowed for interfaces to contain *default* and *static* methods,
i.e. Java **Functional Interface** can contain any quantity of *default* and *static* methods, but only one *abstract* method:
```java
// This interface is still functional
interface Function<T, R> {
    // The only abstract method
    R apply (T t);

    default <V> Function<T, V> andThen(Function<? super R, ? extends V> after) {
        // Implementaion
    }

    static <T> Function<T, T> identity() {
        // Implementaion
    }
} 
```
Java's *default* and *static* functional interface methods make functional composition possible. 
Assume we have two classes that implement `Function`:
```java
class TripleInt implements Function<Integer, Integer> {
    @Override
    // Returns the tripled int
    public Integer apply(final Integer i) {
        return i * 3;
    }
}

class IncrementInt implements Function<Integer, Integer> {
    @Override
    // Returns the incremented int
    public Integer apply(final Integer i) {
        return i + 1;
    }
}
```
So we can instantiate these 2 functions and compose a new function using `andThen()` default method:
```java
Function<Integer, Integer> triple = new TripleInt();
Function<Integer, Integer> increment = new IncrementInt();

Function<Integer, Integer> trippleAndThenIncrement = tripple.andThen(increment);

trippleAndThenIncrement.apply(10); // (10 * 3) + 1 = 31
```
The order of composition matters and is the same as the order of function calls:
```java
Function<Integer, Integer> incrementAndThenTriple = increment.andThen(triple);

incrementAndThenTriple.apply(10); // (10 + 1) * 3 = 33
```

### Lambda Expression

Java also allows instantiating an *anonymous* interface from a functional interface:
```java
Function<Integer, Integer> triple = new Function<Integer, Integer>() {
    @Override
    public Integer apply(final Integer i) {
        return i * 3;
    }
};
```
**Lambda Expressions** is a syntactic improvement of Java 8.
A lambda expression (or simply a **lambda**) is a concise way to express an *anonymous* interface.
The main difference is that, unlike *lambda*, an *anonymous* interface can have a state.
In other words, a *lambda*  is a *function* which can be created without belonging to any class.


A functional interface can be implemented by *lambda*:
```java
Function<Integer, Integer> triple = i -> i * 3;
```
