In this module, you will learn how to use Java operators to perform calculations, work with console input and output, make decisions using conditional statements, and control program execution using loops. You will also learn how to manipulate text using Java's `String` and `Character` classes. Finally, you will explore how Java works under the hood, including compilation, bytecode, and the Java Virtual Machine (JVM).

---


# 3. Operators & Arithmetic Expressions

In this section, you will learn how to perform calculations, compare values, and work with conditions using Java operators. Operators are symbols that perform operations on variables and values. **Operator precedence** determines the order in which operations are evaluated.

---

## 1. Java Operators

Java provides different types of operators to perform calculations, compare values, evaluate conditions, and assign values to variables.

### Operator Reference

nOTE: tHIS IS JUST A REFERENCE TABLE, WE DONT NEED TO MEMORIZE IT.

| **Operator Type** | **Category** | **Operators** | **Example** | **Result** |
|:---|:---|:---|:---|:---|
| **Unary** | Postfix | `x++` `x--` | `x = 5;`<br>`y = x++;` | `y = 5, x = 6` |
| | Prefix | `++x` `--x` `!` | `x = 5;`<br>`y = ++x;` | `y = 6, x = 6` |
| **Arithmetic** | Multiplicative | `*` `/` `%` | `10 * 3`<br>`10 / 3`<br>`10 % 3` | `30`<br>`3`<br>`1` |
| | Additive | `+` `-` | `10 + 3`<br>`10 - 3` | `13`<br>`7` |
| **Shift** | Bit Shift | `<<` `>>` `>>>` | `8 << 1` | `16` |
| **Relational** | Comparison | `<` `>` `<=` `>=` `instanceof` | `10 >= 10` | `true` |
| | Equality | `==` `!=` | `10 == 10`<br>`10 != 5` | `true`<br>`true` |
| **Bitwise** | AND | `&` | `5 & 3` | `1` |
| | Exclusive OR (XOR) | `^` | `5 ^ 3` | `6` |
| | Inclusive OR | `\|` | `5 \| 3` | `7` |
| **Logical** | AND | `&&` | `true && false` | `false` |
| | OR | `\|\|` | `true \|\| false` | `true` |
| | NOT | `!` | `!true` | `false` |
| **Ternary** | Conditional | `? :` | `(10 > 5) ? 10 : 5` | `10` |
| **Assignment** | Simple / Compound | `=` `+=` `-=` `*=` `/=` `%=` | `x = 10;`<br>`x += 5;` | `x = 15` |
| | Bitwise / Shift | `&=` `^=` `\|=` `<<=` `>>=` `>>>=` | `x = 5;`<br>`x <<= 1;` | `x = 10` |


