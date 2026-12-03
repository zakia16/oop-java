https://users.cs.utah.edu/~germain/PPS/Topics/interfaces.html

## Object-Oriented Programming (OOP) Review

Object-Oriented Programming (OOP) is a programming approach organized around **objects**, which combine data and behavior.

OOP is built on four fundamental principles:

| **Principle** | **Description** |
|---|---|
| **Encapsulation** | Bundles data and methods together while controlling access to data. |
| **Abstraction** | Hides implementation details and exposes only essential functionality. |
| **Inheritance** | Allows a class to reuse and extend another class's properties and methods. |
| **Polymorphism** | Allows the same method to behave differently depending on the object. |

<p align="center">
  <img src="https://github.com/user-attachments/assets/33add195-4f94-4be3-9310-cbb894afbcad"
       width="800"
       alt="Four fundamental principles of object-oriented programming">
</p>

<p align="center">
  <sub>
    Image source: Adapted from
    <a href="https://www.geeksforgeeks.org/interview-prep/oops-interview-questions/">GeeksforGeeks – OOP Interview Questions</a>
  </sub>
</p>


---


## 1. Introduction to Interfaces

In the previous chapter, we learned about **abstract classes**, which allow us to define a common structure for related classes. Java also provides another mechanism for abstraction (hiding implementation details): **interfaces**.

<img width="536" height="300" alt="image" src="https://github.com/user-attachments/assets/1ab40de9-ed08-4b0b-a836-ce8d59aedeea" />

An **interface** in Java is a blueprint that defines a set of methods a class must implement. It specifies **what a class should do**, but generally does not define how the class performs those actions.
Think of an interface as a contract: any class that implements the interface agrees to provide implementations for its required methods.

### Real-World Example: USB Connection --------------------------

A USB port provides a standard connection that different devices can use.

- A keyboard uses the connection to send input.
- A mouse uses the connection to send movement information.
- A printer uses the connection to receive printing instructions.

Different devices follow the same connection standard but perform different tasks.

---

## 2. Creating an Interface

Java uses the `interface` keyword to declare an interface.

### Syntax

```java
interface InterfaceName {
    // constant fields
    // abstract methods
    // default methods
    // static methods
}
```
* InterfaceName: The name of the interface.
* Constant fields: Fields declared in an interface are implicitly public, static, and final.
* Abstract methods: Methods without a body that must be implemented by the classes that implement the interface.
* Default methods: Methods with a body that provide a default implementation.
* Static methods: Methods with a body that belong to the interface class itself.

A class uses the `implements` keyword to implement an interface.
---

## 3. Important Rules of Interfaces

Java interfaces follow several important rules:

1. An interface is declared using the `interface` keyword.
2. An interface cannot be instantiated directly.
3. A class uses `implements` to implement an interface.
4. A class must implement all inherited abstract methods unless the class is declared `abstract`.
5. Interface abstract methods are implicitly `public abstract`.
6. Interface variables are implicitly `public static final` (constants).
7. Interfaces do not have constructors.
8. A class can implement multiple interfaces.
9. An interface can extend multiple interfaces.

--

## Examples
### Example 1: Basic Interface

```java
interface AnimalStuff {
    void eat();
}

class Cat implements AnimalStuff {
    @Override
    public void eat() {
        System.out.println("Catfood.");
    }
}

public class Main {
    public static void main(String[] args) {
        AnimalStuff cat = new Cat();
        cat.eat();
    }
}
```

**Output:**

```text
Catfood.
```

