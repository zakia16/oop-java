
# Week 4: Constructors, Object References, and Organizing Classes in Java

In the previous chapter, we learned how to create classes and objects in Java. But how do we initialize an object's data when it is created? What happens when two variables refer to the same object? And how do we organize a Java project when it contains multiple classes?

This chapter explores constructors, the `this` keyword, object references, and how to organize Java classes into separate files and packages.

By the end of this chapter, you should be able to:

- Explain what a constructor is and why it is used.
- Create no-argument and parameterized constructors.
- Use constructor overloading.
- Understand the purpose of the `this` keyword.
- Explain the difference between primitive variables and object references.
- Compare object references using `==` and `.equals()`.
- Organize Java classes into multiple files.
- Understand packages and import statements.

---

## 4.1 Constructors

Imagine you are building a student management system. Every time a new student joins the university, you need to create a `Student` object and assign values to its fields.

For example:

```java
Student student1 = new Student();

student1.name = "Alex";
student1.studentId = 1001;
student1.gpa = 3.85;
```

Notice that we need several statements to initialize one student.

Imagine doing this for 100 students! That would require many extra lines of code.

Wouldn't it be easier if we could create an object and initialize all its fields in one step?

That's exactly what **constructors** are for!

A **constructor** is a special member of a class that runs automatically when an object is created using the `new` keyword. It initializes the object's fields.

### Constructor Rules

- The constructor name must match the class name.
- A constructor does not have a return type, not even `void`.
- Java provides a default no-argument constructor only if no constructor is declared in the class.
- A class can have multiple constructors with different parameter lists.

### 4.1.1 Default (No-Argument) Constructor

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

### 4.1.2 Parameterized Constructor

A **parameterized constructor** takes one or more parameters, allowing us to pass initial values when creating an object.

Instead of creating an empty object and assigning values afterward, we can initialize the object in one step.

**Example:**

```java
public class Student {
    String name;
    int studentId;
    double gpa;

    // Parameterized constructor
    public Student(String name, int studentId, double gpa) {
        this.name = name;
        this.studentId = studentId;
        this.gpa = gpa;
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

#### Java vs. Python: Constructors

If you have learned Python, you may recognize the idea of initializing an object.

In Python, we use the `__init__()` method:

**Python:**

```python
class Student:
    def __init__(self, name, studentId, gpa):
        self.name = name
        self.studentId = studentId
        self.gpa = gpa

student1 = Student("Alex", 1001, 3.85)
```

**Java:**

```java
public class Student {
    String name;
    int studentId;
    double gpa;

    public Student(String name, int studentId, double gpa) {
        this.name = name;
        this.studentId = studentId;
        this.gpa = gpa;
    }
}

Student student1 = new Student("Alex", 1001, 3.85);
```

| Python | Java |
|---|---|
| `__init__()` | Constructor with the class name |
| `self` | `this` |
| No `new` keyword is needed | Use `new` to create an object |
| Parameters can have default values | Use constructor overloading to provide different initialization options |

**Remember:** Python's `__init__()` initializes an object after it is created. Java constructors are part of the object creation process.

### 4.1.3 Constructor Overloading

Imagine you are building a student registration system. Not every student has the same information available when they register.

- Sometimes, we do not know anything about the student yet.
- Sometimes, we know the student's name and ID, but the GPA is not available.
- Sometimes, we have all the information, including the GPA.

Do we need to create a different class for each situation?

No! Java allows a class to have multiple constructors with different parameter lists. This is called **constructor overloading**.

Let's update our `Student` class:

```java
public class Student {
    String name;
    int studentId;
    double gpa;

    // Constructor 1: No arguments
    public Student() {
        this.name = "Unknown";
        this.studentId = 0;
        this.gpa = 0.0;
    }

    // Constructor 2: Two parameters
    public Student(String name, int studentId) {
        this.name = name;
        this.studentId = studentId;
        this.gpa = 0.0;
    }

