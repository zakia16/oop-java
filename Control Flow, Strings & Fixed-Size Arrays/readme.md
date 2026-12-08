In this module, you will learn to control program execution using conditional statements and loops, manipulate text with Java's `String` class, and store data using one-dimensional arrays.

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


## 1.4 Transitioning from Python to Java

| **Concept**                 | **Python**                     | **Java**                                                                                              |
| --------------------------- | ------------------------------ | ----------------------------------------------------------------------------------------------------- |
| **Typing**                  | Dynamic                        | Static                                                                                                |
| **Print Output**            | `print("Hello")`               | `System.out.println("Hello");`<br>`System.out.print("Hello");` // prints without moving to a new line |
| **Input / Console Reading** | `name = input("Enter name: ")` | `Scanner scanner = new Scanner(System.in);`<br>`String name = scanner.nextLine();`                    |
| **Code Blocks**             | Indentation                    | `{ }` curly braces                                                                                    |
| **Statement Ending**        | New line                       | Semicolon `;` required                                                                                |
| **Comments**                | `# Comment`                    | `// Comment`<br>`/* Block comment */`                                                                 |
| **Documentation**           | `"""Docstring"""`              | `/** JavaDoc */`                                                                                      |
| **Characters**              | `"a"` (String)                 | `'a'` (`char`)                                                                                        |
| **Strings**                 | `"a"` (String)                 | `"a"` (`String`)                                                                                      |
| **Boolean**                 | `True` / `False`               | `true` / `false`                                                                                      |
---



# 3. Operators & Arithmetic Expressions

In this section, you will learn how to perform calculations, compare values, and work with conditions using Java operators. Operators are symbols that perform operations on variables and values. **Operator precedence** determines the order in which operations are evaluated.

---

## 1. Operator Overview

| Operator Type | Category | Operators | Example | Result |
|:---|:---|:---|:---|:---|
| **Unary** | Postfix | `x++` `x--` | `x = 5; y = x++` | `y = 5, x = 6` |
| | Prefix | `++x` `--x` `+x` `-x` `~` `!` | `x = 5; y = ++x` | `y = 6, x = 6` |
| **Arithmetic** | Multiplicative | `*` `/` `%` | `10 * 3`, `10 / 3`, `10 % 3` | `30`, `3`, `1` |
| | Additive | `+` `-` | `10 + 3`, `10 - 3` | `13`, `7` |
| **Shift** | Shift | `<<` `>>` `>>>` | `8 << 1` | `16` |
| **Relational** | Comparison | `<` `>` `<=` `>=` `instanceof` | `10 >= 10` | `true` |
| | Equality | `==` `!=` | `10 == 10`, `10 != 5` | `true`, `true` |
| **Bitwise** | AND | `&` | `5 & 3` | `1` |
| | Exclusive OR | `^` | `5 ^ 3` | `6` |
| | Inclusive OR | `\|` | `5 \| 3` | `7` |
| **Logical** | AND | `&&` | `true && false` | `false` |
| | OR | `\|\|` | `true \|\| false` | `true` |
| | NOT | `!` | `!true` | `false` |
| **Ternary** | Conditional | `? :` | `(10 > 5) ? 10 : 5` | `10` |
| **Assignment** | Assignment | `=` `+=` `-=` `*=` `/=` `%=` | `x = 10; x += 5` | `15` |
| | Bitwise / Shift | `&=` `^=` `\|=` `<<=` `>>=` `>>>=` | `x = 5; x <<= 1` | `10` |

**Notes:**
- When both values are integers, `/` performs **integer division**.

| **Example** | **Result** |
| ----------- | ---------- |
| `5 / 2`     | `2`        |
| `5.0 / 2`   | `2.5`      |

- `=` assigns a value; `==` compares values.
- `++x` increments before using the value; `x++` increments after using it.
```java
int x = 5;

x++;
System.out.println(x); // 6

x--;
System.out.println(x); // 5
```

- Higher-precedence operators are generally evaluated before lower-precedence operators.

- Use parentheses when you want to clearly control or communicate the order of operations.

