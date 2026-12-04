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

### Example 1: Basic Interface (Covered in last module)

### Example 2: Constant Fields (Covered in last module)

### Example 3: Interface with Default Method and Static Method (Covered in last module)

### Example 4: Implementing Multiple Interfaces

Before continuing, let's look at some limitations of inheritance and how Java interfaces help address them.

<p align="center">
  <img width="1536" height="1024" alt="Limitations of inheritance and how interfaces enable multiple inheritance in Java" src="https://github.com/user-attachments/assets/7e7897dd-1ff9-46e4-b6f6-c38b1365f994" />
</p>



One important advantage of interfaces is that a Java class can implement **multiple interfaces**.
Java doesn't let a class extend multiple classes, but it allows a class to implement multiple interfaces.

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
**Key Point:** A class can implement as many interfaces as needed, allowing it to support different behaviors.

---
### Example 5: Interface Inheritance

An interface can inherit from another interface using the `extends` keyword.

Unlike classes, an interface can extend **multiple interfaces**.

### Example: Smart Device

We already created `Camera` and `Phone` interfaces. Now, let's create a new interface called `SmartDevice` that extends both.

```java
interface Camera {
    void takePicture();
}

interface Phone {
    void makeCall();
}

// SmartDevice inherits methods from BOTH interfaces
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


## 8. Abstract Classes vs. Interfaces

Both abstract classes and interfaces support abstraction, but they serve different purposes.

<img width="1200" height="896" alt="image" src="https://github.com/user-attachments/assets/ff450191-fa2e-48f0-8a1b-fbd4a8c90cb1" />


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

## Quick Review


**1. Can a class implement multiple interfaces?**

<details>
<summary>Show Answer</summary>

Yes. A Java class can implement multiple interfaces.

Example:

```java
class Smartphone implements Camera, MusicPlayer {
}
```

</details>

**2. Can an interface extend another interface?**

<details>
<summary>Show Answer</summary>

Yes. An interface can extend one or multiple interfaces using the `extends` keyword.

</details>


**3. What is the difference between an abstract class and an interface?**

<details>
<summary>Show Answer</summary>

An abstract class can contain instance variables, constructors, and implemented methods. An interface defines a contract and supports multiple interface implementation by a class.

</details>


---
- [Oracle Java Tutorials – Implementing an Interface](https://docs.oracle.com/javase/tutorial/java/IandI/usinginterface.html)


