
# Week 3: Java Arrays and Methods

This chapter introduces fixed-size one-dimensional arrays and Java methods. You will learn how to store and process multiple values using arrays, define and call methods, and use parameters and return values to organize your programs. Examples comparing Java with Python will help you understand the differences between the two languages.



<img width="876" height="481" alt="image" src="https://github.com/user-attachments/assets/5b1661fc-b847-4e9a-8e9e-75cb23cc73ae" />



## How Java Works Under the Hood

Java is known as a **compiler-interpreter** language because it uses **both compilation and interpretation** to execute a program.     
Java uses a two-step execution model: **compilation** and **JVM execution**.


<img width="1207" height="467" alt="image" src="https://github.com/user-attachments/assets/b3a0b2df-aef7-4377-abea-b14ddc343b12" />

More on: https://www.geeksforgeeks.org/java/why-java-is-called-a-compiler-interpreter-language/

---

## 3.1 Arrays

An **array** is a fixed-size container that stores multiple elements of the same data type. 

### 3.1.X Python vs. Java: Arrays

Python and Java both use indexes to access elements, starting at `0`. However, they differ in how arrays (lists in Python) are created and used.

| Concept | Python | Java |
|---|---|---|
| Create an array/list | `grades = [98, 75, 82]` | `int[] grades = {98, 75, 82};` |
| Access an element | `grades[0]` | `grades[0]` |
| Modify an element | `grades[1] = 90` | `grades[1] = 90;` |
| Get the length | `len(grades)` | `grades.length` |
| Print all elements | `print(grades)` | Use a `for` loop |
| Add an element | `grades.append(90)` | Create a new, larger array and copy the existing elements. |

**Example:**

**Python:**

```python
grades = [98, 75, 82]

print(grades[0])
print(grades[2])
print(len(grades))

# Add an element
grades.append(90)

print(grades)
```

**Output:**

```text
98
82
3
[98, 75, 82, 90]
```

**Java:**

```java
public class Main {
    public static void main(String[] args) {

        int[] grades = {98, 75, 82};

        System.out.println(grades[0]);
        System.out.println(grades[2]);
        System.out.println(grades.length);

        // Create a new array with a larger size
        int[] newGrades = new int[4];

        // Copy the existing elements
        for (int i = 0; i < grades.length; i++) {
            newGrades[i] = grades[i];
        }

        // Add a new element
        newGrades[3] = 90;

        // Print all elements
        for (int i = 0; i < newGrades.length; i++) {
            System.out.println(newGrades[i]);
        }
    }
}
```

**Output:**

```text
98
82
3
98
75
82
90
```

**Note:**
- Python lists can grow or shrink as elements are added or removed.
- Java arrays have a fixed size after creation.
- Java requires the array's element data type to be declared.
- To add an element to a Java array, you must create a new, larger array.
  
---




### 3.1.4 Array Default Values

When an array is created using `new`, Java automatically assigns default values to its elements.

| Data Type | Default Value |
|---|---|
| `int`, `long`, `short`, `byte` | `0` |
| `double`, `float` | `0.0` |
| `char` | `'\u0000'` |
| `boolean` | `false` |
| Reference types (such as `String`) | `null` |

**Example:**

```java
public class ArrayDefaults {
    public static void main(String[] args) {
        int[] numbers = new int[3];
        double[] prices = new double[3];
        boolean[] results = new boolean[3];
        String[] names = new String[3];

        System.out.println(numbers[0]);
        System.out.println(prices[0]);
        System.out.println(results[0]);
        System.out.println(names[0]);
    }
}
```

**Output:**

```text
0
0.0
false
null
```

**Remember:** These default values apply to array elements when an array is created. They are not automatically assigned to ordinary local variables.

### 3.1.5 Common Array Operations

Let's look at some common operations we can perform using arrays.

#### Example 1: Calculate the Sum

Suppose we have an array of exam scores and want to calculate their total.

