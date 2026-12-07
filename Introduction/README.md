# 1. Getting Started with Java

# Setting Up Java and VS Code for CS 1337

Before writing Java programs, you need two components:

1. **Visual Studio Code (VS Code):** A code editor used to write, run, and debug Java programs. You will also install the Java Extension Pack to add Java development support.
2. **JDK (Java Development Kit):** Provides the tools needed to compile (`javac`) and run (`java`) Java programs.

Follow the instructions below to set up your development environment.

---

## Part 1: Install and Set Up Visual Studio Code (VS Code)

### Step 1: Install VS Code

If VS Code is not already installed:

1. Visit the [Visual Studio Code website](https://code.visualstudio.com/).
2. Download the installer for your operating system.
3. Follow the installation instructions.

### Step 2: Install the Java Extension Pack

The Java Extension Pack adds the tools needed to write, run, and debug Java programs in VS Code.

Open VS Code:

<img width="752" height="277" alt="image" src="https://github.com/user-attachments/assets/0147e780-8851-4d4b-ab22-ac956649ea9c" />


### Step 3: Connect Your JDK (If Prompted)

After installing the extension pack, VS Code may display a **Get Started with Java Development** walkthrough.

- If you installed the JDK in Part 1, VS Code should automatically detect it.
- If you are using a computer without a JDK, follow the walkthrough:
<img width="807" height="351" alt="image" src="https://github.com/user-attachments/assets/ef938011-1d2d-4f0c-97ef-7a71258fe956" />
<img width="712" height="297" alt="image" src="https://github.com/user-attachments/assets/0a756b59-d463-41d3-9e48-ebb7ab2c9340" />


---

## Part 2: Install the Java Development Kit (JDK)

Choose **one** of the following methods to install Java 21.

### Option A: Install Through VS Code (Recommended for Beginners)

You can install the JDK directly through the VS Code **Get Started with Java Development** walkthrough.

1. Open VS Code.
2. Open the **Get Started with Java Development** walkthrough. It may open automatically after installing the Java Extension Pack.
3. Under **Get your runtime ready**, click **Install JDK**.
4. Select **Java 21 (LTS)**.
5. Click **Download**.
6. Run the downloaded installer and keep the default settings.
7. Once the installation is complete, restart VS Code if prompted.

### Option B: Install Through Windows Terminal

You can install OpenJDK 21 using Windows Package Manager (`winget`).

1. Open **Command Prompt** or **PowerShell**.
2. Run the following command:

   ```bash
   winget install Microsoft.OpenJDK.21
   ```

3. Follow any installation prompts.
4. Once the installation is complete, close the terminal window.

### Option C: Install on a Mac

You can install OpenJDK 21 using Homebrew.

1. Open **Terminal**.
2. If you have Homebrew installed, run:

   ```bash
   brew install openjdk@21
   ```

3. If you do not use Homebrew, download a macOS installer from one of the following websites:

   - [Adoptium (Eclipse Temurin)](https://adoptium.net/)
   - [Microsoft Build of OpenJDK](https://learn.microsoft.com/en-us/java/openjdk/download)

4. Follow the installation instructions.

---

## Part 3: Verify Your JDK Installation

After installing Java, verify that the JDK is available.

1. Open a **new** terminal window:
   - Windows: Command Prompt or PowerShell
   - Mac: Terminal
2. Run the following command:

   ```bash
   javac -version
   ```

3. You should see output showing Java version 21, similar to:

   ```text
   javac 21.0.13
   ```

If a version number appears, your Java compiler is installed and ready to use.

---

## Part 4: Test Your Java Setup

Let's create and run a simple Java program to make sure everything works.

### Step 1: Create a Project Folder

1. Create a new folder on your computer named `HelloJava`.
2. Open VS Code.
3. Select **File → Open Folder**.
4. Choose the `HelloJava` folder.

### Step 2: Create a Java File

1. In VS Code, create a new file named `Hello.java`.
2. Enter the following code:

   ```java
   public class Hello {
       public static void main(String[] args) {
           System.out.println("Java is ready!");
       }
   }
   ```

### Step 3: Run Your Program

**Option A: Using the Run Button**

1. Open `Hello.java`.
2. Click the **Run** button (play icon) in the top-right corner of the editor.
3. Check the Terminal or Output panel for the result.

**Option B: Using the Terminal**

1. Open the VS Code terminal (**Terminal → New Terminal**).
2. Compile your program:

   ```bash
   javac Hello.java
   ```

3. Run your program:

   ```bash
   java Hello
   ```

### Expected Output

```text
Java is ready!
```

---

## Congratulations!

You have successfully installed Java, configured VS Code, and run your first Java program.

**You are now ready to start programming in Java!**

## Part 1: Install the Java Development Kit (JDK)

Choose the option that matches your computer.


### Option A: Personal Windows PC 

You can install OpenJDK 21 using Windows Package Manager (`winget`).

1. Open **Command Prompt** or **PowerShell**.
2. Run the following command:

   ```bash
   winget install Microsoft.OpenJDK.21
   ```
<img width="842" height="147" alt="image" src="https://github.com/user-attachments/assets/a264a7fb-bb66-4f08-ba19-36c01af8f828" />

3. Follow any installation prompts. Once the installation is complete, close the terminal window.

### Option B: Personal Mac

You can install OpenJDK 21 using Homebrew.

1. Open **Terminal**.
2. If you have Homebrew installed, run:

   ```bash
   brew install openjdk@21
   ```
3. If you do not use Homebrew, download a macOS installer from one of the following websites:

   - [Adoptium (Eclipse Temurin)](https://adoptium.net/)
   - [Microsoft Build of OpenJDK](https://learn.microsoft.com/en-us/java/openjdk/download)

4. Follow the installation instructions and close the terminal when finished.
   

### Verify Your JDK Installation

After installing Java, verify that the JDK is available.

1. Open a **new** terminal window (Command Prompt, PowerShell, or Terminal).
2. Run the following command:

   ```bash
   javac -version
   ```
<img width="582" height="166" alt="image" src="https://github.com/user-attachments/assets/65f2ce05-fff5-49f7-b1d2-f45593d8ae33" />

If a version number appears, your Java compiler is installed and ready to use.

---

## Part 2: Set Up Visual Studio Code (VS Code)

### Step 1: Install VS Code

If VS Code is not already installed:

1. Visit the [Visual Studio Code website](https://code.visualstudio.com/).
2. Download the installer for your operating system.
3. Follow the installation instructions.

### Step 2: Install the Java Extension Pack

The Java Extension Pack adds the tools needed to write, run, and debug Java programs in VS Code.

Open VS Code.
<img width="752" height="277" alt="image" src="https://github.com/user-attachments/assets/4d2a0a81-69e2-4ced-8c39-a8aa12ca4058" />


### Step 3: Connect Your JDK (If Prompted)

After installing the extension pack, VS Code may display a **Get Started with Java Development** walkthrough.

- If you installed the JDK in Part 1, VS Code should automatically detect it.
- If you are using a computer without a JDK, follow the walkthrough:
<img width="807" height="351" alt="image" src="https://github.com/user-attachments/assets/ef938011-1d2d-4f0c-97ef-7a71258fe956" />
<img width="712" height="297" alt="image" src="https://github.com/user-attachments/assets/0a756b59-d463-41d3-9e48-ebb7ab2c9340" />



---

## Part 3: Test Your Java Setup

Let's create and run a simple Java program to make sure everything works.

### Step 1: Create a Project Folder

1. Create a new folder on your computer named `HelloJava`.
2. Open VS Code.
3. Select **File → Open Folder**.
4. Choose the `HelloJava` folder.

### Step 2: Create a Java File

1. In VS Code, create a new file named `Hello.java`.
2. Enter the following code:

   ```java
   public class Hello {
       public static void main(String[] args) {
           System.out.println("Java is ready!");
       }
   }
   ```

### Step 3: Run Your Program

**Option A: Using the Run Button**

1. Open `Hello.java`.
2. Click the **Run** button (play icon) in the top-right corner of the editor.
3. Check the Terminal or Output panel for the result.

**Option B: Using the Terminal**

1. Open the VS Code terminal (**Terminal → New Terminal**).
2. Compile your program:

   ```bash
   javac Hello.java
   ```

3. Run your program:

   ```bash
   java Hello
   ```

### Expected Output

```text
Java is ready!
```

---

## Congratulations!

You have successfully installed Java, configured VS Code, and run your first Java program.

**You are now ready to start programming in Java!**

## 1.1 Prerequisites
Before writing Java code, ensure you have the following installed and configured:
* **VS CODE/ IntelliJ IDEA** ([Community / Ultimate](https://www.jetbrains.com/idea/download/))
* **Java Development Kit (JDK)** ([Amazon Corretto 25](https://docs.aws.amazon.com/corretto/latest/corretto-25-ug/downloads-list.html))

  
## How to Install a JDK (If Needed)
If you need to install or upgrade your JDK, you can use your terminal or download an installer:   
• Windows (via Terminal): Run winget install Microsoft.OpenJDK.21
<img width="842" height="147" alt="image" src="https://github.com/user-attachments/assets/b0fca581-ac20-49a1-91d0-ae96cc8b6513" />

• macOS (via Homebrew): Run brew install openjdk@21

After Installation close the previous terminal. Now open a new terminal and type:      
<img width="582" height="166" alt="image" src="https://github.com/user-attachments/assets/fe51bdb7-4d62-41aa-b071-c279780084af" />


---

## VS Code

1. In VS Code, click File > Open Folder... (or press Ctrl + K then Ctrl + O).
2. Create the folder: Click New folder (right below the back/forward arrows on the left), type JavaPractice, and press Enter.
3. Select it: Make sure JavaPractice is highlighted (or appears in the Folder: text box at the bottom), then click Select folder.
<img width="942" height="555" alt="image" src="https://github.com/user-attachments/assets/10ce5d12-471e-410b-acf6-5aefbe458ab1" />
<img width="1917" height="976" alt="image" src="https://github.com/user-attachments/assets/fe46c948-3a12-45a9-a035-6941f983bd3f" />


4. **Add Code:**

   ```java
   public class HelloWorld {
       public static void main(String[] args) {
           System.out.println("Hello World");
       }
   }
   ```

4. **Run the Program:** Click the **Run Java** icon.

   **Expected output:**

   ```text
   Hello World
   ```

---

### Understanding the Code

| Code                                     | Meaning                                      |
| ---------------------------------------- | -------------------------------------------- |
| `public class HelloWorld`                | Defines a class named HelloWorld (must match the .java filename).          |
| `public static void main(String[] args)` | The entry point of the program.              |
| `System.out.println("Hello World");`     | Prints text to the console.                  |
| `{ }`                                    | Marks the beginning and end of a code block. |
| `;`                                      | Marks the end of a Java statement.           |

---

## Executing Source Files Directly (No Manual `javac`)

Java allows you to run source files directly without manually compiling them first. The available features depend on the Java version.

| **Feature**                 | **Java Version** | **Command**                          | **Multi-File Support?**                        |
| --------------------------- | ---------------- | ------------------------------------ | ---------------------------------------------- |
| **Traditional Compilation** | Before Java 11   | `javac Hello.java` then `java Hello` | Manual compilation required                    |
| **Single-File Source**      | Java 11+         | `java Hello.java`                    | Single source file only                      |
| **Multi-File Source**       | Java 22+         | `java Hello.java`                    | Automatically compiles required source files |


## Java 25: Compact Source Files

Java 25 supports compact source files, letting beginners write simple programs with less boilerplate.

### Traditional Java

```java
public class HelloWorld {
    public static void main(String[] args) {
        System.out.println("Hello World");
    }
}
```

### Compact Source File (Java 25)

```java
void main() {
    IO.println("Hello World");
}
```
**Note:** In our class we will use the traditional version to understand Java classes and methods rather than trying compact source files.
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

### Side-by-Side Example

**Python**

```python
name = "Alex"
age = 20

if age >= 18:
    print(f"{name} is an adult.")
```

**Java**

```java
public class Comparison {
    public static void main(String[] args) {
        String name = "Alex";
        int age = 20;

        if (age >= 18) {
            System.out.println(name + " is an adult.");
        }
    }
}
```

---
# 2. Variables & Primitive Data Types
In this section, you will learn how to store, manipulate, and work with data in memory using variables and Java's built-in primitive data types.

---

## 2.1 What is a Variable?

A **variable** is a named container in memory used to store data. In Java, every variable must have a declared **data type**, a **name**, and optionally an initial **value**.

```java
// Syntax: dataType variableName = value;
int age = 20;
String name = "Alex";
```
You MUST store data that matches the declared variable type. Attempting to assign an incompatible type will trigger a compile-time error:
```java
// Invalid: Type mismatch error
int myInt = "hello"; // The IDE/compiler will not let you compile this code
```

## 2.2 Java Primitive Data Types

Java provides **8 primitive data types**, divided into four main categories.

| **Category**   | **Type**  | **Size**      | **Usage / Range**                                                     |
| -------------- | --------- | ------------- | --------------------------------------------------------------------- |
| **Integers**   | `byte`    | 1 byte        | Small integers (-128 to 127)                                          |
|                | `short`   | 2 bytes       | Integers (-32,768 to 32,767)                                          |
|                | `int`     | 4 bytes       | Standard integers; common default choice                              |
|                | `long`    | 8 bytes       | Large integers; use `L` suffix, e.g., `10000000000L`                  |
| **Decimals**   | `float`   | 4 bytes       | Single-precision floating-point numbers; use `f` suffix               |
|                | `double`  | 8 bytes       | Double-precision floating-point numbers; default for decimal literals |
| **Characters** | `char`    | 2 bytes       | A single UTF-16 code unit, e.g., `'A'`                                |
| **Booleans**   | `boolean` | JVM-dependent | Logical values: `true` or `false`                                     |

---
### `char` vs. `String`

`char` is a primitive type that stores **one character** using single quotes. String stores a **sequence of characters** using double quotes.

```java
char letter = 'A';
String name = "Alex";
```
String is not a primitive type. It is a class/reference type provided by Java.


## 2.3 Basic Code Example

The following example demonstrates how to declare primitive variables and print their values.

```java
public class VariablesDemo {
    public static void main(String[] args) {
        // Integer types
        int studentCount = 35;
        long population = 8_000_000_000L;

        // Decimal types
        double gpa = 3.85;
        float price = 19.99f;

        // Character and Boolean
        char grade = 'A';
        boolean isPassed = true;

        // Output values
        // In Java, using '+' with a String automatically converts the non-string operand to a String
        System.out.println("Student Count: " + studentCount);
        System.out.println("Population: " + population);
        System.out.println("GPA: " + gpa);
        System.out.println("Price: " + price);
        System.out.println("Grade: " + grade);
        System.out.println("Passed Course? " + isPassed);
    }
}
```

**Expected output:**

```text
Student Count: 35
Population: 8000000000
GPA: 3.85
Price: 19.99
Grade: A
Passed Course? true
```

---

## 2.4 Modern Java: Type Inference (`var`)

Starting with **Java 10**, the `var` keyword allows the compiler to infer a local variable's type from its initializer.

```java
public class VarDemo {
    public static void main(String[] args) {
        var score = 95;          // Inferred as int
        var message = "Success"; // Inferred as String
        var rating = 4.8;        // Inferred as double

        System.out.println(score);
        System.out.println(message);
        System.out.println(rating);
    }
}
```

**Key points:**

* `var` is available starting in Java 10.
* The variable must have an initializer so the compiler can infer its type.
* `var` does not make Java dynamically typed. The inferred type remains fixed.
* `var` can be used for local variables, including variables declared inside methods and loop variables.
* `var` cannot be used for fields, method parameters, or return types.

---

## 2.5 Naming Conventions and Rules

Follow these rules when naming Java variables:

* **CamelCase:** Start with a lowercase letter and capitalize subsequent words. Examples: `userScore`, `totalAmount`.
* **Valid characters:** Names can contain letters, digits, underscores (`_`), and dollar signs (`$`).
* **Cannot start with a digit:** `1stPlace` is invalid; `firstPlace` is valid.
* **Reserved keywords:** Java keywords such as `class`, `public`, `int`, and `static` cannot be used as variable names.
* **Case-sensitive:** `score`, `Score`, and `SCORE` are different identifiers.
* **Meaningful names:** Prefer `studentCount` over unclear names such as `x`.

**Summary:** Primitive types store basic values, `var` reduces repetitive type declarations, and meaningful variable names make Java code easier to read and maintain.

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

## Next Steps

* [Java Tutorials](https://dev.java/learn/)
* [Java Language Basics](https://docs.oracle.com/javase/tutorial/java/nutsandbolts/index.html)


---

**Happy coding!**

Output not appearing: Check the Run console for compilation errors.
Wrong Java version: Open File → Project Structure → Project and verify the Project SDK.
