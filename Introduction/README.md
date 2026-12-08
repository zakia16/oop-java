# 1. Getting Started with Java

This chapter introduces Java programming and helps you set up your development environment. You will learn how to write and run your first Java program, understand variables and primitive data types, and perform calculations using Java operators.

## 1.1 Setting Up Java and VS Code

Before writing Java programs, you need two components:

1. **Visual Studio Code (VS Code):** A code editor used to write, run, and debug Java programs. You will also install the Java Extension Pack to add Java development support.
2. **JDK (Java Development Kit):** Provides the tools needed to compile (`javac`) and run (`java`) Java programs.

Follow the instructions below to set up your development environment.

### Part 1: Install Visual Studio Code

If VS Code is not already installed:

1. Visit the [Visual Studio Code website](https://code.visualstudio.com/).
2. Download the installer for your operating system.
3. Follow the installation instructions.

### Part 2: Install the Java Extension Pack

The Java Extension Pack adds the tools needed to write, run, and debug Java programs in VS Code.

1. Open VS Code.
2. Select the **Extensions** icon from the left sidebar.
3. Search for **Extension Pack for Java**.
4. Click **Install**.

<img width="752" height="277" alt="Install Java Extension Pack" src="https://github.com/user-attachments/assets/0147e780-8851-4d4b-ab22-ac956649ea9c" />

---

### Part 3: Install the Java Development Kit (JDK)

Choose one of the following options to install the JDK.

#### Option A: Install Through VS Code (Recommended for Beginners)

After installing the Java Extension Pack, VS Code may display a **Get Started with Java Development** walkthrough.

- If you already have a compatible JDK installed, VS Code should automatically detect it.
- If you do not have a JDK installed, follow the walkthrough to download and configure one.

<img width="807" height="351" alt="Java Development Walkthrough" src="https://github.com/user-attachments/assets/ef938011-1d2d-4f0c-97ef-7a71258fe956" />

<img width="712" height="297" alt="Download and Configure JDK" src="https://github.com/user-attachments/assets/0a756b59-d463-41d3-9e48-ebb7ab2c9340" />

#### Option B: Install Through Windows Terminal

You can install OpenJDK 21 using Windows Package Manager (`winget`).

1. Open **Command Prompt** or **PowerShell**.
2. Run the following command:

```bash
winget install Microsoft.OpenJDK.21
```

<img width="842" height="147" alt="Install OpenJDK using winget" src="https://github.com/user-attachments/assets/a264a7fb-bb66-4f08-ba19-36c01af8f828" />

3. Follow any installation prompts.
4. Once the installation is complete, close the terminal window.

#### Option C: Install on macOS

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

### Part 4: Verify Your JDK Installation

After installing Java, verify that the JDK is available.

1. Open a **new** terminal window (Command Prompt, PowerShell, or Terminal).
2. Run the following commands:

**Check the Java runtime:**

```bash
java -version
```

**Check the Java compiler:**

```bash
javac -version
```

<img width="582" height="166" alt="Verify Java installation" src="https://github.com/user-attachments/assets/65f2ce05-fff5-49f7-b1d2-f45593d8ae33" />

If both commands display a version number, your Java installation is ready to use.

---

## 1.2 Write Your First Java Program in VS Code

Now that Java and VS Code are installed, let's write our first Java program.

Follow the screenshots below to create a Java project, create a source file, and run your program.

<img width="786" height="292" alt="Create Java Project" src="https://github.com/user-attachments/assets/1fb48f05-4090-4ee5-976e-6345b92b7db5" />

<img width="762" height="332" alt="Create Java File" src="https://github.com/user-attachments/assets/5e61efe8-d3f8-42de-aa9e-ba277ae864ab" />

<img width="765" height="336" alt="Write Java Code" src="https://github.com/user-attachments/assets/eb55ef52-f249-4762-89f4-ca62469dfb21" />

<img width="732" height="307" alt="Run Java Program" src="https://github.com/user-attachments/assets/2d13e0bf-5c9b-4b07-bcd8-432085830aa4" />

<img width="771" height="275" alt="Java Program Output" src="https://github.com/user-attachments/assets/1d7c41ae-c46b-456b-a56b-b9f4a0db3ae5" />

<img width="615" height="340" alt="Java Project in VS Code" src="https://github.com/user-attachments/assets/bde8c07f-4005-48c8-ba66-dfa288d187b2" />

Congratulations! You have successfully written and run your first Java program.

### Understanding the Code

Let's take a closer look at what each part of the program does.

| Code | Meaning |
|---|---|
| `public class HelloWorld` | Defines a class named `HelloWorld`. The class name must match the `.java` filename. |
| `public static void main(String[] args)` | The entry point of a traditional Java application. |
| `System.out.println("Hello World");` | Prints text to the console and moves to a new line. |
| `{ }` | Marks the beginning and end of a code block. |
| `;` | Marks the end of a Java statement. |

---

## 1.3 Transitioning from Python to Java

If you have programmed in Python before, you will notice some differences when working with Java.

The following table compares some common programming concepts.

| Concept | Python | Java |
|---|---|---|
| Print Output | `print("Hello")` | `System.out.println("Hello");` |
| Print Without New Line | `print("Hello", end="")` | `System.out.print("Hello");` |
| Input / Console Reading | `name = input("Enter name: ")` | `Scanner scanner = new Scanner(System.in);`<br>`String name = scanner.nextLine();` |
| Code Blocks | Indentation | `{ }` curly braces |
| Statement Ending | New line | Semicolon `;` required |
| Comments | `# Comment` | `// Comment`<br>`/* Block comment */` |

**Important differences:**

- Python automatically determines a variable's type when a value is assigned. Java generally requires you to declare the data type.
- Python uses indentation to organize code blocks. Java uses curly braces `{ }`.
- Java statements generally end with a semicolon (`;`).

---

## 1.4 Java 25: Compact Source Files

Java 25 supports compact source files, allowing beginners to write simple programs with less boilerplate code.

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

**Note:** In this course, we will use the traditional Java structure to understand how Java programs are organized rather than using compact source files.

---

# 2. Variables and Primitive Data Types

In this section, you will learn how to store, manipulate, and work with data in memory using variables and Java's built-in primitive data types.

## 2.1 What Is a Variable?

A **variable** is a named location in memory used to store data.

In Java, every variable must have a declared **data type** and a **name**. You can also assign an initial value when declaring it.

### Variable Declaration

A **declaration** tells Java the variable's data type and name.

```java
int age;
String name;
```

### Variable Initialization

**Initialization** means assigning the first value to a variable.

```java
int age = 20;
String name = "Alex";
```

### Variable Assignment

**Assignment** means giving a variable a value or updating its existing value. Java uses the assignment operator (`=`).

```java
int age = 20;  // Declaration and initialization

age = 21;      // Assignment: updates the existing value
```

### Understanding the Difference

| Concept | Meaning | Example |
|---|---|---|
| Declaration | Defines the variable's data type and name. | `int age;` |
| Initialization | Assigns the variable its first value. | `int age = 20;` |
| Assignment | Assigns or changes the variable's value. | `age = 21;` |

**Important points:**

- Java requires an explicit data type when declaring a variable (unless using local variable type inference with `var`).
- The assigned value must be compatible with the declared data type.
- A local variable must be initialized before it can be used.
- Assigning a new value replaces the previous value.

### Example: Changing a Variable's Value

```java
public class VariableDemo {
    public static void main(String[] args) {

        int studentId = 81434567;
        float gpa = 3.77f;
        String name = "Alex";

        System.out.println("Name: " + name);
        System.out.println("Student ID: " + studentId);
        System.out.println("GPA: " + gpa);

        // Update the GPA
        gpa = 3.90f;

        System.out.println("Updated GPA: " + gpa);
    }
}
```

**Expected Output:**

```text
Name: Alex
Student ID: 81434567
GPA: 3.77
Updated GPA: 3.9
```

Notice that when we assign `3.90f` to `gpa`, its previous value (`3.77`) is replaced.

---

## 2.2 Java Primitive Data Types

Java provides **8 primitive data types**. Each type stores a particular kind of value.

<img width="1137" height="542" alt="Java Primitive Data Types" src="https://github.com/user-attachments/assets/270b1a3f-ae93-40b8-8a88-d885825bad12" />

<img width="1137" height="555" alt="Java Data Types Overview" src="https://github.com/user-attachments/assets/29a7c99e-2c86-4f22-8190-2218e9a61b5b" />

### `char` vs. `String`

Although both are used to represent text, `char` and `String` are different.

- **`char`:** A primitive type that stores one character using single quotes.
- **`String`:** A reference type that stores a sequence of characters using double quotes.

```java
char letter = 'A';
String name = "Alex";
```

**Remember:** `String` is not one of Java's eight primitive data types. It is a class provided by Java.

---

## 2.3 Working with Variables and Data Types

The following example demonstrates how to declare variables using different data types and display their values.

### Example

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

        // Display values
        System.out.println("Student Count: " + studentCount);
        System.out.println("Population: " + population);
        System.out.println("GPA: " + gpa);
        System.out.println("Price: " + price);
        System.out.println("Grade: " + grade);
        System.out.println("Passed Course? " + isPassed);
    }
}
```

### Expected Output

```text
Student Count: 35
Population: 8000000000
GPA: 3.85
Price: 19.99
Grade: A
Passed Course? true
```

**Notice:** Java uses the `+` operator to combine text with other values when printing. Java automatically converts the non-String value into a String.

---

## 2.4 Modern Java: Type Inference (`var`)

Starting with **Java 10**, the `var` keyword allows the compiler to infer a local variable's type from its initializer.

### Example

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

### Key Points

- `var` is available starting in Java 10.
- The variable must have an initializer so the compiler can infer its type.
- `var` does not make Java dynamically typed. The inferred type remains fixed.
- `var` can be used for local variables, including variables declared inside methods and loop variables.
- `var` cannot be used for fields, method parameters, or return types.

**Remember:** Using `var` does not remove Java's static typing. The compiler still determines and enforces the variable's data type.

---

## 2.5 Naming Conventions and Rules

Follow these rules when naming Java variables:

- **CamelCase:** Start with a lowercase letter and capitalize subsequent words. Examples: `userScore`, `totalAmount`.
- **Valid characters:** Names can contain letters, digits, underscores (`_`), and dollar signs (`$`).
- **Cannot start with a digit:** `1stPlace` is invalid; `firstPlace` is valid.
- **Reserved keywords:** Java keywords such as `class`, `public`, `int`, and `static` cannot be used as variable names.
- **Case-sensitive:** `score`, `Score`, and `SCORE` are different identifiers.
- **Meaningful names:** Prefer `studentCount` over unclear names such as `x`.

**Summary:** Primitive types store basic values, `var` reduces repetitive type declarations, and meaningful variable names make Java code easier to read and maintain.


---

**Happy Coding!**



=========================

# Setting Up Java and VS Code 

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

---


## Part 2: Install the Java Development Kit (JDK)

### Option A: Install Through VS Code (Recommended for Beginners)

After installing the extension pack, VS Code may display a **Get Started with Java Development** walkthrough.

- If you already have a compatible JDK installed, VS Code should automatically detect it.
- If you don't have a JDK installed, follow the walkthrough to download and configure one:
  
<img width="807" height="351" alt="image" src="https://github.com/user-attachments/assets/ef938011-1d2d-4f0c-97ef-7a71258fe956" />
<img width="712" height="297" alt="image" src="https://github.com/user-attachments/assets/0a756b59-d463-41d3-9e48-ebb7ab2c9340" />


### Option B: Install Through Windows Terminal

You can install OpenJDK 21 using Windows Package Manager (`winget`).

1. Open **Command Prompt** or **PowerShell**.
2. Run the following command:

   ```bash
   winget install Microsoft.OpenJDK.21
   ```
<img width="842" height="147" alt="image" src="https://github.com/user-attachments/assets/a264a7fb-bb66-4f08-ba19-36c01af8f828" />

3. Follow any installation prompts. Once the installation is complete, close the terminal window.

### Option C: MacOS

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
   java -version
   ```