```java
int[] scores = {10, 20, 30};
int sum = 0;

for (int score : scores) {
    sum += score;
}

System.out.println("Total: " + sum);
```

**Output:**

```text
Total: 60
```

#### Example 2: Find the Maximum Value

We can use a loop to find the largest value in an array.

```java
int[] numbers = {10, 45, 20, 30};

// Assume the first element is the maximum
int max = numbers[0];

for (int number : numbers) {
    if (number > max) {
        max = number;
    }
}

System.out.println("Maximum: " + max);
```

**Output:**

```text
Maximum: 45
```

#### Example 3: Search for a Value

We can search an array to determine whether a particular value exists.

```java
int[] numbers = {10, 20, 30, 40};
int target = 30;
boolean found = false;

for (int number : numbers) {
    if (number == target) {
        found = true;
        break;
    }
}

System.out.println(found);
```

**Output:**

```text
true
```

The variable `found` starts as `false`. If the target value is found, it becomes `true`, and `break` stops the loop.

---

## 3.2 Java Methods: The Building Blocks

So far, we have written code inside the `main()` method. As programs become larger, putting all the code in one method can make programs difficult to read and maintain.

A **method** is a named block of code that performs a specific task. Methods help us organize programs, reuse code, and break complex problems into smaller steps.

In Python, functions are defined using `def` and can exist outside a class. In Java, methods must be declared inside a class.

### 3.2.1 Methods That Return Values

A method can perform a calculation and return the result using the `return` statement.

**Example:**

```java
public static int add(int a, int b) {
    return a + b;
}
```

Let's break down the method:

| Part | Description |
|---|---|
| `public` | Access modifier |
| `static` | Allows the method to be called without creating an object |
| `int` | Return type |
| `add` | Method name |
| `int a, int b` | Parameters |
| `return a + b;` | Returns the result |

The return type tells Java what kind of value the method sends back.

For example:

```java
public static double calculateAverage(double a, double b) {
    return (a + b) / 2;
}
```

This method returns a `double` value.

### 3.2.2 `void` Methods

Not every method needs to return a value.

A `void` method performs an action but does not return a result.

**Example:**

```java
public static void displayMessage() {
    System.out.println("Hello, Java!");
}
```

Because this method does not return a value, its return type is `void`.

### Complete Example

Let's put both methods inside a class and call them from `main()`.

```java
public class Calculator {

    // Method that returns an integer
    public static int add(int a, int b) {
        return a + b;
    }

    // Method that does not return a value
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

The program begins executing in `main()`.

1. `add(3, 4)` calls the `add()` method and returns `7`.
2. `displayMessage()` calls the method that prints a message.

**Key Point:** A method does not execute just because it is defined. It must be called for its code to run.

### 3.2.3 Parameters and Arguments

**Parameters** are variables listed in a method definition. **Arguments** are the actual values supplied when calling the method.

Consider this example:

```java
public static void printMessage(String message) {
    System.out.println(message);
}

public static void main(String[] args) {
    printMessage("Hello, Java!");
}
```

**Output:**

```text
Hello, Java!
```

Here:

- `message` is the parameter.
- `"Hello, Java!"` is the argument.

When the method is called, the argument is passed to the parameter.

#### Multiple Parameters

A method can accept multiple parameters.

```java
public static void printMessage(String message, String extraText) {
    System.out.println(message + extraText);
}

public static void main(String[] args) {
    printMessage("Hello, Java", "!");
}
```

**Output:**

```text
Hello, Java!
```

Notice that each parameter has a declared data type.

When calling the method, provide the actual values without declaring their types.

```java
printMessage("Hello, Java", "!");
```

Do not write:

```java
// Incorrect
printMessage(String "Hello, Java", String "!");
```

#### Python vs. Java

Python:

```python
def add(a, b):
    return a + b

print(add(3, 4))
```

Java:

```java
public static int add(int a, int b) {
    return a + b;
}

