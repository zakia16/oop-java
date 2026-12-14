# Module 2: Java Basics – Operators, I/O, Control Flow, and Strings

In this module, you will learn how to use Java operators to perform calculations, work with console input and output, make decisions using conditional statements, and control program execution using loops. You will also learn how to manipulate text using Java's `String` and `Character` classes.

---

# 1. Operators and Arithmetic Expressions

Operators are symbols that perform operations on variables and values. Java provides different types of operators for calculations, comparisons, logical operations, and assignments.

## 1.1 Java Operators

**Operator Reference**

*Note: This table is for reference. You do not need to memorize every operator.*

| Operator Type | Category          | Operators                               | Example                          | Result             |
| ------------- | ----------------- | --------------------------------------- | -------------------------------- | ------------------ |
| Unary         | Postfix           | `x++`, `x--`                            | `x = 5;`<br>`y = x++;`           | `y = 5, x = 6`     |
| Unary         | Prefix            | `++x`, `--x`, `!`                       | `x = 5;`<br>`y = ++x;`           | `y = 6, x = 6`     |
| Arithmetic    | Multiplicative    | `*`, `/`, `%`                           | `10 * 3`<br>`10 / 3`<br>`10 % 3` | `30`<br>`3`<br>`1` |
| Arithmetic    | Additive          | `+`, `-`                                | `10 + 3`<br>`10 - 3`             | `13`<br>`7`        |
| Shift         | Bit Shift         | `<<`, `>>`, `>>>`                       | `8 << 1`                         | `16`               |
| Relational    | Comparison        | `<`, `>`, `<=`, `>=`, `instanceof`      | `10 >= 10`                       | `true`             |
| Equality      | Equality          | `==`, `!=`                              | `10 == 10`<br>`10 != 5`          | `true`<br>`true`   |
| Bitwise       | AND               | `&`                                     | `5 & 3`                          | `1`                |
| Bitwise       | XOR               | `^`                                     | `5 ^ 3`                          | `6`                |
| Bitwise       | OR                | `\|`                                    | `5 \| 3`                         | `7`                |
| Logical       | AND               | `&&`                                    | `true && false`                  | `false`            |
| Logical       | OR                | `\|\|`                                  | `true \|\| false`                | `true`             |
| Logical       | NOT               | `!`                                     | `!true`                          | `false`            |
| Ternary       | Conditional       | `? :`                                   | `(10 > 5) ? 10 : 5`              | `10`               |
| Assignment    | Simple / Compound | `=`, `+=`, `-=`, `*=`, `/=`, `%=`       | `x = 10;`<br>`x += 5;`           | `x = 15`           |
| Assignment    | Bitwise / Shift   | `&=`, `^=`, `\|=`, `<<=`, `>>=`, `>>>=` | `x = 5;`<br>`x <<= 1;`           | `x = 10`           |

### Practice: Understanding Increment Operators

Let's try to run this program:

