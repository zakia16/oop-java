# Module 2: Java Basics – Operators, Control Flow, and Strings

In this module, you will learn how to use Java operators to perform calculations, work with console input and output, make decisions using conditional statements, and control program execution using loops. You will also learn how to manipulate text using Java's `String` and `Character` classes. Finally, you will explore how Java works under the hood, including compilation, bytecode, and the Java Virtual Machine (JVM).

---

## 1. Operators and Arithmetic Expressions

Operators are symbols that perform operations on variables and values. Java provides different types of operators for calculations, comparisons, logical operations, and assignments.

### 1.1 Java Operators

**Operator Reference**

*Note: This table is a reference. You do not need to memorize every operator.*

| Operator Type | Category | Operators | Example | Result |
|---|---|---|---|---|
| Unary | Postfix | `x++`, `x--` | `x = 5; y = x++;` | `y = 5`, `x = 6` |
| Unary | Prefix | `++x`, `--x`, `!` | `x = 5; y = ++x;` | `y = 6`, `x = 6` |
| Arithmetic | Multiplicative | `*`, `/`, `%` | `10 % 3` | `1` |
| Arithmetic | Additive | `+`, `-` | `10 + 3` | `13` |
| Shift | Bit shift | `<<`, `>>`, `>>>` | `8 << 1` | `16` |
| Relational | Comparison | `<`, `>`, `<=`, `>=`, `instanceof` | `10 >= 10` | `true` |
| Equality | Equality | `==`, `!=` | `10 == 10` | `true` |
| Bitwise | AND | `&` | `5 & 3` | `1` |
| Bitwise | XOR | `^` | `5 ^ 3` | `6` |
| Bitwise | OR | `\|` | `5 \| 3` | `7` |
| Logical | AND | `&&` | `true && false` | `false` |
| Logical | OR | `\|\|` | `true \|\| false` | `true` |
| Logical | NOT | `!` | `!true` | `false` |
| Ternary | Conditional | `? :` | `(10 > 5) ? 10 : 5` | `10` |
| Assignment | Simple/Compound | `=`, `+=`, `-=`, `*=`, `/=`, `%=` | `x = 10; x += 5;` | `x = 15` |
| Bitwise/Shift Assignment | Compound | `&=`, `^=`, `\|=`, `<<=`, `>>=`, `>>>=` | `x = 5; x <<= 1;` | `x = 10` |

### 1.2 Important Concepts to Remember

- When both operands are integers, `/` performs integer division.
  
  | Expression | Result |
  |---|---|
  | `5 / 2` | `2` |
  | `5.0 / 2` | `2.5` |

- `=` means assignment; `==` checks equality.
- `&&` and `||` are logical operators.
- `&` and `|` are bitwise operators. They can also operate on Boolean values.
- `++` increments a value by 1; `--` decrements a value by 1.
- Operator precedence determines the order in which expressions are evaluated.
- Use parentheses to control the order of operations.

**Example:**

```java
int result = (10 + 5) * 2;
System.out.println(result); // 30
```

### 1.3 Advanced Math Operations

Java provides a built-in `Math` class with methods for advanced mathematical calculations.

**Common Math Methods**

| Method | Description | Example | Result |
|---|---|---|---|
| `Math.pow(a, b)` | Raises a to the power of b | `Math.pow(2, 3)` | `8.0` |
| `Math.sqrt(a)` | Returns the square root | `Math.sqrt(25)` | `5.0` |
| `Math.abs(a)` | Returns the absolute value | `Math.abs(-10)` | `10` |
| `Math.ceil(a)` | Rounds up | `Math.ceil(2.34)` | `3.0` |
| `Math.floor(a)` | Rounds down | `Math.floor(2.78)` | `2.0` |
| `Math.sin(a)` | Returns the sine (radians) | `Math.sin(0)` | `0.0` |
| `Math.max(a, b)` | Returns the larger value | `Math.max(10, 20)` | `20` |
| `Math.min(a, b)` | Returns the smaller value | `Math.min(10, 20)` | `10` |
| `Math.random()` | Returns a random double from 0.0 (inclusive) to 1.0 (exclusive) | `Math.random()` | Example: `0.75` |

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

*Note: `Math.random()` produces a different value each time the program runs.*

---

## 2. Console Input and Output

Java uses `System.out` to display information and the `Scanner` class to read input from the keyboard.

### 2.1 Reading User Input with Scanner

To use `Scanner`, import it first:

```java
import java.util.Scanner;
```

**Steps:**

1. Import the `Scanner` class.
2. Create a `Scanner` object.
3. Use the appropriate method to read input.
4. Close the Scanner when it is no longer needed.

### 2.2 Common Scanner Methods

| Method | Purpose | Example |
|---|---|---|
| `next()` | Reads one word | `scan.next()` |
| `nextLine()` | Reads an entire line | `scan.nextLine()` |
| `nextInt()` | Reads an integer | `scan.nextInt()` |
| `nextDouble()` | Reads a decimal number | `scan.nextDouble()` |
| `nextFloat()` | Reads a float | `scan.nextFloat()` |
| `nextBoolean()` | Reads `true` or `false` | `scan.nextBoolean()` |

**Important Difference:**

- `next()` reads input until a space or line break.
- `nextLine()` reads the entire line, including spaces.

### 2.3 Complete Example