public static void main(String[] args) {
    System.out.println(add(3, 4));
}
```

| Python | Java |
|---|---|
| Uses `def` to define a function | Uses a return type and method name |
| No explicit return type required | Return type must be declared |
| Parameters do not require declared types | Parameter types must be declared |
| Functions can exist outside classes | Methods must belong to classes |

### 3.2.4 Advantages of Methods

Methods make programs easier to read, reuse, test, and maintain.

Consider a program that needs to calculate the total of several sets of numbers. Instead of writing the same calculation multiple times, we can create one method and call it whenever needed.

For example:

```java
public static int calculateTotal(int a, int b) {
    return a + b;
}

public static void main(String[] args) {
    System.out.println(calculateTotal(10, 20));
    System.out.println(calculateTotal(5, 15));
    System.out.println(calculateTotal(8, 12));
}
```

**Output:**

```text
30
20
20
```

The same method is reused with different arguments.

<img width="815" height="500" alt="Functions help organize and reuse code" src="https://github.com/user-attachments/assets/c3530a5c-c622-4085-bf70-fe1e7e2ed021" />

Methods help organize program logic and avoid repeating code. As programs grow, Java also provides classes and objects to organize related data and behavior together. We will explore this in the following chapters.

---

## 3.3 Integrated Practical Example: Exam Score Calculator

Now let's combine what we have learned about arrays and methods in a practical program.

Suppose a student takes three exams. We want to:

1. Ask the user to enter three exam scores.
2. Store the scores in an array.
3. Calculate the average using a method.
4. Display the average.
5. Determine whether the student passed or failed.

### Complete Java Program

```java
import java.util.Scanner;

public class Week3Demo {

    // Calculate and return the average of the scores
    public static double calculateAverage(double[] scores) {
        double sum = 0;

        for (double score : scores) {
            sum += score;
        }

        return sum / scores.length;
    }

    // Display the student's result
    public static void displayResult(double average) {
        System.out.printf("%nAverage Score: %.2f%n", average);

        if (average >= 70.0) {
            System.out.println("Status: PASS");
        } else {
            System.out.println("Status: FAIL");
        }
    }

    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);

        // Create an array to store three exam scores
        double[] scores = new double[3];

        // Get exam scores from the user
        for (int i = 0; i < scores.length; i++) {
            System.out.print("Enter score for Exam " + (i + 1) + ": ");
            scores[i] = scanner.nextDouble();
        }

        // Call the method to calculate the average
        double average = calculateAverage(scores);

        // Call the method to display the result
        displayResult(average);

        scanner.close();
    }
}
```

### Sample Input

```text
85
72
90
```

### Sample Output

```text
Enter score for Exam 1: 85
Enter score for Exam 2: 72
Enter score for Exam 3: 90

Average Score: 82.33
Status: PASS
```

### Understanding the Program

This example combines several concepts:

| Concept | How It Is Used |
|---|---|
| Array | Stores the three exam scores |
| `Scanner` | Reads scores entered by the user |
| `for` loop | Repeats input for each exam |
| Enhanced `for` loop | Calculates the total score |
| Method with a return value | `calculateAverage()` returns the average |
| `void` method | `displayResult()` displays the result |
| `if-else` | Determines whether the student passed or failed |
| `printf()` | Displays the average to two decimal places |

**Important:** Notice that the `calculateAverage()` method receives the entire array as a parameter. This allows us to reuse the method with different arrays of exam scores.

---

In the next chapters, we will build on these foundations by learning how Java uses classes and objects to organize data and behavior.


 
 
 Week 4: 

This chapter introduces Java methods, . Examples compare Java with Python to help you understand the differences.

## 4. Fixed-Size 1D Arrays

An **array** is a fixed-size container that stores elements of the same data type. Indexes range from `0` to `length - 1`.

### 4.1 Declaring and Initializing Arrays

```java
// Fixed length: elements receive default values
int[] scores = new int[5]; // indexes 0–4

