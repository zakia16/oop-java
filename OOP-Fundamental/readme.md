# Week 3: Object-Oriented Programming (OOP) Fundamentals

This chapter introduces Java methods, classes, objects, fields, constructors, and object references. Examples compare Java with Python to help you understand the differences.

## 3.1 Java Methods: The Building Blocks

A **method** is a named block of code that performs a task. Methods help organize programs, reduce repeated code, and break complex problems into smaller steps.

In Python, functions are defined using `def` and can exist **outside a class**. In Java, methods must be declared **inside a class**.

### Methods That Return Values

A method can calculate a result and return it using `return`. Its return type specifies the type of value returned.

```java
public static int add(int a, int b) {
    return a + b;
}
```

Here, `int` is the return type, `add` is the method name, and `a` and `b` are parameters.

### `void` Methods

A `void` method performs an action without returning a value.

```java
public static void displayMessage() {
    System.out.println("Hello, Java!");
}
```

### Complete Example

```java
public class Calculator {
    public static int add(int a, int b) {
        return a + b;
    }

    public static void displayMessage() {
        System.out.println("Hello, Java!");
    }

    public static void main(String[] args) {
        System.out.println(add(3, 4));
        displayMessage();
    }
}
```

**Output:**

```text
7
Hello, Java!
```

The program begins executing in `main()`. The `add()` method returns `7`, while `displayMessage()` prints a message.

### Python vs. Java

| Python                                   | Java                                  |
| ---------------------------------------- | ------------------------------------- |
| `def add(a, b):`                         | `public static int add(int a, int b)` |
| No explicit return type required         | Return type must be declared          |
| Parameters do not require declared types | Parameter types must be declared      |
| Functions can exist outside classes      | Methods belong to classes             |

### Parameters and Arguments

**Parameters** are variables listed in a method definition. **Arguments** are the actual values supplied when calling the method.

```java
public static void printTwice(String message) {
    System.out.println(message); // Print the message the first time
    System.out.println(message); // Print the message the second time
}

public static void main(String[] args) {
    // Call the method, passing "Hello, Java!" as the argument
    printTwice("Hello, Java!");
}
```

**Output:**

```text
Hello, Java!
Hello, Java!
```

Here, `message` is the parameter, and `"Hello, Java!"` is the argument.

A method can accept multiple parameters:

```java
public static void printTwice(String message, String extraText) {
    System.out.println(message + extraText); // Print the combined message the first time
    System.out.println(message + extraText); // Print the combined message the second time
}

public static void main(String[] args) {
    // Call the method, passing two string arguments
    printTwice("Hello Java", "!");
}
```

**Output:**

```text
Hello, Java!
Hello, Java!
```

Do not declare types when passing arguments. Use `printTime(11, 59)`, not `printTime(int 11, int 59)`.

### Advantages of Functions

Functions make programs easier to read, reuse, test, and maintain, as we learned in CS I when studying Python.

<img width="815" height="500" alt="image" src="https://github.com/user-attachments/assets/c3530a5c-c622-4085-bf70-fe1e7e2ed021" />

This works well for small programs, but as programs grow, managing data and functions becomes more difficult.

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
For example: Designing Amazon - Online Shopping System
<img width="1024" height="1164" alt="image" src="https://github.com/user-attachments/assets/2c9098b4-b3e9-4ce5-81f5-c4e5975c5ad0" />


### 3.2 The Object-Oriented Approach

**Object-Oriented Programming (OOP)** combines data and the methods that operate on that data into a single unit called an **object**.

Instead of organizing a program primarily around functions, OOP organizes it around objects that represent real-world or conceptual entities.

OOP introduces four fundamental features that help organize and manage complex programs:

1. **Encapsulation**
2. **Inheritance**
3. **Polymorphism**
4. **Abstraction**

## 3.3 Classes and Objects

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

## 3.4 Declaring Classes