Let's try to run this program:
[Click here](https://pythontutor.com/visualize.html#code=public%20class%20MainClass%20%7B%0A%20%20public%20static%20void%20main%28String%5B%5D%20args%29%20%7B%0A%20%20%20%20x%20%3D%205%3B%0A%20%20%20%20y%20%3D%20x%2B%2B%3B%0A%20%20%20%20%0A%20%20%20%20//%20print%20both%20x%20and%20y%0A%20%20%7D%0A%7D&mode=edit&origin=opt-frontend.js&py=java25)

<details>
<summary>Solution</summary>

[View Java Code Execution](https://pythontutor.com/visualize.html#code=public%20class%20MainClass%20%7B%0A%20%20public%20static%20void%20main%28String%5B%5D%20args%29%20%7B%0A%20%20%20%20int%20x%20%3D%205%3B%0A%20%20%20%20int%20y%3B%20%20%20%20%0A%20%20%20%20y%20%3D%20x%2B%2B%3B%0A%20%20%20%20%0A%20%20%20%20System.out.println%28x%29%3B%0A%20%20%20%20System.out.println%28y%29%3B%0A%20%20%7D%0A%7D&curInstr=0&mode=display&origin=opt-frontend.js&py=java25)

</details>



### Remember
- When both values are integers, `/` performs **integer division**.

| **Example** | **Result** |
| ----------- | ---------- |
| `5 / 2`     | `2`        |
| `5.0 / 2`   | `2.5`      |

- `=` means assignment; `==` means equality comparison.
- `&&` and `||` are logical operators.
- `&` and `|` are bitwise operators (they can also operate on boolean values).
- `++` increments a value by 1; `--` decrements a value by 1.
- Higher-precedence operators are generally evaluated before lower-precedence operators.
- Use parentheses when you want to clearly control or communicate the order of operations.

```java
int result = (10 + 5) * 2;
```

---


## Advanced Math Operations

Java provides a built-in `Math` class with methods for performing advanced mathematical calculations.

### Common Math Methods

| **Method** | **Description** | **Example** | **Result** |
|:---|:---|:---|:---|
| `Math.pow(a, b)` | Returns a raised to the power of b | `Math.pow(2, 3)` | `8.0` |
| `Math.sqrt(a)` | Returns the square root of a | `Math.sqrt(25)` | `5.0` |
| `Math.abs(a)` | Returns the absolute value of a | `Math.abs(-10)` | `10` |
| `Math.ceil(a)` | Rounds up to the nearest integer | `Math.ceil(2.34)` | `3.0` |
| `Math.floor(a)` | Rounds down to the nearest integer | `Math.floor(2.78)` | `2.0` |
| `Math.sin(a)` | Returns the sine of an angle (in radians) | `Math.sin(0)` | `0.0` |
| `Math.max(a, b)` | Returns the larger of two values | `Math.max(10, 20)` | `20` |
| `Math.min(a, b)` | Returns the smaller of two values | `Math.min(10, 20)` | `10` |
| `Math.random()` | Returns a random double from 0.0 (inclusive) to 1.0 (exclusive) | `Math.random()` | Example: `0.75` |

### Example: Using the Math Class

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



# 4. Console Input & Output

<img width="1336" height="924" alt="image" src="https://github.com/user-attachments/assets/ea42662d-a703-4189-8872-242817690b46" />


[Given the Python version, let's convert it to a Java Program](https://pythontutor.com/visualize.html#code=public%20class%20MainClass%20%7B%0A%20%20public%20static%20void%20main%28String%5B%5D%20args%29%20%7B%0A%20%20%20%20%0A%20%20%20%20//%20TODO%3A%20Replace%20these%20Python%20input%20lines%20with%20their%20Java%20equivalents%0A%20%20%20%20name%20%20%3D%20input%28%29%0A%20%20%20%20age%20%3D%20int%28input%28%29%29%0A%20%20%20%20height%20%3D%20float%28input%28%29%29%0A%20%20%20%20%0A%20%20%20%20//%20Display%20the%20user's%20information%0A%20%20%20%20System.out.println%28%22%5CnName%3A%20%22%20%2B%20name%29%3B%0A%20%20%20%20System.out.println%28%22Age%3A%20%22%20%2B%20age%29%3B%0A%20%20%20%20System.out.println%28%22Height%3A%20%22%20%2B%20height%20%2B%20%22%20meters%22%29%3B%0A%20%20%7D%0A%7D&mode=edit&origin=opt-frontend.js&py=java25)
---

## 4.4 Complete Example

```java

import java.util.Scanner; // Import Scanner to read user input

public class MainClass {
    public static void main(String[] args) {

        // Create a Scanner object to read input from the keyboard
        Scanner scan = new Scanner(System.in);

        // Ask the user to enter their name
        System.out.print("Enter your name: ");
        String name = scan.nextLine(); // Read a String

        // Ask the user to enter their age
        System.out.print("Enter your age: ");
        int age = scan.nextInt(); // Read an integer (int)

        // Ask the user to enter their height
        System.out.print("Enter your height (in meters): ");
        double height = scan.nextDouble(); // Read a decimal number (double)

        // Ask if the user is a student
        System.out.print("Are you a student? (true/false): ");
        boolean isStudent = scan.nextBoolean(); // Read true or false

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


## 1. Conditional Statements (Decision Making)

Conditional statements execute different blocks of code based on Boolean expressions (`true` or `false`).

### Conditional Statements: Java vs. Python

| Concept | Python | Java |
|---|---|---|
| `if` | `if score >= 90:` | `if (score >= 90) { }` |
| `else if` | `elif score >= 80:` | `else if (score >= 80) { }` |
| `else` | `else:` | `else { }` |
| Block definition | Indentation | Curly braces `{ }` |
| Condition parentheses | Not required | Required |
| Statement ending | No semicolon | Semicolon `;` |


[Given the Python version, let's convert it to a Java Program](https://pythontutor.com/visualize.html#code=public%20class%20MainClass%20%7B%0A%20%20%20%20public%20static%20void%20main%28String%5B%5D%20args%29%20%7B%0A%20%20%20%20%0A%20%20%20%20score%20%3D%2085%0A%0A%20%20%20%20if%20score%20%3E%3D%2090%3A%0A%20%20%20%20%20%20%20%20print%28%22Grade%3A%20A%22%29%0A%20%20%20%20elif%20score%20%3E%3D%2080%3A%0A%20%20%20%20%20%20%20%20print%28%22Grade%3A%20B%22%29%0A%20%20%20%20elif%20score%20%3E%3D%2070%3A%0A%20%20%20%20%20%20%20%20print%28%22Grade%3A%20C%22%29%0A%20%20%20%20else%3A%0A%20%20%20%20%20%20%20%20print%28%22Grade%3A%20F%22%29%0A%20%20%20%20%20%20%20%20%20%20%0A%20%20%20%7D%0A%7D&mode=edit&origin=opt-frontend.js&py=java25)


<details>
<summary>Solution</summary>

[View Java Code Execution](https://pythontutor.com/visualize.html#code=public%20class%20MainClass%20%7B%0A%20%20%20%20public%20static%20void%20main%28String%5B%5D%20args%29%20%7B%0A%20%20%20%20%0A%20%20%20%20int%20score%20%3D%2085%3B%0A%0A%20%20%20%20if%20%28score%20%3E%3D%2090%29%20%7B%0A%20%20%20%20%20%20%20%20System.out.println%28%22Grade%3A%20A%22%29%3B%0A%20%20%20%20%7D%0A%20%20%20%20else%20if%20%28score%20%3E%3D%2080%29%20%7B%0A%20%20%20%20%20%20%20%20System.out.println%28%22Grade%3A%20B%22%29%3B%0A%20%20%20%20%7D%0A%20%20%20%20else%20if%20%28score%20%3E%3D%2070%29%7B%0A%20%20%20%20%20%20%20%20System.out.println%28%22Grade%3A%20C%22%29%3B%0A%20%20%20%20%7D%0A%20%20%20%20else%7B%0A%20%20%20%20%20%20%20%20System.out.println%28%22Grade%3A%20F%22%29%3B%0A%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20%0A%20%20%20%7D%0A%7D&curInstr=0&mode=display&origin=opt-frontend.js&py=java25)

</details>

---

## 2. Loops and Control Statements

Loops execute a block of code repeatedly while a condition is satisfied or for a specified number of iterations.

### 2.1 `while` Loop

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

### 2.2 `do-while` Loop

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

### 2.3 `for` Loop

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

* **Initialization:** Runs once at the beginning.
* **Condition:** Checked before each iteration.
* **Update:** Runs after each iteration.

### 2.4 Nested `for` Loops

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

### 2.5 `break` Statement

The `break` statement immediately terminates the innermost loop.

**Example:**

```java
for (int i = 0; i < 10; i++) {
    if (i == 5) {
        break;
    }
    System.out.print(i + " ");
}
```

**Output:**

```text
0 1 2 3 4
```

### 2.6 `continue` Statement

The `continue` statement skips the remaining code in the current iteration and proceeds to the next iteration.

**Example:**

```java
for (int i = 0; i < 5; i++) {
    if (i == 2) {
        continue;
    }
    System.out.print(i + " ");
}
```

**Output:**

```text
0 1 3 4
```

### 2.7 Summary

| Statement    | Purpose                                              |
| ------------ | ---------------------------------------------------- |
| `while`      | Repeats while a condition is `true`.                 |
| `do-while`   | Executes at least once, then checks the condition.   |
| `for`        | Repeats using initialization, condition, and update. |
| Nested loops | Places one loop inside another.                      |
| `break`      | Terminates the innermost loop.                       |
| `continue`   | Skips the current iteration.                         |
---

## 3. Java Strings & Text Processing

A **`String`** is an object that represents a sequence of characters. String literals are enclosed in double quotes (`" "`).

## 3.1 `char` vs. `String`

* **`char`**: Stores a single character using single quotes (`' '`).
* **`String`**: Represents a sequence of characters using double quotes (`" "`).

```java
char grade = 'A';
String courseName = "CS 1336";
```

### String Indexing

String indexes start at `0`.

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

---

## 3.2 String Concatenation

The `+` operator can be used to combine strings.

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

---

## 3.3 Essential String Methods

| **Method**              | **Return Type** | **Description**                                                       |
| ----------------------- | --------------- | --------------------------------------------------------------------- |
| `length()`              | `int`           | Returns the number of characters.                                     |
| `charAt(index)`         | `char`          | Returns the character at a zero-based index.                          |
| `substring(start, end)` | `String`        | Extracts characters from `start` to `end - 1`.                        |
| `toLowerCase()`         | `String`        | Converts to lowercase.                                                |
| `toUpperCase()`         | `String`        | Converts to uppercase.                                                |
| `trim()`                | `String`        | Removes leading and trailing whitespace.                              |
| `contains(str)`         | `boolean`       | Checks whether the string contains the specified text.                |
| `indexOf(str)`          | `int`           | Returns the index of the first occurrence; returns `-1` if not found. |
| `startsWith(str)`       | `boolean`       | Checks whether the string starts with the specified text.             |
| `endsWith(str)`         | `boolean`       | Checks whether the string ends with the specified text.               |
| `replace(old, new)`     | `String`        | Replaces occurrences of text.                                         |
| `toCharArray()`         | `char[]`        | Converts the string into a character array.                           |
| `isEmpty()`             | `boolean`       | Checks whether the string has zero characters.                        |
| `isBlank()`             | `boolean`       | Checks whether the string is empty or contains only whitespace.       |

**Example:**

```java
String text = "Hello Java";

System.out.println(text.length());                  // 10
System.out.println(text.charAt(0));                 // H
System.out.println(text.substring(0, 5));           // Hello
System.out.println(text.toUpperCase());             // HELLO JAVA
System.out.println(text.toLowerCase());             // hello java
System.out.println("  Hello  ".trim());             // Hello
System.out.println(text.contains("Java"));          // true
System.out.println(text.indexOf("Java"));           // 6
System.out.println(text.startsWith("Hello"));       // true
System.out.println(text.endsWith("Java"));          // true
System.out.println(text.replace("Java", "World"));  // Hello World
System.out.println(text.isEmpty());                 // false
```

---

## 3.4 String Equality: `.equals()` vs. `==`

Use `.equals()` to compare String contents. The `==` operator compares object references.

```java
String str1 = new String("Hello");
String str2 = new String("Hello");

System.out.println(str1 == str2);                   // false
System.out.println(str1.equals(str2));              // true
System.out.println(str1.equalsIgnoreCase("hello")); // true
```

* **`==`**: Checks whether references point to the same object.
* **`.equals()`**: Compares String contents, including case.
* **`.equalsIgnoreCase()`**: Compares String contents without considering case.

---

## 3.5 String Immutability

Strings are **immutable**, meaning their contents cannot be changed after creation. String methods return new strings rather than modifying the original.

```java
String text = "hello";

text.toUpperCase();

System.out.println(text); // hello

text = text.toUpperCase();

System.out.println(text); // HELLO
```

---

## 3.6 Character Operations

Java's `Character` class provides methods to check and convert individual characters.

| **Method**                  | **Description**                          | **Example**                  | **Result** |
| --------------------------- | ---------------------------------------- | ---------------------------- | ---------- |
| `Character.isLetter(ch)`    | Checks whether a character is a letter.  | `Character.isLetter('t')`    | `true`     |
| `Character.isDigit(ch)`     | Checks whether a character is a digit.   | `Character.isDigit('5')`     | `true`     |
| `Character.isUpperCase(ch)` | Checks whether a character is uppercase. | `Character.isUpperCase('T')` | `true`     |
| `Character.isLowerCase(ch)` | Checks whether a character is lowercase. | `Character.isLowerCase('t')` | `true`     |
| `Character.toUpperCase(ch)` | Converts to uppercase.                   | `Character.toUpperCase('t')` | `'T'`      |
| `Character.toLowerCase(ch)` | Converts to lowercase.                   | `Character.toLowerCase('T')` | `'t'`      |

**Example:**

```java
String str = "cit";

char firstChar = str.charAt(0);
char[] chars = str.toCharArray();

boolean isLetter = Character.isLetter('t'); // true
boolean isDigit = Character.isDigit('5');   // true

char upper = Character.toUpperCase('t');    // 'T'
char lower = Character.toLowerCase('T');    // 't'
```

### Comparing Characters

Characters can be compared using `==`, `<`, and `>` based on their Unicode values.

```java
char ch1 = 's';
char ch2 = 't';

System.out.println(ch1 == ch2); // false
System.out.println(ch1 < ch2);  // true
System.out.println(ch1 > ch2);  // false
```

## Key Point

Use **`char`** for individual characters, **`String`** for text, and the **`Character`** class for character checks and conversions.

---


## 1.3 Compiler Theory: How Java Works Under the Hood

Java uses a two-step execution model: **compilation** and **JVM execution**.

```text
+--------------------+       javac       +--------------------+       JVM       +----------------------+
|   Java Source Code |  -------------->  |    Java Bytecode   |  ------------> | Native Machine Code |
|   HelloWorld.java  |    Compilation    |   HelloWorld.class |    Execution    |     Hardware / OS    |
+--------------------+                   +--------------------+                 +----------------------+
```

1. **Compilation:** `javac` converts `.java` source code into `.class` bytecode.
2. **Execution:** The JVM executes the bytecode and may use **JIT compilation** to convert frequently executed code into native machine code.
3. **Portability:** The same bytecode can run on different operating systems with a compatible JVM.
4. **Error Detection:** The compiler catches many errors before the program runs.

---
