# Abstract Classes in Java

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

## 1. Introduction to Abstraction

**Real-world example: Driving a Car**

A person can drive a car using the steering wheel, brakes, and accelerator without understanding how the engine or other internal components work.

<p align="center">
  <img src="https://github.com/user-attachments/assets/5115b926-4d76-4cf0-9930-9b2f308298fc"
       width="700"
       alt="Car illustrating the concept of abstraction">
</p>

<p align="center">
  <sub>
    Image source:
    <a href="https://takeuforward.org/blogs/oops/what-is-oops">TakeUForward – What is OOPs?</a>
  </sub>
</p>

**Key Idea:** Focus on *what an object does*, rather than *how it works internally*.

Sometimes, however, a parent class represents a concept that is **too general** to create objects directly.  These classes are used only for  modelling purposes.

For example:

- An `Animal` class represents different animals, but each animal makes a different sound.
- A `Shape` class represents different shapes, but each shape calculates its area differently.

**How can we define common features while allowing each child class to provide its own implementation?**

Java provides **abstraction** to solve this problem.

**Abstraction** is an OOP principle that hides implementation details and exposes only essential functionality.

Java supports abstraction through two mechanisms:

<img width="536" height="300" alt="image" src="https://github.com/user-attachments/assets/1ab40de9-ed08-4b0b-a836-ce8d59aedeea" />


We will focus on abstract classes in this chapter and study **interfaces** in a later module (module 10).


## 2. What Is an Abstract Class?

An **abstract class** is a class declared with the `abstract` keyword. It cannot be instantiated directly, but it can be used as a parent class for other classes.

Abstract classes provide a common structure for related subclasses.

### Declaring an Abstract Class

```java
abstract class ClassName {
    // Fields: instance variables shared by subclasses
    // Constructors: called by subclasses using super()
    // Abstract methods: No body, must be implemented by child classes
    // Concrete (regular) method: Has a full body and implementation
}
```

**Example:**

