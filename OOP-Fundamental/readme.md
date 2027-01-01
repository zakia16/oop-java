# Module 4: Object-Oriented Programming (OOP) Fundamentals

This chapter introduces classes, objects, fields, constructors, and object references. Examples compare Java with Python to help you understand the differences.


### Challenges as Programs Grow

Two common challenges can arise as programs become larger:

**1. Managing Shared Data**

When multiple functions need access to the same information, we can pass that information as parameters or use shared variables.

Although both approaches work, managing data across many functions can become complicated. It may become difficult to track which functions access or modify the same information.

<img width="482" height="407" alt="image" src="https://github.com/user-attachments/assets/18c3a3be-ba75-471e-a92b-8bda62b3f017" />


**2. Keeping Data and Functions Organized**

When data and the functions that operate on it are organized separately, it can become harder to represent real-world entities naturally.

<img width="577" height="388" alt="image" src="https://github.com/user-attachments/assets/70414bbf-775f-4e1a-867c-e250f903aa47" />


### Modeling the Real World

Think about real-world objects, such as people and cars. Every object has:

- **Attributes (Data):** Characteristics, such as a person's eye color or a car's horsepower.
- **Behaviors (Methods):** Actions, such as a person walking or a car accelerating.

It makes sense to organize related data and behaviors together.  


### 1. The Object-Oriented Approach

**Object-Oriented Programming (OOP)** combines data and the methods that operate on that data into a single unit called an **object**.

Instead of organizing a program primarily around functions, OOP organizes it around objects that represent real-world or conceptual entities.

OOP introduces four fundamental features that help organize and manage complex programs:

1. **Encapsulation**
2. **Inheritance**
3. **Polymorphism**
4. **Abstraction**


