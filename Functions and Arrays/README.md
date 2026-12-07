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