A **class declaration** defines a class and specifies its structure. In Java, a class is declared using the `class` keyword, followed by the class name and a pair of curly braces.

```java
public class MyClass {
    // Fields
    // Constructors
    // Methods
}
```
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



## 3.5 Creating Objects & Calling Methods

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


## 3.6 Constructors

Imagine you are building a student management system. Every time a new student joins the university, you need to create a `Student` object and assign values to its fields.

```java
// for one student 3 lines of code 
student.name = "Alex";
student.studentId = 1001;
student.gpa = 3.85;
```

Imagine doing this for 100 students! That's a lot of extra code: 100 * 3 = 300 lines.

Wouldn't it be easier if we could create the object and initialize all its fields in one step?

**That's exactly what constructors are for!**

A **constructor** is a special block of code that runs automatically when `new` is called. It lets you initialize an object's fields in a single line.

### Constructor Rules
* Its name must match the class name.
* It has no return type, not even `void`.
* Java provides a default no-argument constructor only if no constructor is declared.


### 3.6.1. Default (No-Argument) Constructor
A no-argument constructor does not take any parameters. If you do not write any constructor yourself, Java invisibly provides one that sets fields to default values. 
For example:

```java
public class Student {
    String name;
    int studentId;
    double gpa;
    boolean enrolled;
}
```

You can create an object without writing a constructor:

```java
Student student1 = new Student();
```

Java initializes instance fields to their default values:

| Data Type | Default Value |
|---|---|
| `int` | `0` |
| `double` | `0.0` |
| `boolean` | `false` |
| `String` | `null` |
| Other object references | `null` |

**Note:** You can also write your own no-argument constructor to assign custom initial values. Let's see the next example:

```java
public class Student {
    String name;
    int studentId;
    double gpa;

    // Explicit no-argument constructor for default values
    public Student() {
        name = "Unknown";
        studentId = 0;
        gpa = 0.0;
    }
}

// Creating an object using the no-argument constructor:
Student student1 = new Student();
```

### 3.6.2. Parameterized Constructor
A parameterized constructor takes one or more parameters, allowing you to pass initial values during object creation.

```java
public class Student {
    String name;
    int studentId;
    double gpa;

    // Parameterized constructor used to initialize fields during object creation
    public Student(String name, int studentId, double gpa) {
        this.name = name;
        this.studentId = studentId;
        this.gpa = gpa;
    }
}

// Creating objects using the parameterized constructor:
Student student1 = new Student("Alex", 1001, 3.85);
Student student2 = new Student("Sam", 1002, 3.20);
```


### 3.6.3. Constructor Overloading

Imagine you are building a student registration system. Not every student has the same information available when they are registered.

- Sometimes, we don't know anything about the student yet.
- Sometimes, we know the student's name and ID, but their GPA is not available.
- Sometimes, we have all the information, including the GPA.

Do we need to create a different class for each situation? 
No!
Java allows a class to have **multiple constructors with different parameter lists**. This is called **constructor overloading**.

Let's update our `Student` class:


```java
public class Student {
    String name;
    int studentId;
    double gpa;

    // Constructor 1: No-argument constructor
    public Student() {
        this.name = "Unknown";
        this.studentId = 0;
        this.gpa = 0.0;
    }

    // Constructor 2: Two parameters (for new students without a GPA yet)
    public Student(String name, int studentId) {
        this.name = name;
        this.studentId = studentId;
        this.gpa = 0.0;
    }

    // Constructor 3: All three parameters
    public Student(String name, int studentId, double gpa) {
        this.name = name;
        this.studentId = studentId;
        this.gpa = gpa;
    }
}

// Java picks the matching constructor based on the arguments passed:
Student student1 = new Student();                   // Calls Constructor 1
Student student2 = new Student("Jordan", 1003);     // Calls Constructor 2
Student student3 = new Student("Alex", 1001, 3.85); // Calls Constructor 3
```

