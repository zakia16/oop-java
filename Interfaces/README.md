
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


## 2. Creating & Implementing an Interface

Java uses the `interface` keyword to declare an interface. A class uses the `implements` keyword to implement an interface.

### Syntax

```java
interface InterfaceName {
    // constant fields: Fields declared in an interface are implicitly public, static, and final (must be initialized).
    // abstract methods: no body; must be implemented by non-abstract implementing classes
    // default methods: have a body; provide a default implementation.
    // static methods: have a body; belong to the interface itself, not an instance
}
```

---

### Key Rules of Interfaces

Java interfaces follow several important rules:

1. An interface is declared using the `interface` keyword.
2. A class uses `implements` to implement an interface.
3. Cannot be instantiated directly (new MyInterface() is invalid).
4. A class must implement all inherited abstract methods unless the class is declared `abstract`. Note: Interface abstract methods are implicitly `public abstract`.
5. Interface variables are implicitly `public static final` (constants).
6. Interfaces do not have constructors.
7. A class can implement multiple interfaces (`class Bat implements Flyer, Mammal`).
8. An interface can extend multiple interfaces (`interface FlyingMammal extends Flyer, Mammal`).

--

## Examples

### Example 1: Basic Interface

Remember the `Animal` abstract class from the previous chapter? Let's see how we can convert it into an interface.