[Click here to open the Java code in Python Tutor](https://pythontutor.com/visualize.html#code=public%20class%20MainClass%20%7B%0A%20%20public%20static%20void%20main%28String%5B%5D%20args%29%20%7B%0A%20%20%20%20int%20x%20%3D%205%3B%0A%20%20%20%20int%20y%20%3D%20x%2B%2B%3B%0A%20%20%20%20%0A%20%20%20%20System.out.println%28x%29%3B%0A%20%20%20%20System.out.println%28y%29%3B%0A%20%20%7D%0A%7D&mode=edit&origin=opt-frontend.js&py=java25)

<details>
<summary>Show Solution</summary>

```java
public class MainClass {
    public static void main(String[] args) {
        int x = 5;
        int y;

        y = x++;

        System.out.println(x);
        System.out.println(y);
    }
}
```

</details>

### 1.2 Important Concepts to Remember

- When both values are integers, `/` performs integer division.

| Example   | Result |
| --------- | ------ |
| `5 / 2`   | `2`    |
| `5.0 / 2` | `2.5`  |

- `=` means assignment; `==` means equality comparison.
- `&&` and `||` are logical operators.
- `&` and `|` are bitwise operators (they can also operate on Boolean values).
- `++` increments a value by 1; `--` decrements a value by 1.
- Higher-precedence operators are generally evaluated before lower-precedence operators.
- Use parentheses when you want to control the order of operations.

**Example:**

```java
int result = (10 + 5) * 2;
System.out.println(result); // 30
```

### 1.3 Advanced Math Operations

Java provides a built-in `Math` class with methods for performing advanced mathematical calculations.

**Common Math Methods**

| Method           | Description                                                     | Example            | Result          |
| ---------------- | --------------------------------------------------------------- | ------------------ | --------------- |
| `Math.pow(a, b)` | Returns a raised to the power of b                              | `Math.pow(2, 3)`   | `8.0`           |
| `Math.sqrt(a)`   | Returns the square root of a                                    | `Math.sqrt(25)`    | `5.0`           |
| `Math.abs(a)`    | Returns the absolute value of a                                 | `Math.abs(-10)`    | `10`            |
| `Math.ceil(a)`   | Rounds up to the nearest integer                                | `Math.ceil(2.34)`  | `3.0`           |
| `Math.floor(a)`  | Rounds down to the nearest integer                              | `Math.floor(2.78)` | `2.0`           |
| `Math.sin(a)`    | Returns the sine of an angle (in radians)                       | `Math.sin(0)`      | `0.0`           |
| `Math.max(a, b)` | Returns the larger of two values                                | `Math.max(10, 20)` | `20`            |
| `Math.min(a, b)` | Returns the smaller of two values                               | `Math.min(10, 20)` | `10`            |
| `Math.random()`  | Returns a random double from 0.0 (inclusive) to 1.0 (exclusive) | `Math.random()`    | Example: `0.75` |

**Example: Using the Math Class**

```java
public class App {
    public static void main(String[] args) {

        double test1 = Math.pow(2.0, 10.0);
        double test2 = Math.ceil(2.34);
        double test3 = Math.random();

        System.out.println(test1);
        System.out.println(test2);
        System.out.println(test3);
    }
}
```

**Output (example):**

```text
1024.0
3.0
0.899569518413329
```

---

# 2. Console Input and Output

Java uses `System.out` to display information and the `Scanner` class to read input from the keyboard.

<img width="1336" height="924" alt="image" src="https://github.com/user-attachments/assets/ea42662d-a703-4189-8872-242817690b46" />


## 2.3 Python-to-Java Practice

Given the Python version, let's convert it into a Java program.
[Click here to Begin](https://pythontutor.com/visualize.html#code=public%20class%20MainClass%20%7B%0A%20%20public%20static%20void%20main%28String%5B%5D%20args%29%20%7B%0A%20%20%20%20%0A%20%20%20%20//%20TODO%3A%20Replace%20these%20Python%20input%20lines%20with%20their%20Java%20equivalents%0A%20%20%20%20name%20%20%3D%20input%28%29%0A%20%20%20%20age%20%3D%20int%28input%28%29%29%0A%20%20%20%20height%20%3D%20float%28input%28%29%29%0A%20%20%20%20%0A%20%20%20%20//%20Display%20the%20user's%20information%0A%20%20%20%20System.out.println%28%22%5CnName%3A%20%22%20%2B%20name%29%3B%0A%20%20%20%20System.out.println%28%22Age%3A%20%22%20%2B%20age%29%3B%0A%20%20%20%20System.out.println%28%22Height%3A%20%22%20%2B%20height%20%2B%20%22%20meters%22%29%3B%0A%20%20%7D%0A%7D&mode=edit&origin=opt-frontend.js&py=java25)


## 2.4 Complete Example

```java
import java.util.Scanner; // Import Scanner to read user input

public class MainClass {
    public static void main(String[] args) {

        // Create a Scanner object to read input from the keyboard
        Scanner scan = new Scanner(System.in);

        // Ask the user to enter their name
        System.out.print("Enter your name: ");
        String name = scan.nextLine();

        // Ask the user to enter their age
        System.out.print("Enter your age: ");
        int age = scan.nextInt();

        // Ask the user to enter their height
        System.out.print("Enter your height (in meters): ");
        double height = scan.nextDouble();

        // Ask if the user is a student
        System.out.print("Are you a student? (true/false): ");
        boolean isStudent = scan.nextBoolean();

        // Display the user's information
        System.out.println("\nName: " + name);
        System.out.println("Age: " + age);
        System.out.println("Height: " + height + " meters");
        System.out.println("Student: " + isStudent);

        // Close the Scanner
        scan.close();
    }
}
```

---

# 3. Conditional Statements (Decision Making)

Conditional statements execute different blocks of code based on Boolean expressions (`true` or `false`).

## 3.1 Conditional Statements: Java vs. Python

| Concept               | Python              | Java                        |
| --------------------- | ------------------- | --------------------------- |
| `if`                  | `if score >= 90:`   | `if (score >= 90) { }`      |
| `else if`             | `elif score >= 80:` | `else if (score >= 80) { }` |
| `else`                | `else:`             | `else { }`                  |
| Block definition      | Indentation         | Curly braces `{ }`          |
| Condition parentheses | Not required        | Required                    |
| Statement ending      | No semicolon        | Semicolon `;`               |

## 3.2 Python-to-Java Practice

Given the Python version, let's convert it into a Java program.
[Click here to Begin](https://pythontutor.com/visualize.html#code=public%20class%20MainClass%20%7B%0A%20%20%20%20public%20static%20void%20main%28String%5B%5D%20args%29%20%7B%0A%20%20%20%20%20%20%0A%20%20%20%20//%20TODO%3A%20Replace%20these%20Python%20code%20with%20their%20Java%20equivalents%0A%20%20%20%20score%20%3D%2085%0A%0A%20%20%20%20if%20score%20%3E%3D%2090%3A%0A%20%20%20%20%20%20%20%20print%28%22Grade%3A%20A%22%29%0A%20%20%20%20elif%20score%20%3E%3D%2080%3A%0A%20%20%20%20%20%20%20%20print%28%22Grade%3A%20B%22%29%0A%20%20%20%20elif%20score%20%3E%3D%2070%3A%0A%20%20%20%20%20%20%20%20print%28%22Grade%3A%20C%22%29%0A%20%20%20%20else%3A%0A%20%20%20%20%20%20%20%20print%28%22Grade%3A%20F%22%29%0A%20%20%20%20%20%20%20%20%20%20%0A%20%20%20%7D%0A%7D&mode=edit&origin=opt-frontend.js&py=java25)

<details> <summary>Show Solution</summary>

```java
public class MainClass {
    public static void main(String[] args) {

        int score = 85;

        if (score >= 90) {
            System.out.println("Grade: A");
        } else if (score >= 80) {
            System.out.println("Grade: B");
        } else if (score >= 70) {
            System.out.println("Grade: C");
        } else {
            System.out.println("Grade: F");
        }
    }
}
```

**Output:**

```text
Grade: B
```

</details>

---

# 4. Loops and Control Statements

Loops execute a block of code repeatedly while a condition is satisfied or for a specified number of iterations.

## 4.1 Loops and Control Statements: Java vs. Python

| Concept          | Python                      | Java                              |
| ---------------- | --------------------------- | --------------------------------- |
| `while`          | `while condition:`          | `while (condition) { }`           |
| `do-while`       | No built-in equivalent      | `do { } while (condition);`       |
| `for`            | `for i in range(5):`        | `for (int i = 0; i < 5; i++) { }` |
| Nested loops     | Supported using indentation | Supported using `{ }`             |
| `break`          | `break`                     | `break;`                          |
| `continue`       | `continue`                  | `continue;`                       |
| Block definition | Indentation                 | Curly braces `{ }`                |
| Statement ending | No semicolon                | Semicolon `;`                     |

## 4.2 `while` Loop

Executes repeatedly **while the condition is `true`**. Useful when the number of iterations is unknown.

**Syntax:**

```java
while (condition) {
    // Code to execute
}
```

**Example:**

```java
int i = 1;

while (i <= 5) {
    System.out.println(i);
    i++;
}
```

**Key Point:** Update the loop variable to avoid an infinite loop.

## 4.3 `do-while` Loop

Executes the code block **at least once** before checking the condition.

**Syntax:**

```java
do {
    // Code to execute
} while (condition);
```

**Example:**

```java
int n = 6;

do {
    System.out.println(n);
    n++;
} while (n < 10);
```

**Key Point:** The condition is checked after each iteration. Notice the semicolon (`;`) after `while (condition)`.

## 4.4 `for` Loop

Repeats a block of code using initialization, a condition, and an update expression.

**Syntax:**

```java
for (initialization; condition; update) {
    // Code to execute
}
```

**Example:**

```java
for (int i = 1; i <= 10; i++) {
    System.out.println("9 x " + i + " = " + (9 * i));
}
```

**Key Points:**

- **Initialization:** Runs once at the beginning.
- **Condition:** Checked before each iteration.
- **Update:** Runs after each iteration.

## 4.5 Nested `for` Loops

A nested loop is a loop inside another loop. The inner loop completes each iteration before the outer loop advances.

**Example:**

```java
for (int i = 1; i <= 5; i++) {
    for (int j = 1; j <= i; j++) {
        System.out.print("*");
    }
    System.out.println();
}
```

**Output:**

```text
*
**
***
****
*****
```

**Key Point:** Nested loops are useful for patterns, tables, and multidimensional arrays.


<iframe width="800" height="500" frameborder="0" src="https://pythontutor.com/iframe-embed.html#code=public%20class%20MainClass%20%7B%0A%20%20%20%20public%20static%20void%20main%28String%5B%5D%20args%29%20%7B%0A%0A%20%20%20%20%20%20%20%20//%20while%20loop%0A%20%20%20%20%20%20%20%20int%20i%20%3D%201%3B%0A%0A%20%20%20%20%20%20%20%20while%20%28i%20%3C%3D%205%29%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20System.out.println%28i%29%3B%0A%20%20%20%20%20%20%20%20%20%20%20%20i%20%2B%3D%201%3B%0A%20%20%20%20%20%20%20%20%7D%0A%0A%20%20%20%20%20%20%20%20//%20for%20loop%0A%20%20%20%20%20%20%20%20for%20%28i%20%3D%201%3B%20i%20%3C%3D%205%3B%20i%2B%2B%29%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20System.out.println%28i%29%3B%0A%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%7D%0A%7D&codeDivHeight=400&codeDivWidth=350&curInstr=39&origin=opt-frontend.js&py=java25"> </iframe>

---

# 5. Java Strings and Text Processing

A **`String`** is an object that represents a sequence of characters. String literals are enclosed in double quotes (`" "`).

## 5.1 `char` vs. `String`

- **`char`**: Stores a single character using single quotes (`' '`).
- **`String`**: Represents a sequence of characters using double quotes (`" "`).

**Example:**

```java
char grade = 'A';
String courseName = "CS 1336";
```

## 5.2 String Indexing

String indexes start at `0`.

**Example:**

```java
String text = "Java";

System.out.println(text.charAt(0)); // J
System.out.println(text.charAt(3)); // a
```

For `"Java"`:

```text
 J   a   v   a
 0   1   2   3
```

## 5.3 String Concatenation

The `+` operator can be used to combine strings.

**Example:**

```java
String firstName = "John";
String lastName = "Smith";

String fullName = firstName + " " + lastName;

System.out.println(fullName); // John Smith
```

Strings can also be combined with other data types:

```java
int age = 20;

System.out.println("Age: " + age); // Age: 20
```