```java
import java.util.Scanner;

public class MainClass {
    public static void main(String[] args) {

        // Create a Scanner object
        Scanner scan = new Scanner(System.in);

        // Read a name
        System.out.print("Enter your name: ");
        String name = scan.nextLine();

        // Read an age
        System.out.print("Enter your age: ");
        int age = scan.nextInt();

        // Read a height
        System.out.print("Enter your height (in meters): ");
        double height = scan.nextDouble();

        // Read a Boolean value
        System.out.print("Are you a student? (true/false): ");
        boolean isStudent = scan.nextBoolean();

        // Display information
        System.out.println("\\nName: " + name);
        System.out.println("Age: " + age);
        System.out.println("Height: " + height + " meters");
        System.out.println("Student: " + isStudent);

        // Close the Scanner
        scan.close();
    }
}
```

---

## 3. Conditional Statements (Decision Making)

Conditional statements execute different blocks of code based on Boolean expressions (`true` or `false`).

### 3.1 Conditional Statements: Java vs. Python

| Concept | Python | Java |
|---|---|---|
| `if` | `if score >= 90:` | `if (score >= 90) { }` |
| `else if` | `elif score >= 80:` | `else if (score >= 80) { }` |
| `else` | `else:` | `else { }` |
| Block definition | Indentation | Curly braces `{ }` |
| Condition parentheses | Not required | Required |
| Statement ending | No semicolon | Semicolon `;` |

### 3.2 Example: Grade Calculator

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

**Python Version:**

```python
score = 85

if score >= 90:
    print("Grade: A")
elif score >= 80:
    print("Grade: B")
elif score >= 70:
    print("Grade: C")
else:
    print("Grade: F")
```

**Practice:** Given the Python version, convert the program into Java.

---

## 4. Loops and Control Statements

Loops execute a block of code repeatedly while a condition is satisfied or for a specified number of iterations.

### 4.1 Loops: Java vs. Python

| Concept | Python | Java |
|---|---|---|
| `while` | `while condition:` | `while (condition) { }` |
| `do-while` | No built-in equivalent | `do { } while (condition);` |
| `for` | `for i in range(5):` | `for (int i = 0; i < 5; i++) { }` |
| Nested loops | Supported using indentation | Supported using `{ }` |
| `break` | `break` | `break;` |
| `continue` | `continue` | `continue;` |
| Block definition | Indentation | Curly braces `{ }` |
| Statement ending | No semicolon | Semicolon `;` |

### 4.2 `while` Loop

Executes repeatedly while the condition is `true`.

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

### 4.3 `do-while` Loop

Executes the code block at least once before checking the condition.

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

### 4.4 `for` Loop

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

### 4.5 Nested `for` Loops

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

### 4.6 `break` and `continue`

| Statement | Purpose |
|---|---|
| `break` | Immediately terminates the innermost loop. |
| `continue` | Skips the remaining code in the current iteration and moves to the next iteration. |

**Example: `break`**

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

**Example: `continue`**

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

---

## 5. Java Strings and Character Processing

A `String` is an object that represents a sequence of characters. String literals are enclosed in double quotation marks (`" "`).

### 5.1 `char` vs. `String`

| Type | Description | Example |
|---|---|---|
| `char` | Stores a single character using single quotes | `char grade = 'A';` |
| `String` | Stores a sequence of characters using double quotes | `String courseName = "CS 1336";` |

### 5.2 String Indexing

String indexes start at `0`.

**Example:**

```java
String text = "Java";

System.out.println(text.charAt(0)); // J
System.out.println(text.charAt(3)); // a
```

**String Index Positions:**

```text
 J   a   v   a
 0   1   2   3
```

### 5.3 String Concatenation

The `+` operator combines strings.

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

### 5.4 Common String Methods

| Method | Description | Example |
|---|---|---|
| `length()` | Returns the number of characters | `text.length()` |
| `charAt(index)` | Returns the character at an index | `text.charAt(0)` |
| `toUpperCase()` | Converts to uppercase | `text.toUpperCase()` |
| `toLowerCase()` | Converts to lowercase | `text.toLowerCase()` |
| `equals()` | Compares two strings | `text.equals("Java")` |
| `equalsIgnoreCase()` | Compares strings ignoring case | `text.equalsIgnoreCase("java")` |
| `contains()` | Checks whether a string contains text | `text.contains("av")` |
| `substring()` | Extracts part of a string | `text.substring(0, 2)` |
| `indexOf()` | Finds the position of a character or text | `text.indexOf("a")` |
| `trim()` | Removes leading and trailing whitespace | `text.trim()` |

**Example:**

```java
String text = "Java Programming";

System.out.println(text.length());
System.out.println(text.toUpperCase());
System.out.println(text.substring(0, 4));
System.out.println(text.contains("Java"));
```

### 5.5 The Character Class

Java provides the `Character` class with useful methods for working with individual characters.

| Method | Description | Example |
|---|---|---|
| `Character.isLetter(ch)` | Checks whether a character is a letter | `Character.isLetter('A')` |
| `Character.isDigit(ch)` | Checks whether a character is a digit | `Character.isDigit('5')` |
| `Character.isWhitespace(ch)` | Checks whether a character is whitespace | `Character.isWhitespace(' ')` |
| `Character.toUpperCase(ch)` | Converts a character to uppercase | `Character.toUpperCase('a')` |
| `Character.toLowerCase(ch)` | Converts a character to lowercase | `Character.toLowerCase('A')` |

**Example:**

```java
char ch = 'a';

System.out.println(Character.isLetter(ch));
System.out.println(Character.isDigit(ch));
System.out.println(Character.toUpperCase(ch));
```

**Output:**

```text
true
false
A
```

---


**Remember:** Java bytecode can run on different operating systems as long as a compatible JVM is available.