// Array literal
int[] numbers = {10, 20, 30, 40, 50};
```

**Key Point:** An array's size is fixed after creation.

### 4.2 Accessing and Modifying Elements

```java
int[] ages = {18, 20, 22, 25};

System.out.println(ages[0]); // 18

ages[1] = 21;                // Modify element

System.out.println(ages.length); // 4
```

* Indexes start at `0`.
* Use `array[index]` to access or modify an element.
* Use `array.length` to get the number of elements.
* Valid indexes are `0` through `length - 1`.

```java
// ages[4] = 30; // Error: ArrayIndexOutOfBoundsException
```

### 4.3 Iterating Over Arrays

#### Standard `for` Loop

Use when you need the index.

```java
int[] values = {5, 10, 15, 20};

for (int i = 0; i < values.length; i++) {
    System.out.println("Index " + i + ": " + values[i]);
}
```

#### Enhanced `for-each` Loop

Use when you only need each element.

```java
String[] fruits = {"Apple", "Banana", "Cherry"};

for (String fruit : fruits) {
    System.out.println(fruit);
}
```

### 4.4 Array Default Values

When an array is created with `new`, its elements receive default values.

| Type                           | Default    |
| ------------------------------ | ---------- |
| `int`, `long`, `short`, `byte` | `0`        |
| `double`, `float`              | `0.0`      |
| `char`                         | `'\u0000'` |
| `boolean`                      | `false`    |
| Reference types                | `null`     |

```java
int[] numbers = new int[3];

System.out.println(numbers[0]); // 0
```

### 4.5 Common Array Operations

#### Sum

```java
int[] numbers = {10, 20, 30};
int sum = 0;

for (int number : numbers) {
    sum += number;
}

System.out.println(sum); // 60
```

#### Find Maximum

```java
int[] numbers = {10, 45, 20, 30};
int max = numbers[0];

for (int number : numbers) {
    if (number > max) {
        max = number;
    }
}

System.out.println(max); // 45
```

#### Search for a Value

```java
int[] numbers = {10, 20, 30, 40};
int target = 30;
boolean found = false;

for (int number : numbers) {
    if (number == target) {
        found = true;
        break;
    }
}

System.out.println(found); // true
```

## 5. Integrated Practical Code Example

This example combines **arrays, `Scanner`, loops, calculations, `printf()`, and `if-else`**.

```java
import java.util.Scanner;

