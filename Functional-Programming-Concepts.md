A **functional programming** is a programming paradigm where programs are constructed by applying and composing functions.

## Functional Programming Principles

### Functions as First Class Objects

In functional programming, function is treated as *first-class* object, meaning that 
 - it can be bound to name (including local identifiers)
 - passed as arguments to other functions
 - and returned from other functions, just as any other data type can.

### Pure Functions

A function is **pure** if it has two properties:
 - Referential transparency:
   - the function always returns the same deterministic result for a given input
 - Lack of side effects:
   - the function does not mutate any state outside it anywhere 
   - the function does not perform any input/output operations

Example of pure function in Apex:
```apex
class Sum implements IIntBinaryOperator {
   public Integer apply(Integer a, Integer b) {
      return a + b;
   }
}

new Sum().apply(40, 2); // 42
```
Examples of non-pure functions in Apex:
```apex
class Sum implements IIntBinaryOperator {
   private Integer count = 0;
   // This function is not pure since it mutates a state
   public Integer apply(Integer a, Integer b) {
      count++;
      return a + b;
   }
}
```
```apex
class Insert implements ISObjectUnaryOperator {
   // This function is not pure because it performs a DML operation (I/O operation)
   public SObject apply(SObject operand) {
      insert operand;
      return operand;
   }
}
```
```apex
class Random implements IDoubleSupplier {
   // Although this function does not cause any side effect,
   // the returned result is non-deterministic
   public Double get() { 
      return Math.random();
   }
}
```

### Higher-Order Functions

A **higher-order function** takes one or more functions as arguments or returns another function as result:
```apex
class Action implements IRunnable {
   public void run() {
      System.debug('Running the function...');
   }
}

class Executor implements IExecutable {
   public void execute(IRunnable action) {
      action.run();
   }
}

// The higher order function sunce it takes another function as an argument
new Executor().execute(new Action()); 
```

### Partial Application and Currying

Higher-order functions enable *partial application* or *currying*.

**Partial Application** is the process of applying a function to *some* of its arguments.
A partially applied function gets returned for later use.

**Currying** is a technique of converting a function that takes multiple arguments 
into a sequence of functions that take a single argument.

For example, a function for calculating the volume of a cylinder can be represented 
as the following binary operator:
```apex
class CylinderVolume implements IDoubleBinaryOperator {
   public Double apply(Double radius, Double height) {
      return Math.PI * Math.pow(radius, 2) * height;
   }
}

Double cylinderVolume = new CylinderVolume().apply(5, 2); // 157.07963267948966
```
Then the curried `CylinderVolume` function will look like:
```apex
class CurriedCylinderVolume implements IDoubleFunction {
   public IDoubleUnaryOperator apply(Double radius) {
      return new CylinderVolumeWithRadius(radius);
   }
}

class CylinderVolumeWithRadius implements IDoubleUnaryOperator {
   private final Double radius;
   public Volume(Double radius) {
      this.radius = radius;
   }
   public Double apply(Double height) {
      return Math.PI * Math.pow(radius, 2) * height;
   }
}

new CurriedCylinderVolume().apply(5).apply(2); // 157.07963267948966
```
The *curried function* can be *partially applied* by passing just the `radius` to define 
a function for calculating the volume of a cylinder for specific `radius`. Then this
partially applied function can be passed as an argument:

```apex
IDoubleUnaryOperator cylinderVolumeWithRadiusOf5 = new CurriedCylinderVolume().apply(5);

cylinderVolumeWithRadiusOf5.apply(2); // 157.07963267948966
cylinderVolumeWithRadiusOf5.apply(3); // 235.61944901923448
```

### Function Composition