```java
int result = (10 + 5) * 2;
```

---


# 4. Console Input & Output

## 4.1 Reading Console Input with `Scanner`

Java uses the **`Scanner`** class to read keyboard input.

### 4.1.1 Import `Scanner`

```java
import java.util.Scanner;
```

`Scanner` is part of the `java.util` package.

### 4.1.2 Create a `Scanner` Object

```java
Scanner scan = new Scanner(System.in);
```

* **`Scanner`** — Class/type
* **`scan`** — Variable name
* **`new Scanner()`** — Creates a `Scanner` object
* **`System.in`** — Reads keyboard input

### 4.1.3 Common Reading Methods

| **Task**    | **Example**                       | **Description**         |
| ----------- | --------------------------------- | ----------------------- |
| Integer     | `int n = scan.nextInt();`         | Reads an `int`          |
| Double      | `double n = scan.nextDouble();`   | Reads a `double`        |
| Single Word | `String s = scan.next();`         | Reads one word          |
| Entire Line | `String s = scan.nextLine();`     | Reads a full line       |
| Boolean     | `boolean b = scan.nextBoolean();` | Reads `true` or `false` |


### 4.1.5 `next()` vs. `nextLine()`

| **Method**   | **Input**    | **Result**     |
| ------------ | ------------ | -------------- |
| `next()`     | `John Smith` | `"John"`       |
| `nextLine()` | `John Smith` | `"John Smith"` |

> **Remember:** `next()` reads one word; `nextLine()` reads the entire line.

## 4.2 Console Output

Java uses System.out to display output in the console.

### 4.2.1 Console Output Methods

Java provides several methods for displaying output in the console:

```java
System.out.print("Hello");
System.out.println("Hello");
System.out.printf("Age: %d", age);
```
System.out.print() — Prints text without moving to a new line.  
System.out.println() — Prints text and moves to a new line.   
System.out.printf() — Prints formatted output.  

## 4.2.2 Escape Sequences
| **Sequence** | **Meaning**  |
| ------------ | ------------ |
| `\n`         | New line     |
| `\t`         | Tab          |
| `\"`         | Double quote |
| `\\`         | Backslash    |

## 4.3 Closing the Scanner

```java
scan.close();
```

> Closing `Scanner` also closes `System.in`.

---

## 4.4 Complete Example

```java
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {
        Scanner scan = new Scanner(System.in);

        System.out.print("Enter your name: ");
        String name = scan.nextLine();

        System.out.print("Enter your age: ");
        int age = scan.nextInt();

        System.out.printf("%nName: %s%n", name);
        System.out.printf("Age: %d%n", age);

        scan.close();
    }
}
```

---


## 1. Conditional Statements (Decision Making)

Conditional statements execute different blocks of code based on Boolean expressions (`true` or `false`).

### 1.1 The `if`, `else if`, and `else` Ladder

Evaluates conditions in order and executes the first matching block.

**Java Example:**

```java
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
```

**Output:**

```text
Grade: B
```

**Key Points:**

* `if`: Checks the first condition.
* `else if`: Checks additional conditions.
* `else`: Executes if all previous conditions are false.

### 1.2 Switch Statements and Expressions

Java supports traditional `switch` statements and modern arrow syntax (`->`).

**Traditional `switch`:**

```java
int day = 3;

switch (day) {
    case 1:
        System.out.println("Monday");
        break;
    case 2:
        System.out.println("Tuesday");
        break;
    case 3:
        System.out.println("Wednesday");
        break;
    default:
        System.out.println("Invalid day");
}
```

**Modern `switch` Expression (Java 14+):**

```java
int day = 3;

String dayName = switch (day) {
    case 1 -> "Monday";
    case 2 -> "Tuesday";
    case 3 -> "Wednesday";
    default -> "Invalid day";
};

System.out.println(dayName);
```

**Key Points:**

* `case` defines possible matching values.
* `break` prevents fall-through in traditional `switch` statements.
* `default` handles unmatched values.
* Arrow syntax (`->`) eliminates fall-through and does not require `break`.
* Switch expressions return values that can be assigned to variables.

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