<img width="582" height="166" alt="image" src="https://github.com/user-attachments/assets/65f2ce05-fff5-49f7-b1d2-f45593d8ae33" />

If a version number appears, your Java compiler is installed and ready to use.

---


## Part 3: Write Your First Java Program in VS Code

In VS Code:


<img width="786" height="292" alt="image" src="https://github.com/user-attachments/assets/1fb48f05-4090-4ee5-976e-6345b92b7db5" />

<img width="762" height="332" alt="image" src="https://github.com/user-attachments/assets/5e61efe8-d3f8-42de-aa9e-ba277ae864ab" />

<img width="765" height="336" alt="image" src="https://github.com/user-attachments/assets/eb55ef52-f249-4762-89f4-ca62469dfb21" />

<img width="732" height="307" alt="image" src="https://github.com/user-attachments/assets/2d13e0bf-5c9b-4b07-bcd8-432085830aa4" />

<img width="771" height="275" alt="image" src="https://github.com/user-attachments/assets/1d7c41ae-c46b-456b-a56b-b9f4a0db3ae5" />

<img width="615" height="340" alt="image" src="https://github.com/user-attachments/assets/bde8c07f-4005-48c8-ba66-dfa288d187b2" />



Congratulations! You have successfully written and run your first Java program.

### Understanding the Code