**Function composition** is an act or mechanism to combine simple functions to build more complicated ones.
*Default* and *static* methods of [Functional Abstract Classes](wiki/Functional-Programming-In-Apex#functional-abstract-class) 
make function composition possible.

Assume we have two classes that extends `IntUnaryOperator`:
```java
class TripleInt extends IntUnaryOperator {
   // Returns the tripled int
   public override Integer apply(final Integer i) {
      return i * 3;
   }
}

class IncrementInt extends IntUnaryOperator {
   // Returns the incremented int
   public override Integer apply(final Integer i) {
      return i + 1;
   }
}
```
So we can instantiate these 2 functions and compose a new function using `andThen()` default method:
```java
IntUnaryOperator triple = new TripleInt();
IntUnaryOperator increment = new IncrementInt();

IntUnaryOperator tripleAndThenIncrement = triple.andThen(increment);

tripleAndThenIncrement.apply(10); // (10 * 3) + 1 = 31
```
The order of composition matters and is the same as the order of function calls:
```java
IntUnaryOperator incrementAndThenTriple = increment.andThen(triple);

incrementAndThenTriple.apply(10); // (10 + 1) * 3 = 33
```

### Immutability

**Immutability** is the property of an entity whose state can't be modified after being instantiated,
and using *immutable* objects is one of the core principles of functional programming.
In Apex *primitives* are immutable by design at the language level,
but it is possible to create immutable class following the next steps:

- The class must be `final` (by default in Apex) so it can’t be extended.
- All the fields must be `private final`, and therefore the class cannot contain `setters`.
- All the fields must be initialized via a constructor performing deep copy.
- The `getters` should return a copy rather than the actual object reference.

```apex
public class ImmutablePerson {
    public final String name { get; private set; }
    public final Integer age { get; private set; }
    public final List<String> notes { 
        get {
            return (List<String>) JSON.deserialize(JSON.serialize(notes), List<String>.class);
        }
        private set;
    }
    public final Account account {
        get {
            return account.clone(true, true, true, true);
        }
        private set;
    }
    public final List<Contact> contacts {
        get {
            return contacts.deepClone(true, true, true);
        }
        private set;
    }
    
    public ImmutablePerson(
            final String name,
            final Integer age,
            final List<String> notes,
            final Account account,
            final List<Contact> contacts
    ) {
        this.name = name;
        this.age = age;
        this.notes = (List<String>) JSON.deserialize(JSON.serialize(notes), List<String>.class);
        this.account = account.clone(true, true, true, true);
        this.contacts = contacts.deepClone(true, true, true);
    }
}
```

### Recursion

Iteration (looping) in functional programming is usually accomplished via **recursion**.
Recursive functions invoke themselves, letting an operation be repeated until it reaches the base case.
In functional programming recursion is preferred over looping.

The *factorial* (for numbers up to `20`) can be calculated using simple `for` looping:

```apex
class Factorial implements ILongUnaryOperator {
   public Long factorial(Long n) {
      Long result = 1;
      for (Integer i = 2; i <= n; i++) {
         result = result * i;
      }
      return result;
   }
}

new Factorial().apply(5); // 120
```

It is also possible to calculate the factorial of a number using recursion:

```apex
class Factorial implements ILongUnaryOperator {
   public Long apply(Long n) {
      return n == 1 ? 1 : n * factorial(n - 1);
   }
}

new Factorial().apply(5); // 120
```

The same function is recursively called until it reaches the base case, and then it starts to calculate the result.

Recursive function is generally **slower** than non-recursive because it may require an extra memory 
to hold intermediate results.

### Monads

A **Monad** is ~~a monoid in the monoidal category of endofunctors equipped with functor composition as its product~~
😄 a structure that wraps a value, applies a set of transformations, and gets the value back with all transformations applied.
Also, a monad must follow the 3 rules (won't be covered in the guide) - *left identity*, *right identity*, and *associativity*.

Apex Stream Framework provides a few monads `Stream`, `Sequence`, and `Optional` with their variations.
```apex
OptionalSObject optionalAccountWithMaxAnnualRevenue = Stream.of(accounts)
        .filter(Account.Rating, 'Hot')
        .distinct(Account.Name)
        .max(Account.AnnualRevenue);
```