    // Constructor 3: Three parameters
    public Student(String name, int studentId, double gpa) {
        this.name = name;
        this.studentId = studentId;
        this.gpa = gpa;
    }
}
```

Now we can create Student objects in different ways:

```java
Student student1 = new Student();
Student student2 = new Student("Jordan", 1003);
Student student3 = new Student("Alex", 1001, 3.85);
```

Java automatically selects the matching constructor based on the number and types of arguments passed.

| Object Creation | Constructor Called |
|---|---|
| `new Student()` | Constructor 1 |
| `new Student("Jordan", 1003)` | Constructor 2 |
| `new Student("Alex", 1001, 3.85)` | Constructor 3 |

**Important:** Constructors must have different parameter lists. Changing only the parameter names or return type does not create a valid overloaded constructor.

---

## 4.2 The `this` Keyword

In the previous section, we used `this` inside constructors:

```java
public Student(String name, int studentId, double gpa) {
    this.name = name;
    this.studentId = studentId;
    this.gpa = gpa;
}
```

But what exactly does `this` mean?

The **`this` keyword refers to the current object**. It is commonly used when constructor or method parameters have the same names as instance fields.

Let's look at one line:

```java
this.name = name;
```

- `this.name` refers to the instance field belonging to the current object.
- `name` refers to the constructor parameter.

The parameter name is the same as the field name, so the parameter shadows the field. Using `this` makes it clear which one we mean.

### What Happens If We Omit `this`?

Consider this constructor:

```java
public class Student {
    String name;
    int studentId;

    public Student(String name, int studentId) {
        name = name;
        studentId = studentId;
    }
}
```

What happens when we create an object?

```java
Student student1 = new Student("Alex", 1001);

System.out.println(student1.name);
System.out.println(student1.studentId);
```

**Output:**

```text
null
0
```

Why?

Without `this`, Java treats both sides of the assignments as the constructor parameters. The instance fields are never initialized, so they keep their default values.

**Try it yourself:**

[▶ Visualize this Java code step-by-step in Python Tutor](https://pythontutor.com/java.html)

Remove `this` from the constructor and observe what happens.

**Remember:** When a parameter and an instance field have the same name, use `this` to refer to the instance field.

---

## 4.3 Primitive Variables vs. Object References

Now that we understand how constructors initialize objects, let's look at how Java variables store values and refer to objects.

In Java, variables are divided into two main categories:

**Primitive variables** store actual values directly.

Examples:

```java
int age = 20;
double gpa = 3.85;
boolean enrolled = true;
```

**Reference variables** store references to objects rather than the objects themselves.

For example:

```java
Student student1 = new Student("Alex", 1001, 3.85);
```

Here:

- `new Student(...)` creates a Student object.
- `student1` stores a reference to that object.

Let's explore what happens when we copy and change object references.

### 4.3.1 Reassigning a Reference (String Example)

Consider what happens when we copy a String reference and then reassign one of the variables:

```java
String s1 = "Alex";
String s2 = s1;

s2 = "Jordan";

System.out.println(s1);
System.out.println(s2);
```

**Output:**

```text
Alex
Jordan
```

**Why?**

When we assign `s2 = s1`, both variables initially refer to the same String object.

However, when we assign a new String to `s2`, only `s2` changes what it refers to. `s1` still refers to `"Alex"`.

Remember that String objects are immutable, meaning their contents cannot be changed after creation.

[▶ Visualize this Java code step-by-step in Python Tutor](https://pythontutor.com/java.html)

### 4.3.2 Two References, One Shared Object (Student Example)

Now compare that with changing a field inside an object when two reference variables point to the same Student object.

```java
Student s1 = new Student("Alex", 1001, 3.85);

Student s2 = s1;

s2.name = "Jordan";

System.out.println(s1.name);
System.out.println(s2.name);
```

**Output:**

```text
Jordan
Jordan
```

**Why?**

Both `s1` and `s2` refer to the same Student object.

When we change the object's `name` field using `s2`, the change is visible through `s1` as well.

The following diagram illustrates this concept:

```text
       Stack (Local Variables)             Heap (Objects)

       +------------------+             +----------------------+
       |                  |             |                      |
       |  s1 -------------|------------>|       Student        |
       |                  |             |  +----------------+  |
       |  s2 -------------|------------>|  | name: "Jordan"  |  |
       |                  |             |  | studentId: 1001 |  |
       +------------------+             |  | gpa: 3.85       |  |
                                        |  +----------------+  |
                                        +----------------------+