Let's take a closer look at what each part of the program does.

| Code                                     | Meaning                                      |
| ---------------------------------------- | -------------------------------------------- |
| `public class HelloWorld`                | Defines a class named HelloWorld (must match the .java filename).          |
| `public static void main(String[] args)` | The entry point of the program.              |
| `System.out.println("Hello World");`     | Prints text to the console.                  |
| `{ }`                                    | Marks the beginning and end of a code block. |
| `;`                                      | Marks the end of a Java statement.           |



## 1.4 Transitioning from Python to Java

| **Concept**                 | **Python**                     | **Java**                                                                                              |
| --------------------------- | ------------------------------ | ----------------------------------------------------------------------------------------------------- |
                                                                                             |
| **Print Output**            | `print("Hello")`               | `System.out.println("Hello");`<br>`System.out.print("Hello");` // prints without moving to a new line |
| **Input / Console Reading** | `name = input("Enter name: ")` | `Scanner scanner = new Scanner(System.in);`<br>`String name = scanner.nextLine();`                    |
| **Code Blocks**             | Indentation                    | `{ }` curly braces                                                                                    |
| **Statement Ending**        | New line                       | Semicolon `;` required                                                                                |
| **Comments**                | `# Comment`                    | `// Comment`<br>`/* Block comment */`  
                                                    
---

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

**Note:** In our class we will use the traditional version to understand Java Program rather than trying compact source files.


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

Java provides **8 primitive data types**.


<img width="1137" height="542" alt="image" src="https://github.com/user-attachments/assets/270b1a3f-ae93-40b8-8a88-d885825bad12" />

<img width="1137" height="555" alt="image" src="https://github.com/user-attachments/assets/29a7c99e-2c86-4f22-8190-2218e9a61b5b" />

Declaration, Initialization, Assignment
Java requiresexplicit datatypes?
Java
•Declarationdefinesdatatype.
• Initializationdefinesfirstvalue.
•Without initialization, variable access
causeserror.
•Assignmentusingequalsign(=)
→ Overridesanypreviousvalue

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


**Happy coding!**

Output not appearing: Check the Run console for compilation errors.
Wrong Java version: Open File → Project Structure → Project and verify the Project SDK.