**How does Java know which constructor to call?**   
Java automatically selects the matching constructor based on the number and types of arguments passed.


## 3.7 The `this` Keyword

The `this` keyword refers to the current object. It is commonly used when constructor parameters have the same names as instance fields.

```java
public class Student {
    String name;
    int studentId;
    double gpa;

    // Using 'this' to distinguish fields from parameters
    public Student(String name, int studentId, double gpa) {
        this.name = name;
        this.studentId = studentId;
        this.gpa = gpa;
    }
}
```
The most common use of the this keyword is to eliminate the confusion between class attributes and parameters with the same name (because a class attribute is shadowed by a method or constructor parameter).  

**What would happen if you omit the `this` keyword in the example below ???** 

[▶ Visualize this Java code step-by-step in Python Tutor, remove the this keyword and see what happens](https://pythontutor.com/visualize.html#code=class%20Student%20%7B%0A%20%20%20%20String%20name%3B%0A%20%20%20%20int%20studentId%3B%0A%20%20%20%20double%20gpa%3B%0A%20%20%20%20%0A%0A%20%20%20%20public%20Student%28String%20name,%20int%20studentId,%20double%20gpa%29%20%7B%0A%20%20%20%20%20%20%20%20this.name%20%3D%20name%3B%0A%20%20%20%20%20%20%20%20studentId%20%3D%20studentId%3B%20%20//%20after%20removing%20this%0A%20%20%20%20%20%20%20%20this.gpa%20%3D%20gpa%3B%0A%20%20%20%20%7D%0A%7D%0A%0Apublic%20class%20MainClass%20%7B%0A%20%20%20%20public%20static%20void%20main%28String%5B%5D%20args%29%20%7B%0A%20%20%20%20%20%20%20%20//%20Create%20Student%20objects%0A%20%20%20%20%20%20%20%20Student%20student%20%3D%20new%20Student%28%22Alex%22,%201001,%203.85%29%3B%20%0A%20%20%20%20%20%20%20%20%0A%20%20%20%20%20%20%20%20System.out.println%28student.studentId%29%3B%20//%20Prints%200%0A%0A%20%20%20%20%7D%0A%7D&curInstr=0&mode=display&origin=opt-frontend.js&py=java25)

Answer: The output would be "0" instead of "1001".

`this` can also be used to:
* Invoke current class constructor
* Invoke current class method
* Return the current class object
* Pass an argument in the method call
* Pass an argument in the constructor call

Now that we understand how `this` refers to the current object, let's look at how Java variables store primitive values and refer to objects.


## 3.8 Primitive Variables vs. Object References
Primitive variables hold values directly, while object reference variables hold a reference (address) to an object in memory. Both examples below use object references, showing what happens when you **reassign a reference** versus **mutate a field on a shared object**.

### Example 1: Reassigning a Reference (String)
Consider what happens when we copy a String reference and then reassign one of the variables:

```java
String s1 = "Alex";
String s2 = s1;

s2 = "Jordan";

System.out.println(s1);
```

**Output:**
```text
Alex
```

**Why?**

Assigning one reference variable to another copies the reference. Reassigning one variable does not change what the other variable refers to.

[▶ Visualize this Java code step-by-step in Python Tutor](https://pythontutor.com/visualize.html#code=public%20class%20MainClass%20%7B%0A%20%20%20%20public%20static%20void%20main%28String%5B%5D%20args%29%20%7B%0A%20%20%20%20%20%20%20%20String%20s1%20%3D%20%22Alex%22%3B%0A%20%20%20%20%20%20%20%20String%20s2%20%3D%20s1%3B%0A%0A%20%20%20%20%20%20%20%20s2%20%3D%20%22Jordan%22%3B%0A%0A%20%20%20%20%20%20%20%20System.out.println%28s1%29%3B%0A%20%20%20%20%7D%0A%7D&curInstr=0&mode=display&origin=opt-frontend.js&py=java)


### Example 2: Two References, One Shared Object (Student)

Now compare that with mutating a field inside an object when two reference variables point to the same Student instance:

```java
Student s1 = new Student("Alex", 1001, 3.85);
Student s2 = s1;

s2.name = "Jordan";

System.out.println(s1.name);
```

**Output:**
```text
Jordan
```

**Why?**

Both variables refer to the same object. Changing the object's fields through one reference is visible through the other reference.

       Stack (Local Variables)                 Heap (Objects)
      +----------------------+             +---------------------------+
      |                      |             |                           |
      |  s1  ----------------|------------>|        Student            |
      |                      |             |  +---------------------+  |
      |  s2  ----------------|-------------|->| name: "Alex"        |  |
      |                      |             |  | studentId: 1001    |  |
      +----------------------+             |  | gpa: 3.85          |  |
                                           |  +---------------------+  |
                                           +---------------------------+

[▶ Visualize this Java code step-by-step in Python Tutor](https://pythontutor.com/visualize.html#code=public%20class%20MainClass%20%7B%0A%20%20%20%20public%20static%20void%20main%28String%5B%5D%20args%29%20%7B%0A%20%20%20%20%20%20%20%20Student%20s1%20%3D%20new%20Student%28%22Alex%22,%201001,%203.85%29%3B%0A%20%20%20%20%20%20%20%20Student%20s2%20%3D%20s1%3B%0A%0A%20%20%20%20%20%20%20%20s2.name%20%3D%20%22Jordan%22%3B%0A%0A%20%20%20%20%20%20%20%20System.out.println%28s1.name%29%3B%0A%20%20%20%20%7D%0A%7D%0A%0Aclass%20Student%20%7B%0A%20%20%20%20String%20name%3B%0A%20%20%20%20int%20studentId%3B%0A%20%20%20%20double%20gpa%3B%0A%0A%20%20%20%20public%20Student%28String%20name,%20int%20studentId,%20double%20gpa%29%20%7B%0A%20%20%20%20%20%20%20%20this.name%20%3D%20name%3B%0A%20%20%20%20%20%20%20%20this.studentId%20%3D%20studentId%3B%0A%20%20%20%20%20%20%20%20this.gpa%20%3D%20gpa%3B%0A%20%20%20%20%7D%0A%7D&curInstr=0&mode=display&origin=opt-frontend.js&py=java)

Understanding how Java variables store values and refer to objects helps prevent accidental shared-state bugs when passing or copying references.   


### Comparing Object References (`==` vs. `.equals()`)

Now that we understand object references, let's see how Java compares objects.

Consider two `Student` objects with exactly the same information:

```java
Student s1 = new Student("Alex", 1001, 3.85);
Student s2 = new Student("Alex", 1001, 3.85);
Student s3 = s2;

// Comparing references
System.out.println(s1 == s2);
System.out.println(s3 == s2);

// Comparing objects using equals()
System.out.println(s1.equals(s2));
System.out.println(s3.equals(s2));
```

**Output:**
```text
false
true
false
true
```

[▶ Visualize this Java code step-by-step in Python Tutor](https://pythontutor.com/visualize.html#code=public%20class%20MainClass%20%7B%0A%20%20%20%20public%20static%20void%20main%28String%5B%5D%20args%29%20%7B%0A%20%20%20%20%20%20%20%20Student%20s1%20%3D%20new%20Student%28%22Alex%22,%201001,%203.85%29%3B%0A%20%20%20%20%20%20%20%20Student%20s2%20%3D%20new%20Student%28%22Alex%22,%201001,%203.85%29%3B%0A%20%20%20%20%20%20%20%20Student%20s3%20%3D%20s2%3B%0A%0A%20%20%20%20%20%20%20%20System.out.println%28s1%20%3D%3D%20s2%29%3B%0A%20%20%20%20%20%20%20%20System.out.println%28s3%20%3D%3D%20s2%29%3B%0A%20%20%20%20%20%20%20%20System.out.println%28s1.equals%28s2%29%29%3B%0A%20%20%20%20%20%20%20%20System.out.println%28s3.equals%28s2%29%29%3B%0A%20%20%20%20%20%20%20%20%0A%20%20%20%20%7D%0A%7D%0A%0Aclass%20Student%20%7B%0A%20%20%20%20String%20name%3B%0A%20%20%20%20int%20studentId%3B%0A%20%20%20%20double%20gpa%3B%0A%0A%20%20%20%20public%20Student%28String%20name,%20int%20studentId,%20double%20gpa%29%20%7B%0A%20%20%20%20%20%20%20%20this.name%20%3D%20name%3B%0A%20%20%20%20%20%20%20%20this.studentId%20%3D%20studentId%3B%0A%20%20%20%20%20%20%20%20this.gpa%20%3D%20gpa%3B%0A%20%20%20%20%7D%0A%7D&curInstr=0&mode=display&origin=opt-frontend.js&py=java25)

**Why?**

- `==` checks whether two reference variables point to the **same object in memory**.
- `.equals()` also compares object references by default because the `Student` class has not overridden the `equals()` method inherited from Java's `Object` class.

Although both objects contain the same student information, they are two separate objects in memory.

**Important:** Classes such as `String` override `.equals()` to compare their contents. For a custom class such as `Student`, we must override `.equals()` if we want to compare objects based on their fields.

Use `==` to compare primitive values or check whether two references point to the same object. Use `.equals()` to compare object contents when the class provides an appropriate implementation.

Another important part of writing maintainable Java code is following consistent naming conventions.

## 3.9 Organizing Classes and Files in Java

So far, we have written Java classes and created objects. In our examples, we often placed the `Student` class and the `Main` class in separate code blocks.

But what happens when we build a larger program with many classes?

Imagine building a **Student Management System**. It might contain:

- `Student` – stores student information.
- `Teacher` – stores teacher information.
- `Course` – stores course information.
- `Main` – runs the program.

Should we put all these classes in one file?

Java allows multiple classes in a single file, but organizing classes into separate files makes programs easier to read, maintain, and reuse.

### 3.9.1 One Public Class per File

In Java, a source file can contain multiple classes, but it can have **at most one public top-level class**.

The filename must match the name of the public class, including capitalization.

For example, if a class is named `Student`, its file must be named `Student.java`.

**Student.java**

```java
public class Student {
    String name;
    int studentId;
}
```

**Main.java**

```java
public class Main {
    public static void main(String[] args) {
        Student student1 = new Student();

        student1.name = "Alex";
        student1.studentId = 1001;

        System.out.println(student1.name);
    }
}
```

Here, we have two public classes, each stored in its own file.

**Important rules:**

- A public class must be declared in a file with the same name.
- A Java file can contain only one public top-level class.
- A file can contain additional non-public top-level classes.
- Java is case-sensitive, so `Student.java` and `student.java` are different filenames.

**What happens if the filename does not match?**

For example, if we save the public `Student` class in `Person.java`, Java reports a compilation error.

### 3.9.2 Creating Multiple Java Files

Let's create a small Student Management System using separate Java files.

Instead of putting everything into one file, we will create two files:

```text
StudentManagement/
├── Student.java
└── Main.java
```

**File 1: Student.java**

```java
public class Student {
    String name;
    int studentId;

    public Student(String name, int studentId) {
        this.name = name;
        this.studentId = studentId;
    }

    public void displayInfo() {
        System.out.println("Name: " + name);
        System.out.println("Student ID: " + studentId);
    }
}
```

**File 2: Main.java**

```java
public class Main {
    public static void main(String[] args) {
        Student student1 = new Student("Alex", 1001);
        Student student2 = new Student("Sam", 1002);

        student1.displayInfo();
        student2.displayInfo();
    }
}
```

**Output:**

```text
Name: Alex
Student ID: 1001
Name: Sam
Student ID: 1002
```

Notice that `Main.java` can create `Student` objects and call their methods even though the `Student` class is written in another file.

Java compiles and uses both classes as part of the same project.

**Key idea:** Each class has its own responsibility, and the classes work together to build the complete program.

### 3.9.3 Understanding Project Folder Structure

As programs become larger, we need a better way to organize files.

For example, a Student Management System might contain several classes. We can organize these files inside a project folder.

A typical Java project might look like this:

```text
StudentManagement/
│
├── src/
│   ├── Main.java
│   ├── Student.java
│   ├── Teacher.java
│   └── Course.java
│
└── out/
```

Let's understand the folders:

| Folder/File | Purpose |
|---|---|
| `StudentManagement` | Main project folder |
| `src` | Contains Java source code (`.java` files) |
| `Main.java` | Contains the main method |
| `Student.java` | Defines the Student class |
| `Teacher.java` | Defines the Teacher class |
| `Course.java` | Defines the Course class |
| `out` | Stores compiled output in many IDE projects |

**Important:** The `src` folder is a common convention used by Java IDEs. Java does not require every project to use a folder named `src`.

When you create a Java project in IntelliJ IDEA or VS Code, you can organize your source files inside the source folder.

### 3.9.4 Introduction to Packages

Imagine that our Student Management System grows. We now have dozens of classes.

Keeping every file directly inside the same folder can become difficult to manage.

Java provides **packages** to group related classes together.

A package is a way to organize related Java classes and interfaces.

For example, we can organize our project like this:

```text
StudentManagement/
│
└── src/
    ├── app/
    │   └── Main.java
    │
    └── school/
        ├── Student.java
        ├── Teacher.java
        └── Course.java
```

Here:

- The `school` package contains classes related to the school.
- The `app` package contains the main application.

#### Declaring a Package

To place a class inside a package, use the `package` keyword at the beginning of the Java file.

**Student.java**

```java
package school;

public class Student {
    String name;
    int studentId;

    public Student(String name, int studentId) {
        this.name = name;
        this.studentId = studentId;
    }

    public void displayInfo() {
        System.out.println("Name: " + name);
        System.out.println("Student ID: " + studentId);
    }
}
```

The statement `package school;` tells Java that the `Student` class belongs to the `school` package.

**Important package rules:**

- The package declaration must be the first non-comment statement in the file.
- Package names are conventionally written in lowercase.
- The folder structure should match the package name.
- Classes in the same package can use one another without an import statement.

### 3.9.5 Import Statements

Now, suppose our `Main` class is inside the `app` package, while the `Student` class is inside the `school` package.

How can `Main` use the `Student` class?

We use the `import` keyword.

**Main.java**

```java
package app;

// Import Student from the school package
import school.Student;

public class Main {
    public static void main(String[] args) {
        Student student1 = new Student("Alex", 1001);
        student1.displayInfo();
    }
}
```

**Output:**

```text
Name: Alex
Student ID: 1001
```

Let's understand the import statement:

```java
import school.Student;
```

- `school` is the package name.
- `Student` is the class name.
- The import statement allows us to refer to `Student` by its simple name instead of writing its full package name every time.

#### Importing Multiple Classes

Suppose we want to use both `Student` and `Teacher` from the `school` package.

We can import them individually:

```java
import school.Student;
import school.Teacher;
```

Or import all accessible types in the package using a wildcard (`*`):

```java
import school.*;
```

**Note:** The wildcard imports types directly inside that package. It does not automatically import classes from its subpackages.

#### Using a Class Without an Import

We can also use a class by writing its fully qualified name.

For example:

```java
school.Student student1 =
    new school.Student("Alex", 1001);
```

This works without an import statement, but it can make code harder to read when used repeatedly.

### 3.9.6 Access Modifiers and Packages

Recall from the Encapsulation chapter that Java provides access modifiers to control who can access fields, methods, and classes.

Packages also affect accessibility.

Consider these four access levels:

| Access Modifier | Same Class | Same Package | Different Package (Subclass) | Different Package (Non-Subclass) |
|---|---|---|---|---|
| `private` | Yes | No | No | No |
| Default (no modifier) | Yes | Yes | No | No |
| `protected` | Yes | Yes | Yes* | No |
| `public` | Yes | Yes | Yes | Yes |

*Protected access in a different package is available to subclasses, subject to Java's inheritance access rules.*

Let's look at a simple example.

**Student.java**

```java
package school;

public class Student {
    public String name = "Alex";
    private int studentId = 1001;

    public void displayInfo() {
        System.out.println(name);
        System.out.println(studentId);
    }
}
```

**Main.java**

```java
package app;

import school.Student;

public class Main {
    public static void main(String[] args) {
        Student student1 = new Student();

        // Allowed: name is public
        System.out.println(student1.name);

        // Not allowed: studentId is private
        // System.out.println(student1.studentId);

        // Allowed: displayInfo() is public
        student1.displayInfo();
    }
}
```

**Output:**

```text
Alex
Alex
1001
```

Why?

- `name` is public, so it can be accessed from another package.
- `studentId` is private, so it can only be accessed directly inside the `Student` class.
- `displayInfo()` is public, so the `Main` class can call it.

This is another example of encapsulation: a class controls how its internal data can be accessed.

**Remember:**

- `private` protects members within their own class.
- Default access (no modifier) allows access within the same package.
- `protected` allows same-package access and certain subclass access.
- `public` allows access wherever the class or member is otherwise accessible.

### 3.9.7 Compiling and Running Multiple Java Files

When a Java program contains multiple files, all required classes must be available during compilation and execution.

If you are using IntelliJ IDEA or VS Code, the IDE usually handles compilation for you when you run the main class.

You can also compile and run a simple project from the terminal.

For example, if `Main.java` and `Student.java` are in the same folder:

**Compile:**

```bash
javac Main.java Student.java
```

This generates `.class` files for the compiled classes.

**Run:**

```bash
java Main
```

Notice that we use the class name `Main`, not `Main.java`, when running the program.

For a project that uses packages, compile from the source directory:

```bash
javac -d out app/Main.java school/Student.java
```

Then run:

```bash
java -cp out app.Main
```

Here:

- `-d out` tells Java where to place the compiled `.class` files.
- `-cp out` tells Java where to find the compiled classes.
- `app.Main` identifies the main class using its fully qualified name.

Students do not need to memorize these commands immediately. The important idea is that Java uses the package structure to locate and organize compiled classes.

## 3.10 Java Naming Conventions

Another important part of writing maintainable Java code is following consistent naming conventions.

Java naming conventions make programs easier to read and understand, especially when working with multiple classes and files.

Here are the most common conventions:

| Element | Convention | Example |
|---|---|---|
| Class names | PascalCase | `Student`, `BankAccount` |
| Interface names | PascalCase | `Runnable`, `Payment` |
| Method names | camelCase | `displayInfo()`, `calculateTotal()` |
| Variable names | camelCase | `studentName`, `totalPrice` |
| Constants | UPPER_SNAKE_CASE | `MAX_SIZE`, `PI` |
| Package names | lowercase | `school`, `studentmanagement` |

### Examples

**Class names:**

```java
public class StudentManagement {
}
```

Each word starts with a capital letter.

**Method and variable names:**

```java
public class Student {
    String studentName;

    public void displayStudentInfo() {
        System.out.println(studentName);
    }
}
```

The first word starts with a lowercase letter, and each following word starts with a capital letter.

**Constants:**

```java
public class Student {
    public static final double MAX_GPA = 4.0;
}
```

Constants use uppercase letters with underscores between words.

**Package names:**

```java
package studentmanagement;
```

Package names are conventionally lowercase.

**Remember:** Java naming conventions are guidelines for writing readable code. They are not all compiler requirements.

## 3.11 Chapter Summary

In this chapter, we learned how Java organizes classes and objects into files and packages.

| Concept | Description |
|---|---|
| Public class per file | A Java source file can contain at most one public top-level class. |
| Multiple Java files | A project can contain multiple classes stored in separate `.java` files. |
| Project structure | Organizes source files into folders. |
| Packages | Group related classes and interfaces. |
| `package` | Declares which package a class belongs to. |
| `import` | Allows us to use classes from other packages by their simple names. |
| Access modifiers | Control which classes and packages can access members. |
| Naming conventions | Make Java code easier to read and maintain. |

### Quick Review

<details>
<summary>1. Can a Java file contain more than one public class?</summary>

No. A Java source file can contain at most one public top-level class.
</details>

<details>
<summary>2. What must the filename match?</summary>

The filename must match the name of the public top-level class, including capitalization.
</details>

<details>
<summary>3. What is the purpose of a package?</summary>

A package groups related classes and interfaces together.
</details>

<details>
<summary>4. What keyword is used to access a class from another package?</summary>

The `import` keyword.
</details>

<details>
<summary>5. Can a class in another package directly access a private field?</summary>

No. A private field can only be accessed directly within its declaring class.
</details>

<details>
<summary>6. What is the difference between `Main.java` and `Main.class`?</summary>

- `Main.java` contains the Java source code.
- `Main.class` contains the compiled Java bytecode.
</details>

 
## 3.10 Java Naming Conventions

Java follows standard naming conventions to make code readable, consistent, and easier to maintain.

| **Name** | **Convention** | **Examples** |
|---|---|---|
| **Class name** | Start with an uppercase letter. Use a noun. | `String`, `Color`, `Button`, `System` |
| **Interface name** | Start with an uppercase letter. Often use an adjective. | `Runnable`, `Remote`, `ActionListener` |
| **Method name** | Start with a lowercase letter. Use a verb. | `actionPerformed()`, `main()`, `print()`, `println()` |
| **Variable name** | Start with a lowercase letter. Use descriptive names. | `firstName`, `orderNumber` |
| **Package name** | Use lowercase letters. | `java.lang`, `java.util`, `java.sql` |
| **Constant name** | Use uppercase letters. Separate words with underscores (`_`). | `RED`, `YELLOW`, `MAX_PRIORITY` |


## 3.11 Complete Example: Student Class

The following program combines fields, constructors, `this`, instance methods, and object creation.

Save the code in a file named `Main.java`.

```java
class Student {
    String name;
    int studentId;
    double gpa;

    public Student(String name, int studentId, double gpa) {
        this.name = name;
        this.studentId = studentId;
        this.gpa = gpa;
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

### What to Notice

1. `Student` defines the fields and methods its objects have.
2. Each constructor call initializes a different object.
3. `this` distinguishes fields from parameters.
4. `displayProfile()` displays information for the object on which it is called.
5. Both students use the same class but store different data.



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

Every Java object is an instance of a class. Objects are typically created using the `new` keyword.

</details>

**6. Can an object reference be `null`?**

<details>
<summary>Show Answer</summary>

Yes. An object reference can be assigned `null`, which means it does not currently refer to any object.

</details>


## Summary

* **Methods** perform tasks and may return values or use `void`.
* **Parameters** are variables declared in method definitions; **arguments** are values passed to methods.
* **Procedural programming** organizes code around functions.
* **OOP** organizes data and behavior into objects.
* **Classes** define the structure and behavior of objects.
* **Fields** store an object's state.
* **Constructors** initialize objects.
* **`this`** refers to the current object.
* **Instance methods** operate on an object's data.
* **`new`** creates an object.
* **Object references** allow multiple variables to refer to the same object.

**The big idea:** A class defines what an object has and does. An object is a specific instance with its own state.