```

[▶ Visualize this Java code step-by-step in Python Tutor](https://pythontutor.com/java.html)

**Important:** Assigning one object reference to another does not create a new object. Both variables can refer to the same object.

Understanding object references helps prevent accidental shared-state bugs when copying or passing references.

### 4.3.3 Comparing Object References (`==` vs. `.equals()`)

Now that we understand object references, let's see how Java compares objects.

Consider two Student objects with exactly the same information:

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

**Why?**

The `==` operator checks whether two reference variables point to the same object.

- `s1 == s2` returns `false` because they refer to two different objects.
- `s3 == s2` returns `true` because both variables refer to the same object.

What about `.equals()`?

By default, the `.equals()` method inherited from Java's `Object` class also compares object references.

Therefore:

- `s1.equals(s2)` returns `false`.
- `s3.equals(s2)` returns `true`.

Although `s1` and `s2` contain the same student information, they are separate objects in memory.

**Important:** Classes such as `String` override `.equals()` to compare their contents. For a custom class such as `Student`, we must override `.equals()` if we want to compare objects based on their fields.

| Comparison | What It Checks |
|---|---|
| `==` with primitives | Whether primitive values are equal |
| `==` with objects | Whether references point to the same object |
| `.equals()` | Object equality as defined by the class |

**Remember:**

- Use `==` to compare primitive values or check whether two references point to the same object.
- Use `.equals()` to compare object contents when the class provides an appropriate implementation.

[▶ Visualize this Java code step-by-step in Python Tutor](https://pythontutor.com/java.html)

---

## 4.4 Organizing Classes and Files in Java

As a Java program grows, keeping all the code in one file can make it difficult to read and maintain.

Imagine building a Student Management System. The program might need several classes:

- `Student` – stores student information.
- `Teacher` – stores teacher information.
- `Course` – stores course information.
- `Main` – contains the `main()` method and runs the program.

Instead of putting all these classes in one file, Java allows us to organize them into separate files.

Let's explore how Java organizes classes and files.

### 4.4.1 Organizing Classes into Multiple Java Files

In Java, we can create a separate `.java` file for each class. This makes our code easier to organize, read, and maintain.

**Important Rules:**

- A Java file can contain multiple top-level classes.
- A Java file can have at most one public top-level class.
- If a class is declared `public`, the filename must match the class name exactly, including capitalization.

**Example:**

Suppose we want to create a simple Student Management System. We can organize the code into two files.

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
        Student s1 = new Student("Alex", 1001);
        Student s2 = new Student("Sam", 1002);

        s1.displayInfo();
        s2.displayInfo();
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

Notice that:

- `Student.java` contains the `Student` class.
- `Main.java` contains the `Main` class and the `main()` method.
- The `Main` class creates and uses objects of the `Student` class.
- Both files are in the same folder, so we do not need an `import` statement to use `Student`.

**What happens if the filename does not match the public class name?**

For example, if we declare:

```java
public class Student {
}
```

but save the file as `Person.java`, Java will produce a compilation error.

The filename must match the public class name exactly:

```text
Student.java  →  public class Student
Main.java     →  public class Main
```

### 4.4.2 Understanding Project Folder Structure

When a Java project contains several files, it is helpful to organize them into folders.

For example, a simple project might look like this:

```text
StudentManagement/
│
└── src/
    ├── Main.java
    ├── Student.java
    ├── Teacher.java
    └── Course.java
```

| File/Folder | Purpose |
|---|---|
| `src` | Contains the Java source code (`.java` files). |
| `Main.java` | Contains the `main()` method. |
| `Student.java` | Contains the `Student` class. |
| `Teacher.java` | Contains the `Teacher` class. |
| `Course.java` | Contains the `Course` class. |

**Note:** The `src` folder is a common convention used by Java IDEs, including IntelliJ IDEA. It is not required by Java.

As projects grow, we can organize related classes into packages.

### 4.4.3 Introduction to Packages

A **package** is a way to organize related Java classes into groups.

Think of a package as a folder that contains related classes.

For example, a school management system might organize its classes like this:

```text
StudentManagement/
│
└── src/
    │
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
- The `app` package contains the main application class.

To place a class inside a package, use the `package` keyword at the beginning of the Java file.