**OOP is your first step toward designing and building real-world software systems.** It helps you organize code, model real-world entities, and build applications that are easier to maintain, reuse, and expand.
To explore how OOP concepts are applied to larger software systems, see [Grokking the Object-Oriented Design Interview](https://github.com/tssovi/grokking-the-object-oriented-design-interview/tree/master).



## 1.1 Classes and Objects

A **class** is a blueprint that defines the data and behavior its objects can have.

An **object** is an instance of a class, typically created using the `new` keyword.

```text
Class (Blueprint)                 Object (Instance)
┌──────────────────────┐         ┌──────────────────────┐
│ Student              │         │ student1             │
├──────────────────────┤         ├──────────────────────┤
│ name: String         │ ------> │ name = "Alex"        │
│ studentId: int       │         │ studentId = 1001     │
│ gpa: double          │         │ gpa = 3.85           │
└──────────────────────┘         └──────────────────────┘
```

Think of a class as a blueprint for a house. The blueprint describes the structure, while each house built from it is an individual object.

## 1.2 Declaring Classes

A **class declaration** defines a class and specifies its structure. In Java, a class is declared using the `class` keyword, followed by the class name and a pair of curly braces.

```java
public class MyClass {
    // Fields (instance variables) - store object data
    // Constructors  - initialize objects
    // Methods  - define object behavior
}
```
- public is an access modifier that defines the visibility of a class.
- public means other classes in the Java project can access and use the class (for example, create objects or call its methods).
We will discuss other access modifiers later in the course.
  
<img width="1202" height="782" alt="image" src="https://github.com/user-attachments/assets/954032b6-9580-40c1-b2ad-aeac4b0877e1" />

The **class body** (the code between the curly braces `{ }`) contains the members that define the class:


## Fields

 Fields store the data each object holds.

```java
public class Student {
    // Instance fields (attributes)
    String name;         // `name` stores the student's name.
    int studentId;      // `studentId` stores the student's ID.
    double gpa;        // `gpa` stores the student's GPA.
}
```


## Methods

**Instance methods** define what an object can do. Instance methods operate on a specific object and can directly use its fields.

Add these methods to the `Student` class:

```java
public class Student {
    String name;
    int studentId;
    double gpa;

    // Instance methods (behavior)
    public boolean isHonorRoll() {
        return gpa >= 3.5;
    }

    public void displayProfile() {
        System.out.println("Name: " + name);
        System.out.println("Student ID: " + studentId);
        System.out.println("GPA: " + gpa);
        System.out.println("Honor Roll: " + isHonorRoll());
    }
}
```

* `isHonorRoll()` returns `true` if the GPA is at least 3.5; otherwise, it returns `false`.
* `displayProfile()` prints the student's information and returns no value (`void`).

### Method Anatomy

<img width="600" height="400" alt="image" src="https://github.com/user-attachments/assets/37894cdc-5e68-4128-bf70-f46a6c7cd2ef" />



## 1.3 Creating Objects & Calling Methods

Now that the Student blueprint has both fields and methods, use the **new** keyword to create objects and the **dot operator (.)** to access their data and methods.

```java
public class Main {
    public static void main(String[] args) {
        // Create two separate Student objects
        Student student1 = new Student();
        Student student2 = new Student();

        // Assign data to student1's fields
        student1.name = "Alex";
        student1.studentId = 1001;
        student1.gpa = 3.85;

        // Assign data to student2's fields independently
        student2.name = "Sam";
        student2.studentId = 1002;
        student2.gpa = 3.20;

        // Print out names to show they maintain independent values
        System.out.println(student1.name); // Prints Alex
        System.out.println(student2.name); // Prints Sam
    }
}
```

**Output:**

```text
Alex
Sam
```
**Note:**
Each object has its own fields. Changing `student1.name` does not change `student2.name`.  
**Assigning fields one by one works, but it is repetitive and easy to forget a field. Constructors solve this problem.**

[▶ Visualize this Java code step-by-step in Python Tutor](https://pythontutor.com/visualize.html#code=class%20Student%20%7B%0A%20%20%20%20String%20name%3B%0A%20%20%20%20int%20studentId%3B%0A%20%20%20%20double%20gpa%3B%0A%20%20%20%20%0A%20%20%20%20public%20boolean%20isHonorRoll%28%29%20%7B%0A%20%20%20%20%20%20%20%20return%20gpa%20%3E%3D%203.5%3B%0A%20%20%20%20%7D%0A%20%20%20%20%0A%20%20%20%20public%20void%20displayProfile%28%29%20%7B%0A%20%20%20%20%20%20%20%20System.out.println%28%22Name%3A%20%22%20%2B%20name%29%3B%0A%20%20%20%20%20%20%20%20System.out.println%28%22Student%20ID%3A%20%22%20%2B%20studentId%29%3B%0A%20%20%20%20%20%20%20%20System.out.println%28%22GPA%3A%20%22%20%2B%20gpa%29%3B%0A%20%20%20%20%20%20%20%20System.out.println%28%22Honor%20Roll%3A%20%22%20%2B%20isHonorRoll%28%29%29%3B%0A%20%20%20%20%7D%0A%7D%0A%0Apublic%20class%20MainClass%20%7B%0A%20%20%20%20public%20static%20void%20main%28String%5B%5D%20args%29%20%7B%0A%20%20%20%20%20%20%20%20//%20Create%20two%20separate%20Student%20objects%0A%20%20%20%20%20%20%20%20Student%20student1%20%3D%20new%20Student%28%29%3B%0A%20%20%20%20%20%20%20%20Student%20student2%20%3D%20new%20Student%28%29%3B%0A%20%20%20%20%20%20%20%20%0A%20%20%20%20%20%20%20%20//%20Assign%20data%20to%20student1's%20fields%0A%20%20%20%20%20%20%20%20student1.name%20%3D%20%22Alex%22%3B%0A%20%20%20%20%20%20%20%20student1.studentId%20%3D%201001%3B%0A%20%20%20%20%20%20%20%20student1.gpa%20%3D%203.85%3B%0A%20%20%20%20%20%20%20%20%0A%20%20%20%20%20%20%20%20//%20Assign%20data%20to%20student2's%20fields%20independently%0A%20%20%20%20%20%20%20%20student2.name%20%3D%20%22Sam%22%3B%0A%20%20%20%20%20%20%20%20student2.studentId%20%3D%201002%3B%0A%20%20%20%20%20%20%20%20student2.gpa%20%3D%203.20%3B%0A%20%20%20%20%20%20%20%20%0A%20%20%20%20%20%20%20%20//%20Print%20out%20names%20to%20show%20they%20maintain%20independent%20values%0A%20%20%20%20%20%20%20%20System.out.println%28student1.name%29%3B%20//%20Prints%20Alex%0A%20%20%20%20%20%20%20%20System.out.println%28student2.name%29%3B%20//%20Prints%20Sam%0A%20%20%20%20%7D%0A%7D%0A%0A&curInstr=0&mode=display&origin=opt-frontend.js&py=java25)

---

## 2.1 Constructors

Imagine you are building a student management system. Every time a new student joins the university, you need to create a `Student` object and assign values to its fields.

For example:

```java
Student student1 = new Student();

student1.name = "Alex";
student1.studentId = 1001;
student1.gpa = 3.85;
```

Imagine doing this for 100 students! That's a lot of extra code: 100 * 3 = 300 lines.

Wouldn't it be easier if we could create an object and initialize all its fields in one step?

That's exactly what **constructors** are for!

A **constructor** is a special member of a class that runs automatically when an object is created using the `new` keyword. It initializes the object's fields.

### Constructor Rules

- The constructor name must match the class name.
- A constructor does not have a return type, not even `void`.
- Java provides a default no-argument constructor only if no constructor is declared in the class.
- A class can have multiple constructors with different parameter lists.

### 2.1.1 Default (No-Argument) Constructor

A **no-argument constructor** is a constructor that does not take any parameters.

If you do not write any constructor yourself, Java automatically provides a default no-argument constructor.

Consider the following class:

```java
public class Student {
    String name;
    int studentId;
    double gpa;
    boolean enrolled;
}
```

We can create an object without explicitly writing a constructor:

```java
Student student1 = new Student();
```

Java automatically initializes instance fields to their default values.

| Data Type | Default Value |
|---|---|
| `int` | `0` |
| `double` | `0.0` |
| `boolean` | `false` |
| `String` | `null` |
| Other object references | `null` |

**Example:**

```java
public class Student {
    String name;
    int studentId;
    double gpa;
    boolean enrolled;

    public static void main(String[] args) {
        Student student1 = new Student();

        System.out.println(student1.name);
        System.out.println(student1.studentId);
        System.out.println(student1.gpa);
        System.out.println(student1.enrolled);
    }
}
```

**Output:**

```text
null
0
0.0
false
```

Notice that Java assigns default values to the instance fields even though we did not initialize them ourselves.

**Important:** Local variables inside methods do not automatically receive default values. They must be initialized before they are used.

#### Writing Your Own No-Argument Constructor

We can also write our own no-argument constructor to assign custom initial values.

```java
public class Student {
    String name;
    int studentId;
    double gpa;

    // Explicit no-argument constructor
    public Student() {
        name = "Unknown";
        studentId = 0;
        gpa = 0.0;
    }
}
```

Now, when we create an object:

```java
Student student1 = new Student();
```

The constructor automatically assigns the values `"Unknown"`, `0`, and `0.0` to the object's fields.

**Note:** If you declare any constructor yourself, Java will no longer automatically provide a default no-argument constructor.

### 2.1.2 Parameterized Constructor

A **parameterized constructor** takes one or more parameters, allowing us to pass initial values when creating an object.

Instead of creating an empty object and assigning values afterward, we can initialize the object in one step.

**Example:**

```java
public class Student {
    String name;
    int studentId;
    double gpa;

    // Parameterized constructor
    public Student(String n, int Id, double g) {
        name = n;
        studentId = Id;
        gpa = g;
    }
}
```

Now we can create objects and initialize their fields directly:

```java
Student student1 = new Student("Alex", 1001, 3.85);
Student student2 = new Student("Sam", 1002, 3.20);
```

Each object receives its own initial values.

**Output Example:**

```java
System.out.println(student1.name);
System.out.println(student1.studentId);
System.out.println(student1.gpa);

System.out.println(student2.name);
System.out.println(student2.studentId);
System.out.println(student2.gpa);
```

```text
Alex
1001
3.85
Sam
1002
3.2
```

----


## 2.1.3 Complete Example: Student Class

The following program combines fields, constructors, instance methods, and object creation.

Save the code in a file named `Main.java`.

```java
class Student {
    String name;
    int studentId;
    double gpa;

    public Student(String n, int Id, double g) {
        name = n;
        studentId = Id;
        gpa = g;
    }

    public boolean isHonorRoll() {
        return gpa >= 3.5;
    }

    public void displayProfile() {
        System.out.println("Name: " + name);
        System.out.println("Student ID: " + studentId);
        System.out.println("GPA: " + gpa);
        System.out.println("Honor Roll: " + isHonorRoll());
    }
}

public class Main {
    public static void main(String[] args) {
        Student student1 = new Student("Alex", 1001, 3.85);
        Student student2 = new Student("Sam", 1002, 3.20);

        student1.displayProfile();
        System.out.println();

        student2.displayProfile();
    }
}
```

### Output

```text
Name: Alex
Student ID: 1001
GPA: 3.85
Honor Roll: true

Name: Sam
Student ID: 1002
GPA: 3.2
Honor Roll: false
```

**Notice**

1. `Student` defines the fields and methods its objects have.
2. Each constructor call initializes a different object.
3. `displayProfile()` displays information for the object on which it is called.
4. Both students use the same class but store different data.


**Important: Why is `public` not used before the `Student` class?**

A Java file can contain multiple classes, but only one top-level class can be `public`. The filename must match the public class name.

- `Main` is `public` because the file is named `Main.java`.
- `Student` does not need to be `public` because both classes are in the same package. We will learn about package in next chapter.


## Misc. : Java Naming Conventions

Java follows standard naming conventions to make code readable, consistent, and easier to maintain.

| **Name** | **Convention** | **Examples** |
|---|---|---|
| **Class name** | Start with an uppercase letter. Use a noun. | `String`, `Color`, `Button`, `System` |
| **Interface name** | Start with an uppercase letter. Often use an adjective. | `Runnable`, `Remote`, `ActionListener` |
| **Method name** | Start with a lowercase letter. Use a verb. | `actionPerformed()`, `main()`, `print()`, `println()` |
| **Variable name** | Start with a lowercase letter. Use descriptive names. | `firstName`, `orderNumber` |
| **Package name** | Use lowercase letters. | `java.lang`, `java.util`, `java.sql` |
| **Constant name** | Use uppercase letters. Separate words with underscores (`_`). | `RED`, `YELLOW`, `MAX_PRIORITY` |

---


### Review Questions

**1. How is OOP different from procedural programming?**

<details>
<summary>Show Answer</summary>

OOP focuses on objects that bundle data and behavior together, whereas procedural programming focuses on step-by-step instructions and functions.

</details>

**2. What are the main benefits of OOP?**

<details>
<summary>Show Answer</summary>

Code reusability, modularity, scalability, maintainability, and better organization.

</details>

**3. How does OOP support scalability?**

<details>
<summary>Show Answer</summary>

OOP allows developers to add new classes and extend existing functionality while minimizing changes to other parts of the program.

</details>

**4. Can one class have multiple objects?**

<details>
<summary>Show Answer</summary>

Yes. A class can be used to create multiple objects, each with its own instance data.

</details>

**5. Can an object exist without a class in Java?**

<details>
<summary>Show Answer</summary>

No, an object cannot exist without a class in Java. Every Java object is an instance of a class. Objects are typically created using the `new` keyword.

</details>