[▶ Let's make the Cat class as an `abstract` class and see what happens](https://pythontutor.com/visualize.html#code=public%20class%20Cat%20%7B%0A%20%20%20%20%0A%0A%7D%0A%0A%0Apublic%20class%20MainClass%20%7B%0A%20%20%20%20public%20static%20void%20main%28String%5B%5D%20args%29%20%7B%0A%20%20%20%20%0A%20%20%20%20%20%20%20%20Cat%20myCat%20%3D%20new%20Cat%28%29%3B%0A%0A%20%20%20%20%7D%0A%7D&curInstr=0&mode=display&origin=opt-frontend.js&py=java25)

But why should I make the Cat class `abstract`?

[▶ Let's see an example that makes more sense](https://pythontutor.com/visualize.html#code=public%20abstract%20class%20Animal%20%7B%0A%20%20%20%20int%20age%3B%0A%20%20%20%20String%20name%3B%0A%7D%0A%0Apublic%20class%20Cat%20extends%20Animal%7B%20%20%20%0A%0A%7D%0A%0A%0Apublic%20class%20MainClass%20%7B%0A%20%20%20%20public%20static%20void%20main%28String%5B%5D%20args%29%20%7B%0A%20%20%20%20%0A%20%20%20%20%20%20%20%20Cat%20myCat%20%3D%20new%20Cat%28%29%3B%0A%0A%20%20%20%20%7D%0A%7D&curInstr=0&mode=display&origin=opt-frontend.js&py=java25)


```java
// Abstract class
public abstract class Animal {

}

// Concrete subclass
public class Cat extends Animal {
}

public class MainClass {
    public static void main(String[] args) {
        // Allowed: Create an object of the subclass
        Cat myCat = new Cat();
        // Not allowed: Cannot instantiate an abstract class
        // Animal myAnimal = new Animal();
    }
}
```


## 3. Abstract Methods

An **abstract method** is a method declared without a body. It defines what a subclass must do, but does not specify how to do it.

- Use the `abstract` keyword.
- Do not contain a method body.
- End with a semicolon.
- Must be implemented by concrete subclasses.

**Syntax:**

```java
public abstract void methodName();
```

**Example:**
Recall the examples from our previous chapters:

<img width="757" height="642" alt="image" src="https://github.com/user-attachments/assets/2104fc84-e300-47cf-896d-11e4e76e6007" />

Since we don't know which animal's sound to display in the parent class, we declare makeSound() as an abstract method and let each subclass provide its own implementation.

<img width="752" height="707" alt="image" src="https://github.com/user-attachments/assets/cc5c42e6-d3ac-4f5c-bd99-a5428a7db67a" />


[▶ Let's visualize the code](
https://pythontutor.com/visualize.html#code=abstract%20class%20Animal%20%7B%0A%20%20%20%20abstract%20public%20void%20makeSound%28%29%3B%0A%7D%0A%0Aclass%20Dog%20extends%20Animal%20%7B%0A%20%20%20%20%40Override%0A%20%20%20%20public%20void%20makeSound%28%29%20%7B%0A%20%20%20%20%20%20%20%20System.out.println%28%22Woof!%22%29%3B%0A%20%20%20%20%7D%0A%7D%0A%0Aclass%20Cat%20extends%20Animal%20%7B%0A%20%20%20%20%40Override%0A%20%20%20%20public%20void%20makeSound%28%29%20%7B%0A%20%20%20%20%20%20%20%20System.out.println%28%22Meow!%22%29%3B%0A%20%20%20%20%7D%0A%7D%0A%0Aclass%20Bird%20extends%20Animal%20%7B%0A%20%20%20%20%40Override%0A%20%20%20%20public%20void%20makeSound%28%29%20%7B%0A%20%20%20%20%20%20%20%20System.out.println%28%22Tweet!%22%29%3B%0A%20%20%20%20%7D%0A%7D%0A%0Apublic%20class%20MainClass%20%7B%0A%20%20%20%20public%20static%20void%20main%28String%5B%5D%20args%29%20%7B%0A%20%20%20%20%20%20%20%20Animal%20dog%20%3D%20new%20Dog%28%29%3B%0A%20%20%20%20%20%20%20%20Animal%20cat%20%3D%20new%20Cat%28%29%3B%0A%20%20%20%20%20%20%20%20Animal%20bird%20%3D%20new%20Bird%28%29%3B%0A%0A%20%20%20%20%20%20%20%20dog.makeSound%28%29%3B%0A%20%20%20%20%20%20%20%20cat.makeSound%28%29%3B%0A%20%20%20%20%20%20%20%20bird.makeSound%28%29%3B%0A%20%20%20%20%7D%0A%7D%0A&curInstr=0&mode=display&origin=opt-frontend.js&py=java25)


### Implementing Abstract Methods

A concrete subclass must provide an implementation for every inherited abstract method.

```java
// Abstract parent class
abstract class Animal {
    // Abstract method
    public abstract void makeSound();

    // Concrete method
    public void sleep() {
        System.out.println("Animal is sleeping.");
    }
}

// Cat subclass
class Cat extends Animal {
    @Override
    public void makeSound() {
        System.out.println("Cat meows.");
    }
}

// Main class
public class Main {
    public static void main(String[] args) {
        Cat myCat = new Cat();
        myCat.makeSound();
    }
}
```

**Output:**

```text
Cat meows.
```
[▶ Full Code](https://pythontutor.com/visualize.html#code=abstract%20class%20Animal%20%7B%0A%20%20%20%20public%20abstract%20void%20makeSound%28%29%3B%0A%7D%0A%0Aclass%20Dog%20extends%20Animal%20%7B%0A%20%20%20%20%40Override%0A%20%20%20%20public%20void%20makeSound%28%29%20%7B%0A%20%20%20%20%20%20%20%20System.out.println%28%22Woof!%22%29%3B%0A%20%20%20%20%7D%0A%7D%0A%0Aclass%20Cat%20extends%20Animal%20%7B%0A%20%20%20%20%40Override%0A%20%20%20%20public%20void%20makeSound%28%29%20%7B%0A%20%20%20%20%20%20%20%20System.out.println%28%22Meow!%22%29%3B%0A%20%20%20%20%7D%0A%7D%0A%0Aclass%20Bird%20extends%20Animal%20%7B%0A%20%20%20%20%40Override%0A%20%20%20%20public%20void%20makeSound%28%29%20%7B%0A%20%20%20%20%20%20%20%20System.out.println%28%22Tweet!%22%29%3B%0A%20%20%20%20%7D%0A%7D%0A%0Apublic%20class%20MainClass%20%20%7B%0A%20%20%20%20public%20static%20void%20main%28String%5B%5D%20args%29%20%7B%0A%20%20%20%20%20%20%20%20Animal%20dog%20%3D%20new%20Dog%28%29%3B%0A%20%20%20%20%20%20%20%20Animal%20cat%20%3D%20new%20Cat%28%29%3B%0A%20%20%20%20%20%20%20%20Animal%20bird%20%3D%20new%20Bird%28%29%3B%0A%0A%20%20%20%20%20%20%20%20dog.makeSound%28%29%3B%0A%20%20%20%20%20%20%20%20cat.makeSound%28%29%3B%0A%20%20%20%20%20%20%20%20bird.makeSound%28%29%3B%0A%20%20%20%20%7D%0A%7D&curInstr=0&mode=display&origin=opt-frontend.js&py=java25)


### Why Do We Need Abstract Methods?

But wait! Can't we just remove the `abstract` method from our `Animal` class and keep makeSound() inside Cat? 
Will our code still work?  

[▶ Let's  try!](https://pythontutor.com/visualize.html#code=public%20abstract%20class%20Animal%20%7B%0A%20%20%20%20int%20age%3B%0A%20%20%20%20String%20name%3B%0A%7D%0A%0Apublic%20class%20Cat%20extends%20Animal%7B%20%20%20%0A%20%20%20%20//%20Regular%20method%0A%20%20%20%20public%20void%20makeSound%28%29%20%7B%0A%20%20%20%20%20%20%20%20System.out.println%28%22Cat%20meows.%22%29%3B%0A%20%20%20%20%7D%0A%7D%0A%0A%0Apublic%20class%20MainClass%20%7B%0A%20%20%20%20public%20static%20void%20main%28String%5B%5D%20args%29%20%7B%0A%20%20%20%20%0A%20%20%20%20%20%20%20%20Cat%20myCat%20%3D%20new%20Cat%28%29%3B%0A%20%20%20%20%20%20%20%20myCat.makeSound%28%29%3B%0A%0A%20%20%20%20%7D%0A%7D&curInstr=0&mode=display&origin=opt-frontend.js&py=java25)

Yes! The code still compiles and outputs:

**Output:**

```text
Cat meows.
```

However, declaring makeSound() as abstract in Animal **enforces** that every concrete subclass provides its own implementation rather than leaving it optional.  
Just like an abstract class defines a shared structure, abstract methods enforce required behavior across subclasses.


## 4. Rules of Abstract Classes

Remember these important rules:

1. An abstract class must use the `abstract` keyword.
2. An abstract class cannot be instantiated directly.
3. An abstract class can contain constructors, fields, and regular methods.
4. An abstract method cannot have a method body.
5. If a class contains an abstract method, the class must also be declared `abstract`.
6. A subclass must implement all inherited abstract methods. Otherwise, it must also be declared `abstract`.
7. An abstract class does not have to contain **abstract methods**. It can contain only regular methods and still be declared `abstract`.
8. An abstract class can extend another class, including another abstract class.
   


## 5. Constructors in Abstract Classes

Abstract classes can have constructors, even though they cannot be instantiated directly.

A constructor in an abstract class initializes fields that are inherited by its subclasses.

**Example:**

```java
abstract class Animal {

    protected String name;

    public Animal(String name) {
        this.name = name;
    }
}

class Dog extends Animal {

    public Dog(String name) {
        super(name);
    }

    public void display() {
        System.out.println("Dog name: " + name);
    }
}

public class Main {
    public static void main(String[] args) {

        Dog dog = new Dog("Buddy");
        dog.display();
    }
}
```

**Output:**

```text
Dog name: Buddy
```

The `Dog` constructor calls `super(name)` to initialize the `name` field through the parent class constructor.


## 5. When to Use an Abstract Class?

Use an abstract class when several related classes share common fields, methods, and behavior.
For example, `Circle` and `Rectangle` can share a `Shape` parent class.

### Complete Code Example: Shape Hierarchy

Let's create an abstract `Shape` class with two subclasses: `Circle` and `Rectangle`.
Each shape has a color, but each calculates its area differently.


Save the following code in a file named `Main.java`.

```java
// Abstract Superclass
abstract class Shape {

    protected String color;

    public Shape(String color) {
        this.color = color;
    }

    // Concrete method
    public void displayColor() {
        System.out.println("Shape color: " + color);
    }

    // Abstract method
    public abstract double calculateArea();
}

// Concrete Subclass 1
class Circle extends Shape {

    private double radius;

    public Circle(String color, double radius) {
        super(color);
        this.radius = radius;
    }

    @Override
    public double calculateArea() {
        return Math.PI * radius * radius;
    }
}

// Concrete Subclass 2
class Rectangle extends Shape {

    private double width;
    private double height;

    public Rectangle(String color, double width, double height) {
        super(color);
        this.width = width;
        this.height = height;
    }

    @Override
    public double calculateArea() {
        return width * height;
    }
}

// Main Class
public class Main {

    public static void main(String[] args) {

        // Cannot instantiate an abstract class
        // Shape s = new Shape("Red");

        // Create objects of concrete subclasses
        Shape circle = new Circle("Red", 5.0);
        Shape rectangle = new Rectangle("Blue", 4.0, 6.0);

        circle.displayColor();
        System.out.println("Circle Area: " + circle.calculateArea());

        System.out.println();

        rectangle.displayColor();
        System.out.println("Rectangle Area: " + rectangle.calculateArea());
    }
}
```

### Output

```text
Shape color: Red
Circle Area: 78.53981633974483

Shape color: Blue
Rectangle Area: 24.0
```

### Understanding the Example

| Component | Purpose |
|---|---|
| `Shape` | Abstract parent class. |
| `color` | Common field inherited by subclasses. |
| `Shape()` | Constructor that initializes the color. |
| `displayColor()` | Concrete method shared by all shapes. |
| `calculateArea()` | Abstract method that subclasses must implement. |
| `Circle` | Calculates area using π × radius². |
| `Rectangle` | Calculates area using width × height. |
| `@Override` | Indicates that a subclass is implementing an inherited abstract method. |
| `super(color)` | Calls the parent class constructor. |

**Key Idea:** The abstract `Shape` class defines what all shapes have in common, while each subclass provides its own implementation of `calculateArea()`.

## More Example

This example combines **abstract classes, inheritance, method overriding, and runtime polymorphism**.

### Notification System:

Save the following code in a file named `Main.java`.

```java
// Abstract Superclass
abstract class Notification {

    protected String recipient;

    public Notification(String recipient) {
        this.recipient = recipient;
    }

    public abstract void send();
}

// Subclass 1: Email
class EmailNotification extends Notification {

    public EmailNotification(String recipient) {
        super(recipient);
    }

    @Override
    public void send() {
        System.out.println("Sending EMAIL to " + recipient);
    }
}

// Subclass 2: SMS
class SMSNotification extends Notification {

    public SMSNotification(String recipient) {
        super(recipient);
    }

    @Override
    public void send() {
        System.out.println("Sending SMS text message to " + recipient);
    }
}

// Subclass 3: Push Notification
class PushNotification extends Notification {

    public PushNotification(String recipient) {
        super(recipient);
    }

    @Override
    public void send() {
        System.out.println("Sending Push Notification to device: " + recipient);
    }
}

public class Main {

    public static void main(String[] args) {

        // Array of parent-class references
        Notification[] notifications = new Notification[3];

        notifications[0] = new EmailNotification("student@angelo.edu");
        notifications[1] = new SMSNotification("555-0199");
        notifications[2] = new PushNotification("UserDevice_X99");

        // Runtime polymorphism
        // it's a for-each" loop in Java
        for (Notification n : notifications) {
            n.send();
            System.out.println("-----------------------------------");
        }
        // Instead of using for-each" loop we can also write Standard for Loop
        /*
        for (int i = 0; i < notifications.length; i++) {
            notifications[i].send();
            System.out.println("-----------------------------------");
        }
        */
    }
}
```

### Output

```text
Sending EMAIL to student@angelo.edu
-----------------------------------
Sending SMS text message to 555-0199
-----------------------------------
Sending Push Notification to device: UserDevice_X99
-----------------------------------
```

### How the code Works

1. The `Notification` class defines the common `send()` method.
2. Each subclass provides its own implementation.
3. The array stores different notification objects using the same parent reference type.
4. The `for` loop calls `send()` on each object.
5. Java executes the correct subclass implementation at runtime.


---


## 6. Benefits of Abstract Classes

| Benefit | Explanation |
|---|---|
| Code Reusability | Common fields and methods can be shared among subclasses. |
| Enforced Design | Requires concrete subclasses to implement specified abstract methods. |
| Organization | Provides a common structure for related classes. |
| Partial Abstraction | Combines abstract methods with fully implemented methods. |

--


## 10. Quick Review

**1. What are the four fundamental principles of OOP?**

<details>
<summary>Show Answer</summary>

Encapsulation, Abstraction, Inheritance, and Polymorphism.

</details>

**2. What is abstraction in Java?**

<details>
<summary>Show Answer</summary>

Abstraction hides implementation details and exposes only essential functionality.

</details>

**3. What is an abstract class?**

<details>
<summary>Show Answer</summary>

An abstract class is a class declared using the `abstract` keyword. It cannot be instantiated directly and is designed to serve as a parent class for other classes.

</details>

**4. Can you create an object of an abstract class using `new`?**

<details>
<summary>Show Answer</summary>

No. Abstract classes cannot be instantiated directly. You must create objects of concrete subclasses.

</details>

**5. What is an abstract method?**

<details>
<summary>Show Answer</summary>

An abstract method is a method declared without a body. It must be implemented by a concrete subclass.

</details>

**6. Can an abstract class contain regular methods?**

<details>
<summary>Show Answer</summary>

Yes. An abstract class can contain both abstract methods and fully implemented methods.

</details>

**7. Can an abstract class have a constructor?**

<details>
<summary>Show Answer</summary>

Yes. Its constructor initializes fields when a subclass object is created.

</details>

**8. What happens if a subclass does not implement all inherited abstract methods?**

<details>
<summary>Show Answer</summary>

The subclass must also be declared `abstract`. Otherwise, the compiler reports an error.

</details>

**9. Does an abstract class always need at least one abstract method?**

<details>
<summary>Show Answer</summary>

No. An abstract class can have no abstract methods and still cannot be instantiated directly.

</details>

**10. What is the purpose of the `@Override` annotation?**

<details>
<summary>Show Answer</summary>

It tells Java that a method is intended to override or implement an inherited method. The compiler checks that the method correctly overrides the parent method.

</details>

### Review Questions

**1. How is abstraction achieved in Java?**

<details>
<summary>Show Answer</summary>

Using **abstract classes** and **interfaces**.

</details>

**2. Can we create an object of an abstract class?**

<details>
<summary>Show Answer</summary>

No. Abstract classes cannot be instantiated directly.

</details>

**3. Can abstract classes have concrete methods?**

<details>
<summary>Show Answer</summary>

---

## References

- [Oracle Java Tutorials – Abstract Methods and Classes](https://docs.oracle.com/javase/tutorial/java/IandI/abstract.html)
- [Abstraction and Abstract Classes – Medium](https://medium.com/@marvelahrun/abstraction-and-abstract-classes-a7cba4022c9f)

Yes. Abstract classes can contain both abstract methods (without a body) and concrete methods (with a body).

</details>

---