**Example: Student.java**

```java
package school;

public class Student {
    String name;

    public Student(String name) {
        this.name = name;
    }

    public void displayInfo() {
        System.out.println("Student Name: " + name);
    }
}
```

The statement:

```java
package school;
```

tells Java that the `Student` class belongs to the `school` package.

**Important Rules:**

- The `package` statement must appear before import statements and class declarations (except comments).
- Package names are conventionally written in lowercase.
- The folder structure should match the package name.
- Classes in the same package do not need an import statement to refer to one another, subject to access rules.

### 4.4.4 Import Statements

What if we want to use a class from another package?

We can use the `import` keyword to make that class available by its simple name.

For example, suppose `Student.java` is inside the `school` package, and `Main.java` is inside the `app` package.

**File 1: Student.java**

```java
package school;

public class Student {
    String name;

    public Student(String name) {
        this.name = name;
    }

    public void displayInfo() {
        System.out.println("Student Name: " + name);
    }
}
```

**File 2: Main.java**

```java
package app;

import school.Student;

public class Main {
    public static void main(String[] args) {
        Student s1 = new Student("Alex");

        s1.displayInfo();
    }
}
```

**Output:**

```text
Student Name: Alex
```

Notice the statement:

```java
import school.Student;
```

It allows us to use the `Student` class without writing its full package name every time.

#### Importing Multiple Classes

We can import individual classes:

```java
import school.Student;
import school.Teacher;
import school.Course;
```

Or use a wildcard (`*`) to import all accessible types directly from a package:

```java
import school.*;
```

**Note:** The wildcard does not import classes from subpackages.

#### Using a Fully Qualified Class Name

We can also use a class without an import statement by writing its full package name:

```java
package app;

public class Main {
    public static void main(String[] args) {
        school.Student s1 = new school.Student("Alex");

        s1.displayInfo();
    }
}
```

The fully qualified class name includes the package name followed by the class name.

---

## 4.5 Chapter Review

Test your understanding of the concepts covered in this chapter.

### Question 1: Constructors

What is the main purpose of a constructor in Java?

<details>
<summary>Show Answer</summary>

A constructor initializes an object's fields when the object is created.

</details>

### Question 2: Default Constructor

When does Java automatically provide a default no-argument constructor?

<details>
<summary>Show Answer</summary>

Java provides a default no-argument constructor only when the programmer does not declare any constructor in the class.

</details>

### Question 3: Constructor Overloading

Can a Java class have multiple constructors?

<details>
<summary>Show Answer</summary>

Yes. A class can have multiple constructors with different parameter lists. This is called constructor overloading.

</details>

### Question 4: The `this` Keyword

What does `this` refer to in Java?

<details>
<summary>Show Answer</summary>

`this` refers to the current object. It is commonly used to distinguish instance fields from parameters with the same names.

</details>

### Question 5: Object References

What happens when we assign one object reference variable to another?

<details>
<summary>Show Answer</summary>

The reference is copied, not the object. Both variables can refer to the same object.

</details>

### Question 6: `==` vs. `.equals()`

What is the difference between `==` and `.equals()` when comparing objects?

<details>
<summary>Show Answer</summary>

`==` checks whether two references point to the same object. `.equals()` checks object equality according to the implementation of that method.

</details>

### Question 7: Java Files

If a Java file contains a public class named `Student`, what must the filename be?

<details>
<summary>Show Answer</summary>

`Student.java`

</details>

### Question 8: Packages

What is the purpose of a package in Java?

<details>
<summary>Show Answer</summary>

A package organizes related Java classes into groups and helps structure larger projects.

</details>

---

## Key Takeaways

By completing this chapter, you should understand:

- Constructors initialize objects when they are created.
- Java supports no-argument, parameterized, and overloaded constructors.
- The `this` keyword refers to the current object.
- Primitive variables store values, while reference variables refer to objects.
- Two reference variables can point to the same object.
- `==` checks reference identity, while `.equals()` compares objects according to its implementation.
- Java allows classes to be organized into separate files and packages.
- The `import` statement allows us to use classes from other packages.

In the next chapter, we will learn about **Encapsulation and Access Modifiers**, which help us protect an object's data and control how other classes interact with it.