[▶ Visualize the Code](https://pythontutor.com/visualize.html#code=interface%20AnimalStuff%20%7B%0A%20%20%20%20void%20eat%28%29%3B%0A%7D%0A%0Aclass%20Cat%20implements%20AnimalStuff%20%7B%0A%20%20%20%20public%20void%20eat%28%29%20%7B%0A%20%20%20%20%20%20%20%20System.out.println%28%22Catfood.%22%29%3B%0A%20%20%20%20%7D%0A%7D%0A%0Apublic%20class%20MainClass%20%7B%0A%20%20%20%20public%20static%20void%20main%28String%5B%5D%20args%29%20%7B%0A%20%20%20%20%20%20%20%20AnimalStuff%20cat%20%3D%20new%20Cat%28%29%3B%0A%20%20%20%20%20%20%20%20cat.eat%28%29%3B%0A%20%20%20%20%7D%0A%7D&curInstr=0&mode=display&origin=opt-frontend.js&py=java25)

Explanation
- interface AnimalStuff declares an interface named AnimalStuff.
- eat() defines a method that the implementing class must provide.
- implements AnimalStuff means Cat agrees to follow the interface.
- @Override indicates that Cat provides its implementation of the eat() method.

---


# Understanding `final` and `static` in Java

Before learning interface constants, let's understand two important Java keywords: `final` and `static`.

![Java final and static keywords](images/java-final-static.png)

<sub>Infographic created with assistance from OpenAI ChatGPT (2026).</sub>

---

## 1. The `final` Keyword

The `final` keyword prevents something from being changed. Its meaning depends on where it is used.

### A. `final` with Variables

A `final` variable cannot be reassigned after its first assignment.

```java
final double PI = 3.14159;

PI = 12.34;  // Error: cannot change a final variable
```

**Think of it this way:** A `final` variable is like a locked value. Once assigned, you cannot change it.

<details>
<summary>Show another example</summary>

```java
final int MAX_ATTEMPTS = 3;

System.out.println(MAX_ATTEMPTS);

// MAX_ATTEMPTS = 5;  // Error
```

</details>

**Naming convention:** Constants are usually written using all uppercase letters, with underscores between words.

Examples: `MAX_SPEED`, `PI`, `MAX_ATTEMPTS`.

### B. `final` with Classes

A `final` class cannot be extended. This means no other class can inherit from it.

```java
final class Animal {
    
}

// Error: Cannot extend a final class
class Cat extends Animal {

}
```


### C. `final` with Methods

A `final` method cannot be overridden by a child class.

Remember: In our inheritance chapter, we learned that a child class can override a method inherited from its parent class.

Using `final` prevents this.

```java
class Animal {
    public final void eat() {
        System.out.println("Animal is eating");
    }
}

class Cat extends Animal {
    // Cannot override the final eat() method 
    @Override             //Error: eat() in Cat cannot override eat() in Animal overridden method is final
    public final void eat() {
        System.out.println("Animal is eating");
    }
}
```


### D. `final` with Instance Variables

A `final` instance variable can be assigned a value when declared or inside the constructor. Once assigned, its value cannot be changed.

```java
public class Student {
    private final int ID;
    public Student(int id) {
        this.ID = id;
        this.ID = id + 2; // Error: variable ID might already have been assigned
    }
    public void changeId(){
        this.ID = 1234;   // Error: cannot assign a value to final variable ID
    }
}
```

Here, the student's ID is assigned through the constructor and cannot be reassigned afterward.
**Note**: `private` and `final` have different purposes. `private` controls access, while `final` prevents reassignment.

---


## **2. The `static` Keyword**

We have already used `static` in the `main()` method:

```java
public static void main(String[] args)
```

But what does `static` actually mean?

- The keyword `static` tells Java that something belongs to the **class**, not to an individual object.
- A `static` method belongs to the class rather than individual objects.
- A `static` variable is shared by all objects of that class.

### **A. Static Variables (Class Variables)**

A `static` variable is also called a **class variable** because it belongs to the class itself.

- A class variable is shared by all objects of that class.
- All objects access the same variable rather than having separate copies.
- We can access it using `ClassName.variableName` instead of `this.variableName`.
- It is useful for storing information shared by all objects, such as an object counter.

### **Example: Unexpected Behavior of a Static Variable**

Look at the following example:

```java
public class Student {
    static String name;

    public String getName() {
        return this.name;
    }

    public static void main(String[] args) {
        Student s1 = new Student();
        Student s2 = new Student();

        s1.name = "Ali";
        s2.name = "Sara";

        System.out.println(s1.getName());
    }
}
```

**Output:**

```text
Sara
```

**Why does this happen?**

[▶ Let's Visualize this Java code step-by-step in Python Tutor](https://pythontutor.com/visualize.html#code=public%20class%20Student%20%7B%0A%20%20%20%20static%20String%20name%3B%0A%0A%20%20%20%20public%20String%20getName%28%29%20%7B%0A%20%20%20%20%20%20%20%20return%20this.name%3B%0A%20%20%20%20%7D%0A%0A%20%20%20%20public%20static%20void%20main%28String%5B%5D%20args%29%20%7B%0A%20%20%20%20%20%20%20%20Student%20s1%20%3D%20new%20Student%28%29%3B%0A%20%20%20%20%20%20%20%20Student%20s2%20%3D%20new%20Student%28%29%3B%0A%0A%20%20%20%20%20%20%20%20s1.name%20%3D%20%22Ali%22%3B%0A%20%20%20%20%20%20%20%20s2.name%20%3D%20%22Sara%22%3B%0A%0A%20%20%20%20%20%20%20%20System.out.println%28s1.getName%28%29%29%3B%0A%20%20%20%20%7D%0A%7D%0A%0Apublic%20class%20MainClass%20%7B%0A%20%20public%20static%20void%20main%28String%5B%5D%20args%29%20%7B%0A%0A%20%20%7D%0A%7D&curInstr=0&mode=display&origin=opt-frontend.js&py=java25)


**Important:** Although Java allows accessing a static variable through an object, the recommended way is to use the class name:

```java
Student.name = "Sara";
```

### **Example: Using a Static Variable to Count Objects**

A common use of a static variable is to keep track of how many objects have been created.

```java
public class Student {
    String name;
    static int studentCount = 0;

    public Student(String name) {
        this.name = name;
        Student.studentCount++;
    }

    public static void main(String[] args) {
        Student s1 = new Student("Ali");
        Student s2 = new Student("Sara");
        Student s3 = new Student("John");

        System.out.println(s1.name);
        System.out.println(s2.name);
        System.out.println(s3.name);

        System.out.println("Total students: " + Student.studentCount);
    }
}
```

**Output:**

```text
Ali
Sara
John
Total students: 3
```

**How does it work?**

- Each student object has its own `name` variable.
- The `studentCount` variable is `static`, so it is shared by all student objects.
- Every time a new `Student` object is created, the constructor increases `studentCount` by one.
- After creating three objects, the total count is `3`.

### **B. Static Methods (Class Methods)**

A method declared with `static` belongs to the class rather than an individual object.

- A static method can be called using the class name without creating an object.
- A static method can directly access other static variables and static methods.
- A static method cannot directly access instance variables or instance methods because those belong to individual objects.
- A static method cannot use `this` because it does not belong to an individual object.

### **Example: Calling a Static Method**

```java
public class Calculator {

    public static int add(int a, int b) {
        return a + b;
    }

    public static void main(String[] args) {
        int result = Calculator.add(10, 20);

        System.out.println(result);
    }
}
```

**Output:**

```text
30
```

Notice that we called `add()` using the class name `Calculator`. We did not need to create a `Calculator` object.

---

## **3. Summary: `final` vs. `static`**

| Keyword | Purpose |
|---|---|
| `final` variable | Prevents the variable from being reassigned. |
| `final` method | Prevents a method from being overridden. |
| `final` class | Prevents a class from being extended. |
| `static` variable | Creates a variable shared by all objects of a class. |
| `static` method | Creates a method that belongs to the class rather than an individual object. |

**Remember:** `static` and `final` can also be used together. For example, interface variables in Java are implicitly `public static final`. This means they are shared class-level constants whose values cannot be reassigned.

---

## 3. Interface Constants

Now let's connect what we learned about `final` and `static` to interfaces.

Variables declared inside an interface are automatically:

- `public`
- `static`
- `final`

This means interface variables are constants. They must be initialized when declared, and their values cannot be changed.

### Example: Interface Constants

**Incorrect code:**

```java
interface AnimalStuff {
    int DAILY_FOOD_IN_GRAMS; // Error: variable must be initialized
    void eat();
}

public class Main {
    public static void main(String[] args) {
        System.out.println(AnimalStuff.DAILY_FOOD_IN_GRAMS);
    }
}
```

**Why does this cause an error?**

Interface variables are automatically `public static final`. Since `final` variables must be initialized when declared, `DAILY_FOOD_IN_GRAMS` must be assigned a value.

The following declarations are equivalent:

```java
int DAILY_FOOD_IN_GRAMS = 350;
```

```java
public static final int DAILY_FOOD_IN_GRAMS = 350;
```

**Solution:**

```java
interface AnimalStuff {
    int DAILY_FOOD_IN_GRAMS = 350;
    void eat();
}

public class Main {
    public static void main(String[] args) {
        System.out.println(AnimalStuff.DAILY_FOOD_IN_GRAMS);
    }
}
```

**Output:**

```text
350
```

### Explanation

- `DAILY_FOOD_IN_GRAMS` is a constant with a value of `350`.
- `public` means it can be accessed from outside the interface.
- `static` means it belongs to the interface itself.
- `final` means its value cannot be changed.
- `AnimalStuff.DAILY_FOOD_IN_GRAMS` accesses the constant directly using the interface name.

**Important:** Interface variables must be initialized when declared because they are automatically `final`.

---

## 4. Quick Review

| Keyword | Meaning |
|---|---|
| `final` variable | Cannot be reassigned |
| `final` method | Cannot be overridden |
| `final` class | Cannot be extended |
| `static` variable | Belongs to the class, not individual objects |
| Interface variable | Automatically `public static final` |

**Key takeaway:** The `final` keyword prevents changes, while `static` makes a variable or method belong to the class itself. Java automatically applies both to variables declared inside an interface.
===============================

### Example 2: Interface Constants

Interface variables are implicitly `public static final` (constants). (Rule 6)

```java

interface AnimalStuff {
    int DAILY_FOOD_IN_GRAMS; // Error: variable must be initialized
    int age;                  // Error: variable must be initialized 
    void eat();   
}

public class Main {
    public static void main(String[] args) {
        System.out.println(AnimalStuff.DAILY_FOOD_IN_GRAMS);
    }
}
```

**Solution:**

```java
interface AnimalStuff {
    int DAILY_FOOD_IN_GRAMS = 350;  // Error resolved
    int age = 2;                    // Error resolved, but this isn't a meaningful variable: not every cat has the same age. 
    void eat();
}

public class Main {
    public static void main(String[] args) {
        System.out.println(AnimalStuff.DAILY_FOOD_IN_GRAMS);
    }
}
```

**Output:**

```text
350
```

WE get an error because the following declarations are equivalent:

```java
int DAILY_FOOD_IN_GRAMS = 350;
```

```java
public static final int DAILY_FOOD_IN_GRAMS = 350;
```
**Important:** Interface constants must be initialized when declared, and their values cannot be changed afterward.




---

## 4. Implementing Multiple Interfaces

One important advantage of interfaces is that a Java class can implement **multiple interfaces**.

Unlike classes, Java does not allow a class to extend multiple classes. However, it allows a class to implement multiple interfaces.

### Example: Smartphone

A smartphone can perform several functions, such as taking pictures and playing music.

We can represent these behaviors using separate interfaces.

```java
interface Camera {

    void takePicture();
}

interface MusicPlayer {

    void playMusic();
}

class Smartphone implements Camera, MusicPlayer {

    @Override
    public void takePicture() {
        System.out.println("Taking a picture.");
    }

    @Override
    public void playMusic() {
        System.out.println("Playing music.");
    }
}

public class Main {

    public static void main(String[] args) {

        Smartphone phone = new Smartphone();

        phone.takePicture();
        phone.playMusic();
    }
}
```

**Output:**

```text
Taking a picture.
Playing music.
```

### Explanation

| Code | Explanation |
|---|---|
| `interface Camera` | Defines camera behavior. |
| `interface MusicPlayer` | Defines music player behavior. |
| `implements Camera, MusicPlayer` | Allows the class to implement both interfaces. |
| `takePicture()` | Implements the camera method. |
| `playMusic()` | Implements the music player method. |

**Key Point:** A class can implement as many interfaces as needed, allowing it to support different behaviors.

---

## 5. Interface Inheritance

An interface can inherit from another interface using the `extends` keyword.

Unlike classes, an interface can extend multiple interfaces.

### Example

```java
interface Animal {

    void eat();
}

interface Pet extends Animal {

    void play();
}

class Dog implements Pet {

    @Override
    public void eat() {
        System.out.println("Dog is eating.");
    }

    @Override
    public void play() {
        System.out.println("Dog is playing.");
    }
}

public class Main {

    public static void main(String[] args) {

        Dog dog = new Dog();

        dog.eat();
        dog.play();
    }
}
```

**Output:**

```text
Dog is eating.
Dog is playing.
```

### Explanation

- `Animal` defines the `eat()` method.
- `Pet` extends `Animal` and adds the `play()` method.
- `Dog` implements `Pet`.
- Because `Pet` inherits from `Animal`, `Dog` must implement both methods.

**Important:** A class that implements a child interface must implement all inherited abstract methods unless it is declared `abstract`.

---

## 6. Interfaces and Polymorphism

Interfaces can also be used to achieve runtime polymorphism.

An interface reference can refer to any object whose class implements that interface.

### Example: Payment System

```java
interface Payment {

    void pay(double amount);
}

class CreditCard implements Payment {

    @Override
    public void pay(double amount) {
        System.out.println("Paid $" + amount + " using Credit Card.");
    }
}

class PayPal implements Payment {

    @Override
    public void pay(double amount) {
        System.out.println("Paid $" + amount + " using PayPal.");
    }
}

public class Main {

    public static void main(String[] args) {

        Payment payment1 = new CreditCard();
        Payment payment2 = new PayPal();

        payment1.pay(100.00);
        payment2.pay(50.00);
    }
}
```

**Output:**

```text
Paid $100.0 using Credit Card.
Paid $50.0 using PayPal.
```

### Explanation

- `Payment` defines a common method called `pay()`.
- `CreditCard` and `PayPal` implement the interface differently.
- Both objects can be referenced using the `Payment` type.
- Java executes the appropriate overridden method at runtime.

**Key Idea:** Interfaces support polymorphism by allowing different classes to be used through the same interface reference.

---

## 7. Default and Static Methods in Interfaces

Modern Java interfaces can contain more than abstract methods.

They can also include `default` and `static` methods.

### Default Methods

A `default` method has a body and provides a default implementation that implementing classes can inherit or override.

```java
interface Animal {

    void makeSound();

    default void sleep() {
        System.out.println("Animal is sleeping.");
    }
}

class Dog implements Animal {

    @Override
    public void makeSound() {
        System.out.println("Dog barks.");
    }
}

public class Main {

    public static void main(String[] args) {

        Dog dog = new Dog();

        dog.makeSound();
        dog.sleep();
    }
}
```

**Output:**

```text
Dog barks.
Animal is sleeping.
```

### Static Methods

A `static` method belongs to the interface itself and is called using the interface name.

```java
interface Calculator {

    static int add(int a, int b) {
        return a + b;
    }
}

public class Main {

    public static void main(String[] args) {

        int result = Calculator.add(10, 5);

        System.out.println("Result: " + result);
    }
}
```

**Output:**

```text
Result: 15
```

**Note:** Default and static methods are useful features of modern Java interfaces. Private helper methods are also supported in interfaces starting with Java 9.

---

## 8. Abstract Classes vs. Interfaces

Both abstract classes and interfaces support abstraction, but they serve different purposes.

| Feature | Abstract Class | Interface |
|---|---|---|
| Declaration | `abstract class` | `interface` |
| Inheritance Keyword | `extends` | `implements` (for classes) |
| Multiple Inheritance | A class can extend only one class | A class can implement multiple interfaces |
| Variables | Can have instance variables | Variables are constants (`public static final`) |
| Constructors | Can have constructors | Cannot have constructors |
| Abstract Methods | Can contain abstract methods | Can contain abstract methods |
| Implemented Methods | Can contain regular methods | Can contain `default` and `static` methods |
| Purpose | Share common state and behavior | Define a contract for classes |

### When Should You Use Each?

**Use an abstract class when:**
- Related classes share common fields and methods.
- You need constructors to initialize shared data.
- You want to provide common functionality to subclasses.

**Use an interface when:**
- Different classes need to follow the same contract.
- Classes need to support multiple behaviors.
- You want unrelated classes to share common functionality requirements.

---

## 9. Quick Review

**1. What is an interface in Java?**

<details>
<summary>Show Answer</summary>

An interface is a blueprint that defines methods a class agrees to implement.

</details>

**2. Which keyword is used to declare an interface?**

<details>
<summary>Show Answer</summary>

The `interface` keyword.

</details>

**3. Which keyword does a class use to implement an interface?**

<details>
<summary>Show Answer</summary>

The `implements` keyword.

</details>

**4. Can an interface be instantiated directly?**

<details>
<summary>Show Answer</summary>

No. An interface cannot be instantiated directly. A class must implement it before its objects can be created.

</details>

**5. Can a class implement multiple interfaces?**

<details>
<summary>Show Answer</summary>

Yes. A Java class can implement multiple interfaces.

Example:

```java
class Smartphone implements Camera, MusicPlayer {
}
```

</details>

**6. Can an interface extend another interface?**

<details>
<summary>Show Answer</summary>

Yes. An interface can extend one or multiple interfaces using the `extends` keyword.

</details>

**7. What happens if a class does not implement all inherited abstract methods?**

<details>
<summary>Show Answer</summary>

The class must be declared `abstract`. Otherwise, Java reports a compilation error.

</details>

**8. What is the difference between an abstract class and an interface?**

<details>
<summary>Show Answer</summary>

An abstract class can contain instance variables, constructors, and implemented methods. An interface defines a contract and supports multiple interface implementation by a class.

</details>

**9. Can interfaces contain methods with implementations?**

<details>
<summary>Show Answer</summary>

Yes. Interfaces can contain `default` and `static` methods with implementations. They can also contain private helper methods.

</details>

**10. How do interfaces support polymorphism?**

<details>
<summary>Show Answer</summary>

An interface reference can refer to objects of different classes that implement the same interface. Each class can provide its own implementation of the interface methods.

</details>

---
- [Oracle Java Tutorials – Implementing an Interface](https://docs.oracle.com/javase/tutorial/java/IandI/usinginterface.html)

