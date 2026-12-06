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


## 1. Interfaces Cntd.

Let's recall the syntax of an interface

### Syntax

```java
interface InterfaceName {
    // constant fields: Fields declared in an interface are implicitly public, static, and final.
    // abstract methods: Methods without a body that must be implemented by the classes that implement the interface.
    // default methods: Methods with a body that provide a default implementation.
    // static methods: Methods with a body that belong to the interface class itself
}
```

## Earlier Topics (Covered Previously)

###  Basic Interface (Covered in last module)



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


### Example 2: Constant Fields (Covered in last module)

### Example 3: Interface with Default Method and Static Method (Covered in last module)

### Example 4: Implementing Multiple Interfaces

Before continuing, let's look at some limitations of inheritance and how Java interfaces help address them.

<p align="center">
  <img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/4b315d9c-c913-4441-ae30-c8253a6316c3" />
</p>


One important advantage of interfaces is that a Java class can implement **multiple interfaces**.
Java doesn't let a class extend multiple classes, but it allows a class to implement multiple interfaces.

### Example: Smartphone

### Example 4: Implementing Multiple Interfaces

A smartphone can perform different functions, such as taking pictures and making phone calls. We can represent these behaviors using separate interfaces.

```java
interface Camera {
    void takePicture();
}

interface Phone {
    void makeCall();
}

class Smartphone implements Camera, Phone {

    @Override
    public void takePicture() {
        System.out.println("Taking a picture.");
    }

    @Override
    public void makeCall() {
        System.out.println("Making a phone call.");
    }
}

public class Main {
    public static void main(String[] args) {
        Smartphone phone = new Smartphone();

        phone.takePicture();
        phone.makeCall();
    }
}
```

**Output:**

```text
Taking a picture.
Making a phone call.
```

**Key Point:** A class can implement multiple interfaces, allowing it to support different behaviors.

---

### Example 5: Interface Inheritance

An interface can inherit from another interface using the `extends` keyword.

Unlike classes, an interface can extend **multiple interfaces**.

### Example: Smart Device

We already created the `Camera` and `Phone` interfaces. Now, let's create a new interface called `SmartDevice` that extends both.

```java
interface Camera {
    void takePicture();
}

interface Phone {
    void makeCall();
}

// SmartDevice extends BOTH interfaces
interface SmartDevice extends Camera, Phone {
    void connectToInternet();
}

class Smartphone implements SmartDevice {

    @Override
    public void takePicture() {
        System.out.println("Taking a picture.");
    }

    @Override
    public void makeCall() {
        System.out.println("Making a phone call.");
    }

    @Override
    public void connectToInternet() {
        System.out.println("Connecting to the internet.");
    }
}

public class Main {
    public static void main(String[] args) {
        Smartphone phone = new Smartphone();

        phone.takePicture();
        phone.makeCall();
        phone.connectToInternet();
    }
}
```

**Output:**

```text
Taking a picture.
Making a phone call.
Connecting to the internet.
```

**How does it work?**

- `SmartDevice extends Camera, Phone` → Inherits methods from both interfaces.
- `Smartphone implements SmartDevice` → Must implement all three abstract methods, including the inherited methods.

**Important:** A class that implements a child interface must implement all inherited abstract methods unless it is declared `abstract`.

---