public class Week2Demo {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);

        double[] scores = new double[3];

        // Input scores
        for (int i = 0; i < scores.length; i++) {
            System.out.print("Enter score for Exam " + (i + 1) + ": ");
            scores[i] = scanner.nextDouble();
        }

        // Calculate average
        double sum = 0;

        for (double score : scores) {
            sum += score;
        }

        double average = sum / scores.length;

        System.out.printf("%nAverage Score: %.2f%n", average);

        // Evaluate result
        if (average >= 70.0) {
            System.out.println("Status: PASS");
        } else {
            System.out.println("Status: FAIL");
        }

        scanner.close();
    }
}
```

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

---


## 3.4 How Java Works Under the Hood

You have learned how to write Java programs using arrays, methods, loops, and conditional statements. But have you ever wondered what happens behind the scenes when you click **Run**?

Java uses both compilation and JVM execution. First, the Java compiler translates the source code into bytecode. Then, the Java Virtual Machine (JVM) executes that bytecode.

Let's take a closer look at how Java works behind the scenes.

### 3.4.1 Java Compilation and Execution

Java follows a two-step execution process:

1. **Compilation:** The Java compiler translates the source code into bytecode.
2. **Execution:** The JVM loads and executes the bytecode.

**Step 1: Write Java Source Code**

Programmers write Java code and save it in a file with the `.java` extension.

For example:

```java
public class HelloWorld {
    public static void main(String[] args) {
        System.out.println("Hello, World!");
    }
}
```

The file is saved as:

```text
HelloWorld.java
```

**Step 2: Compile the Source Code**

The Java compiler (`javac`) translates the source code into bytecode.

Run the following command in the terminal:

```bash
javac HelloWorld.java
```

If compilation is successful, Java generates a file named:

```text
HelloWorld.class
```

This file contains Java bytecode.

**Step 3: Execute the Bytecode**

The Java Virtual Machine (JVM) executes the bytecode.

Run the following command:

```bash
java HelloWorld
```

**Output:**

```text
Hello, World!
```

Notice that we use `java HelloWorld`, not `java HelloWorld.class`.

### 3.4.2 What Is Bytecode?

**Bytecode** is an intermediate form of code generated by the Java compiler.

- It is not the original Java source code.
- It is not native machine code for one specific processor.
- It is designed to be executed by the JVM.

Because Java bytecode can run on different systems that have compatible JVMs, Java supports the idea of **Write Once, Run Anywhere (WORA)**.

### 3.4.3 What Is the JVM?

The **Java Virtual Machine (JVM)** is the runtime environment that executes Java bytecode.

The JVM is responsible for:

- Loading Java class files.
- Verifying bytecode.
- Executing bytecode.
- Managing memory.
- Supporting automatic garbage collection.

The JVM can execute bytecode through interpretation and Just-In-Time (JIT) compilation.

**What is JIT compilation?**

The Just-In-Time compiler converts frequently executed bytecode into native machine code while the program is running. This helps improve performance.

### 3.4.4 JDK, JRE, and JVM

You may have heard the terms JDK, JRE, and JVM when setting up Java. These terms describe different parts of the Java development and execution environment.

| Term | Full Name | Purpose |
|---|---|---|
| JDK | Java Development Kit | Provides tools for developing Java programs, including the compiler (`javac`). |
| JRE | Java Runtime Environment | Provides the runtime components needed to run Java applications. |
| JVM | Java Virtual Machine | Executes Java bytecode. |

**How are they related?**

- The JDK provides the tools needed to develop Java programs.
- The JRE provides the runtime environment.
- The JVM executes the bytecode.

**Remember:** In modern Java distributions, the JRE is not always provided as a separate installation. The JDK includes the components needed to run Java applications.

### 3.4.5 Java vs. Python: How Programs Execute

Java and Python both execute programs, but their execution processes are different.

| Java | Python (CPython) |
|---|---|
| Source code is saved in `.java` files. | Source code is saved in `.py` files. |
| Compiled using `javac`. | Commonly executed using the Python interpreter. |
| Generates `.class` bytecode files. | Commonly generates bytecode internally. |
| Bytecode is executed by the JVM. | Bytecode is executed by the Python virtual machine. |
| Requires a compatible JVM to execute bytecode. | Requires a compatible Python implementation to execute Python programs. |

**Key Takeaway:** Java uses an explicit compilation step to generate bytecode before JVM execution. Python implementations such as CPython generally handle compilation to bytecode as part of running a program.

---

## Module 3 Review

By the end of this module, you should be able to:

- Declare and initialize one-dimensional arrays.
- Access and modify array elements using indexes.
- Explain why Java arrays cannot be printed directly using `System.out.println()`.
- Print array elements using loops and `Arrays.toString()`.
- Use standard and enhanced `for` loops to process arrays.
- Perform common array operations, such as calculating a sum, finding a maximum, and searching for a value.
- Define and call Java methods.
- Explain the difference between methods with return values and `void` methods.
- Identify parameters and arguments.
- Explain how Java source code is compiled into bytecode and executed by the JVM.
- Describe the relationship between the JDK, JRE, and JVM.

---

**Coming Next: Week 4 – Classes and Objects**

In the next module, we will explore how Java uses classes and objects to organize data and behavior into reusable structures.
=======================