[▶ Click here to review the Abstract Class Code](https://pythontutor.com/visualize.html#code=abstract%20class%20Animal%20%7B%0A%20%20%20%20abstract%20public%20void%20makeSound%28%29%3B%0A%7D%0A%0Aclass%20Dog%20extends%20Animal%20%7B%0A%20%20%20%20%40Override%0A%20%20%20%20public%20void%20makeSound%28%29%20%7B%0A%20%20%20%20%20%20%20%20System.out.println%28%22Woof!%22%29%3B%0A%20%20%20%20%7D%0A%7D%0A%0Aclass%20Cat%20extends%20Animal%20%7B%0A%20%20%20%20%40Override%0A%20%20%20%20public%20void%20makeSound%28%29%20%7B%0A%20%20%20%20%20%20%20%20System.out.println%28%22Meow!%22%29%3B%0A%20%20%20%20%7D%0A%7D%0A%0Aclass%20Bird%20extends%20Animal%20%7B%0A%20%20%20%20%40Override%0A%20%20%20%20public%20void%20makeSound%28%29%20%7B%0A%20%20%20%20%20%20%20%20System.out.println%28%22Tweet!%22%29%3B%0A%20%20%20%20%7D%0A%7D%0A%0Apublic%20class%20MainClass%20%7B%0A%20%20%20%20public%20static%20void%20main%28String%5B%5D%20args%29%20%7B%0A%20%20%20%20%20%20%20%20Animal%20dog%20%3D%20new%20Dog%28%29%3B%0A%20%20%20%20%20%20%20%20Animal%20cat%20%3D%20new%20Cat%28%29%3B%0A%20%20%20%20%20%20%20%20Animal%20bird%20%3D%20new%20Bird%28%29%3B%0A%0A%20%20%20%20%20%20%20%20dog.makeSound%28%29%3B%0A%20%20%20%20%20%20%20%20cat.makeSound%28%29%3B%0A%20%20%20%20%20%20%20%20bird.makeSound%28%29%3B%0A%20%20%20%20%7D%0A%7D&curInstr=0&mode=display&origin=opt-frontend.js&py=java25)

**Let's convert it into an interface!**

Make just two changes:

1. Replace `abstract class` with `interface`.
2. Replace `extends` with `implements` in the `Dog`, `Cat`, and `Bird` classes.

That's it! You've created your first interface.

[▶ View the Complete Solution](https://pythontutor.com/visualize.html#code=interface%20Animal%20%7B%0A%20%20%20%20abstract%20public%20void%20makeSound%28%29%3B%0A%7D%0A%0Aclass%20Dog%20implements%20Animal%20%7B%0A%20%20%20%20%40Override%0A%20%20%20%20public%20void%20makeSound%28%29%20%7B%0A%20%20%20%20%20%20%20%20System.out.println%28%22Woof!%22%29%3B%0A%20%20%20%20%7D%0A%7D%0A%0Aclass%20Cat%20implements%20Animal%20%7B%0A%20%20%20%20%40Override%0A%20%20%20%20public%20void%20makeSound%28%29%20%7B%0A%20%20%20%20%20%20%20%20System.out.println%28%22Meow!%22%29%3B%0A%20%20%20%20%7D%0A%7D%0A%0Aclass%20Bird%20implements%20Animal%20%7B%0A%20%20%20%20%40Override%0A%20%20%20%20public%20void%20makeSound%28%29%20%7B%0A%20%20%20%20%20%20%20%20System.out.println%28%22Tweet!%22%29%3B%0A%20%20%20%20%7D%0A%7D%0A%0Apublic%20class%20MainClass%20%7B%0A%20%20%20%20public%20static%20void%20main%28String%5B%5D%20args%29%20%7B%0A%20%20%20%20%20%20%20%20Animal%20dog%20%3D%20new%20Dog%28%29%3B%0A%20%20%20%20%20%20%20%20Animal%20cat%20%3D%20new%20Cat%28%29%3B%0A%20%20%20%20%20%20%20%20Animal%20bird%20%3D%20new%20Bird%28%29%3B%0A%0A%20%20%20%20%20%20%20%20dog.makeSound%28%29%3B%0A%20%20%20%20%20%20%20%20cat.makeSound%28%29%3B%0A%20%20%20%20%20%20%20%20bird.makeSound%28%29%3B%0A%20%20%20%20%7D%0A%7D&curInstr=0&mode=display&origin=opt-frontend.js&py=java25)

**Let's see if you can guess!**

What happens if you remove `abstract public` from the `makeSound()` method?

Change this:

```java
abstract public void makeSound();
```

To this:

```java
void makeSound();
```

Will your code still compile and run?

<details>
<summary>Show Answer</summary>

Yes! The code will still compile and run.

Why? Because interface methods without a body are implicitly `public` and `abstract` in Java. You do not need to write these keywords explicitly.

[▶ Visualize the Code](https://pythontutor.com/visualize.html#code=interface%20AnimalStuff%20%7B%0A%20%20%20%20void%20eat%28%29%3B%0A%7D%0A%0Aclass%20Cat%20implements%20AnimalStuff%20%7B%0A%20%20%20%20public%20void%20eat%28%29%20%7B%0A%20%20%20%20%20%20%20%20System.out.println%28%22Catfood.%22%29%3B%0A%20%20%20%20%7D%0A%7D%0A%0Apublic%20class%20MainClass%20%7B%0A%20%20%20%20public%20static%20void%20main%28String%5B%5D%20args%29%20%7B%0A%20%20%20%20%20%20%20%20AnimalStuff%20cat%20%3D%20new%20Cat%28%29%3B%0A%20%20%20%20%20%20%20%20cat.eat%28%29%3B%0A%20%20%20%20%7D%0A%7D&curInstr=0&mode=display&origin=opt-frontend.js&py=java25)

</details>


### So, why do we need interfaces?

You might be thinking: If abstract classes and interfaces can both define methods that subclasses must implement, aren't they the same?

Not exactly!

There are some important differences between them. Let's look at the comparison below.

<img width="822" height="177" alt="Abstract class and interface comparison" src="https://github.com/user-attachments/assets/b6910281-7919-4bf6-93b2-c30535e3817d" />

<details>
<summary>More Example: Payment System</summary>

Let's look at another real-world example.

Imagine an online payment system. Customers can pay using different methods, such as a credit card or PayPal.

Both payment methods should have a `pay()` method, but each one provides its own implementation.

An interface is a good fit because it defines a common contract that different classes must follow.

[▶ Visualize the Code](https://pythontutor.com/visualize.html#code=//Example%3A%20Payment%20System%0Ainterface%20Payment%20%7B%0A%20%20%20%20void%20pay%28double%20amount%29%3B%0A%7D%0A%0Aclass%20CreditCard%20implements%20Payment%20%7B%0A%20%20%20%20%40Override%0A%20%20%20%20public%20void%20pay%28double%20amount%29%20%7B%0A%20%20%20%20%20%20%20%20System.out.println%28%22Paid%20%24%22%20%2B%20amount%20%2B%20%22%20using%20Credit%20Card.%22%29%3B%0A%20%20%20%20%7D%0A%7D%0A%0Aclass%20PayPal%20implements%20Payment%20%7B%0A%20%20%20%20%40Override%0A%20%20%20%20public%20void%20pay%28double%20amount%29%20%7B%0A%20%20%20%20%20%20%20%20System.out.println%28%22Paid%20%24%22%20%2B%20amount%20%2B%20%22%20using%20PayPal.%22%29%3B%0A%20%20%20%20%7D%0A%7D%0A%0Apublic%20class%20MainClass%20%7B%0A%20%20%20%20public%20static%20void%20main%28String%5B%5D%20args%29%20%7B%0A%0A%20%20%20%20%20%20%20%20Payment%20payment1%20%3D%20new%20CreditCard%28%29%3B%0A%20%20%20%20%20%20%20%20Payment%20payment2%20%3D%20new%20PayPal%28%29%3B%0A%0A%20%20%20%20%20%20%20%20payment1.pay%28100.00%29%3B%0A%20%20%20%20%20%20%20%20payment2.pay%2850.00%29%3B%0A%20%20%20%20%7D%0A%7D&curInstr=0&mode=display&origin=opt-frontend.js&py=java25)

</details>


## Examples
### Example 1: Basic Interface

Recall the problem from Abstract Class:
[▶ Click here to see the Code](
https://pythontutor.com/visualize.html#code=abstract%20class%20Animal%20%7B%0A%20%20%20%20abstract%20public%20void%20makeSound%28%29%3B%0A%7D%0A%0Aclass%20Dog%20extends%20Animal%20%7B%0A%20%20%20%20%40Override%0A%20%20%20%20public%20void%20makeSound%28%29%20%7B%0A%20%20%20%20%20%20%20%20System.out.println%28%22Woof!%22%29%3B%0A%20%20%20%20%7D%0A%7D%0A%0Aclass%20Cat%20extends%20Animal%20%7B%0A%20%20%20%20%40Override%0A%20%20%20%20public%20void%20makeSound%28%29%20%7B%0A%20%20%20%20%20%20%20%20System.out.println%28%22Meow!%22%29%3B%0A%20%20%20%20%7D%0A%7D%0A%0Aclass%20Bird%20extends%20Animal%20%7B%0A%20%20%20%20%40Override%0A%20%20%20%20public%20void%20makeSound%28%29%20%7B%0A%20%20%20%20%20%20%20%20System.out.println%28%22Tweet!%22%29%3B%0A%20%20%20%20%7D%0A%7D%0A%0Apublic%20class%20MainClass%20%7B%0A%20%20%20%20public%20static%20void%20main%28String%5B%5D%20args%29%20%7B%0A%20%20%20%20%20%20%20%20Animal%20dog%20%3D%20new%20Dog%28%29%3B%0A%20%20%20%20%20%20%20%20Animal%20cat%20%3D%20new%20Cat%28%29%3B%0A%20%20%20%20%20%20%20%20Animal%20bird%20%3D%20new%20Bird%28%29%3B%0A%0A%20%20%20%20%20%20%20%20dog.makeSound%28%29%3B%0A%20%20%20%20%20%20%20%20cat.makeSound%28%29%3B%0A%20%20%20%20%20%20%20%20bird.makeSound%28%29%3B%0A%20%20%20%20%7D%0A%7D%0A&curInstr=0&mode=display&origin=opt-frontend.js&py=java25)


Now replace the `abstract class` with `interface`
Then change the `extends` to `implements`
Well done! You created the Interface!!

[▶ Complete Solution](https://pythontutor.com/visualize.html#code=interface%20Animal%20%7B%0A%20%20%20%20abstract%20public%20void%20makeSound%28%29%3B%0A%7D%0A%0Aclass%20Dog%20implements%20Animal%20%7B%0A%20%20%20%20%40Override%0A%20%20%20%20public%20void%20makeSound%28%29%20%7B%0A%20%20%20%20%20%20%20%20System.out.println%28%22Woof!%22%29%3B%0A%20%20%20%20%7D%0A%7D%0A%0Aclass%20Cat%20implements%20Animal%20%7B%0A%20%20%20%20%40Override%0A%20%20%20%20public%20void%20makeSound%28%29%20%7B%0A%20%20%20%20%20%20%20%20System.out.println%28%22Meow!%22%29%3B%0A%20%20%20%20%7D%0A%7D%0A%0Aclass%20Bird%20implements%20Animal%20%7B%0A%20%20%20%20%40Override%0A%20%20%20%20public%20void%20makeSound%28%29%20%7B%0A%20%20%20%20%20%20%20%20System.out.println%28%22Tweet!%22%29%3B%0A%20%20%20%20%7D%0A%7D%0A%0Apublic%20class%20MainClass%20%7B%0A%20%20%20%20public%20static%20void%20main%28String%5B%5D%20args%29%20%7B%0A%20%20%20%20%20%20%20%20Animal%20dog%20%3D%20new%20Dog%28%29%3B%0A%20%20%20%20%20%20%20%20Animal%20cat%20%3D%20new%20Cat%28%29%3B%0A%20%20%20%20%20%20%20%20Animal%20bird%20%3D%20new%20Bird%28%29%3B%0A%0A%20%20%20%20%20%20%20%20dog.makeSound%28%29%3B%0A%20%20%20%20%20%20%20%20cat.makeSound%28%29%3B%0A%20%20%20%20%20%20%20%20bird.makeSound%28%29%3B%0A%20%20%20%20%7D%0A%7D&curInstr=0&mode=display&origin=opt-frontend.js&py=java25)


**Let's see if you can guess!**
Remove the  `abstract public` from the `void makeSound();`
Is your code still running?

<details>
<summary>Show Answer</summary>
Yes. Because Interface abstract methods are implicitly `public abstract`. 
</details>


[▶ Visualize the Code](https://pythontutor.com/visualize.html#code=interface%20AnimalStuff%20%7B%0A%20%20%20%20void%20eat%28%29%3B%0A%7D%0A%0Aclass%20Cat%20implements%20AnimalStuff%20%7B%0A%20%20%20%20public%20void%20eat%28%29%20%7B%0A%20%20%20%20%20%20%20%20System.out.println%28%22Catfood.%22%29%3B%0A%20%20%20%20%7D%0A%7D%0A%0Apublic%20class%20MainClass%20%7B%0A%20%20%20%20public%20static%20void%20main%28String%5B%5D%20args%29%20%7B%0A%20%20%20%20%20%20%20%20AnimalStuff%20cat%20%3D%20new%20Cat%28%29%3B%0A%20%20%20%20%20%20%20%20cat.eat%28%29%3B%0A%20%20%20%20%7D%0A%7D&curInstr=0&mode=display&origin=opt-frontend.js&py=java25)

Why do we need an interface then? Aren't both the same?
Not exactly.

<img width="822" height="177" alt="image" src="https://github.com/user-attachments/assets/b6910281-7919-4bf6-93b2-c30535e3817d" />



<details>
<summary> Real-World Example: Payment System</summary>

[▶ Visualize the Code](
https://pythontutor.com/visualize.html#code=//Example%3A%20Payment%20System%0Ainterface%20Payment%20%7B%0A%20%20%20%20void%20pay%28double%20amount%29%3B%0A%7D%0A%0Aclass%20CreditCard%20implements%20Payment%20%7B%0A%20%20%20%20%40Override%0A%20%20%20%20public%20void%20pay%28double%20amount%29%20%7B%0A%20%20%20%20%20%20%20%20System.out.println%28%22Paid%20%24%22%20%2B%20amount%20%2B%20%22%20using%20Credit%20Card.%22%29%3B%0A%20%20%20%20%7D%0A%7D%0A%0Aclass%20PayPal%20implements%20Payment%20%7B%0A%20%20%20%20%40Override%0A%20%20%20%20public%20void%20pay%28double%20amount%29%20%7B%0A%20%20%20%20%20%20%20%20System.out.println%28%22Paid%20%24%22%20%2B%20amount%20%2B%20%22%20using%20PayPal.%22%29%3B%0A%20%20%20%20%7D%0A%7D%0A%0Apublic%20class%20MainClass%20%7B%0A%20%20%20%20public%20static%20void%20main%28String%5B%5D%20args%29%20%7B%0A%0A%20%20%20%20%20%20%20%20Payment%20payment1%20%3D%20new%20CreditCard%28%29%3B%0A%20%20%20%20%20%20%20%20Payment%20payment2%20%3D%20new%20PayPal%28%29%3B%0A%0A%20%20%20%20%20%20%20%20payment1.pay%28100.00%29%3B%0A%20%20%20%20%20%20%20%20payment2.pay%2850.00%29%3B%0A%20%20%20%20%7D%0A%7D&curInstr=0&mode=display&origin=opt-frontend.js&py=java25)

</details>


---

### Example 2: Interface with Default Method and Static Method

A `default` method has a body and provides a default implementation that implementing classes can inherit or override.
A `static` method belongs to the interface itself and is called using the interface name.


```java
interface Animal {
    // Abstract method
    void eat();

    // Default method: inherited by implementing classes unless overridden
    default void sleep() {
        System.out.println("Animal is sleeping.");
    }

    // Static method: belongs to the interface itself, called via Animal.info()
    static void info() {
        System.out.println("Animals are living organisms.");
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
        Animal.info(); // Called on the interface, not on an instance

        Dog dog = new Dog();
        dog.makeSound();
        dog.sleep();   // Inherited default method
    }
}
```

**Output:**

```text
Dog barks.
Animal is sleeping.
```

**Note:** Default and static methods are useful features of modern Java interfaces. 

--


# Understanding `final` and `static` in Java

Before learning interface constants, let's understand two important Java keywords: `final` and `static`.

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

<img width="1264" height="842" alt="image" src="https://github.com/user-attachments/assets/9ea897da-ef74-41c3-8c01-a71b5ef95c4a" />

<sub>Infographic created with assistance from OpenAI ChatGPT (2026).</sub>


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

        System.out.println("Student 1: " + s1.name);
        System.out.println("Student 2: " + s2.name);
        System.out.println("Student 3: " + s3.name);

        System.out.println("Total students created: " + Student.studentCount);
    }
}
```

**Output:**

```text
Student 1: Ali
Student 2: Sara
Student 3: John
Total students created: 3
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
- A static method cannot use `this` because `this` refers to an individual object..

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

<img width="1376" height="768" alt="image" src="https://github.com/user-attachments/assets/c53bded2-d8a9-4733-8ab8-0736a635c41f" />

<sub>Infographic created with assistance from OpenAI ChatGPT (2026).</sub>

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

### Example 3: Constant Fields

Interface variables are implicitly `public static final` (constants). (Rule 5)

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


## Quick Review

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


**5. How do interfaces support polymorphism?**

<details>
<summary>Show Answer</summary>

An interface reference can refer to objects of different classes that implement the same interface. Each class can provide its own implementation of the interface methods.

</details>

---
- [Oracle Java Tutorials – Implementing an Interface](https://docs.oracle.com/javase/tutorial/java/IandI/usinginterface.html)

