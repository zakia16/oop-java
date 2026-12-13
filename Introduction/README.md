# 1. Getting Started with Java

This chapter introduces Java programming and helps you set up your development environment. You will learn how to write and run your first Java program and understand variables and primitive data types.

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

<img width="785" height="137" alt="image" src="https://github.com/user-attachments/assets/1a946218-7f08-4956-b9c3-f1415d4e7cf1" />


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

<img width="542" height="151" alt="image" src="https://github.com/user-attachments/assets/d5df7232-d4f2-41ad-8178-35b877a61748" />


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


**Congratulations! You have successfully written and run your first Java program.**


### Understanding the Code

Let's take a closer look at what each part of the program does.

| **Code** | **Meaning** |
|---|---|
| `public class App` | Declares a class named `App`. The class name must match the filename (`App.java`). |
| `public static void main(String[] args)` | Defines the main method, where program execution begins. |
| `throws Exception` | Indicates that the method may pass an exception to the calling environment. |
| `System.out.println("Hello, World!");` | Prints text to the console and moves to the next line. |
| `{ }` | Mark the beginning and end of a code block. |
| `;` | Marks the end of a Java statement. |

**Important Notes:**
- Java is case-sensitive. For example, `App` and `app` are different names.
- The `throws Exception` part is included in the VS Code template but is not required for this basic program.
  

---

## 1.3 Transitioning from Python to Java

If you have programmed in Python before, you will notice some differences when working with Java.

The following table compares some common programming concepts.
| **Concept**            | **Python**               | **Java**                              |
|------------------------|--------------------------|---------------------------------------|
| Print Output           | `print("Hello")`         | `System.out.println("Hello");`        |
| Print Without New Line | `print("Hello", end="")` | `System.out.print("Hello");`          |
| Code Blocks            | Indentation              | Curly braces `{ }`                    |
| Statement Ending       | New line                 | Semicolon `;`                         |
| Single-Line Comments   | `# Comment`              | `// Comment`                          |
| Multiline Comments     | `''' Comment '''`        | `/* Comment */`                       |

---

## 1.4 Java 25: Compact Source Files

Java 25 supports compact source files, allowing beginners to write simple programs with less boilerplate code.

### Traditional Java

```java
public class App {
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

In Java, every variable must have a explicit **data type** and a **name**. You can also assign an initial value when declaring it.

<img width="900" height="430" alt="image" src="https://github.com/user-attachments/assets/f8f2b8ae-0a45-4c1e-969b-f48e142e0337" />

<img width="472" height="232" alt="image" src="https://github.com/user-attachments/assets/5877bd5d-7b1a-4a56-bc21-c345504f035c" />



---

## 2.2 Java Primitive Data Types

Java has **8 primitive data types**. Each primitive type is designed to store a specific kind of value, such as whole numbers, decimal numbers, characters, or Boolean values (`true` or `false`).

A **primitive data type** is a basic, built-in data type that stores a single simple value directly.

### The 8 Primitive Data Types

<img width="1137" height="542" alt="Java Primitive Data Types" src="https://github.com/user-attachments/assets/270b1a3f-ae93-40b8-8a88-d885825bad12" />

<img width="1808" height="870" alt="image" src="https://github.com/user-attachments/assets/2abf042f-d760-4a3d-bb66-c805008e97bc" />

<sub>Adapted from Dr. Robin Laidig's lecture materials on Java Data Types.</sub>

### `char` vs. `String`

Although both are used to represent text, `char` and `String` are different.

- **`char`:** A primitive type that stores one character using single quotes.
- **`String`:** A reference type that stores a sequence of characters using double quotes.

---


## 2.3 Working with Variables and Data Types

Now that we know Java's primitive data types, let's practice declaring and initializing variables.

### Activity: Fix the Code!

The following Java code has several errors.

**Your task:** Fix the code by adding the appropriate data types and correcting the syntax. Do not modify the `System.out.println()` statements.

**Try it yourself:** [Open the code in Python Tutor](https://pythontutor.com/visualize.html#code=public%20class%20MainClass%20%7B%0A%20%20%20%20public%20static%20void%20main%28String%5B%5D%20args%29%20%7B%0A%0A%20%20%20%20%20%20%20%20//%20Declare%20and%20initialize%20variables%20here%0A%20%20%20%20%20%20%20%20studentId%20%3D%2081434567%0A%20%20%20%20%20%20%20%20tuition%20%3D%2025_000L%0A%20%20%20%20%20%20%20%20gpa%20%3D%203.85%0A%20%20%20%20%20%20%20%20creditHours%20%3D%2012.0f%0A%20%20%20%20%20%20%20%20grade%20%3D%20'A'%0A%20%20%20%20%20%20%20%20name%20%3D%20%22Sophia%22%0A%20%20%20%20%20%20%20%20isEnrolled%20%3D%20true%0A%0A%20%20%20%20%20%20%20%20//%20Please%20don't%20modify%20%0A%20%20%20%20%20%20%20%20System.out.println%28%22Student%20ID%3A%20%22%20%2B%20studentId%29%3B%0A%20%20%20%20%20%20%20%20System.out.println%28%22Tuition%3A%20%24%22%20%2B%20tuition%29%3B%0A%20%20%20%20%20%20%20%20System.out.println%28%22GPA%3A%20%22%20%2B%20gpa%29%3B%0A%20%20%20%20%20%20%20%20System.out.println%28%22Credit%20Hours%3A%20%22%20%2B%20creditHours%29%3B%0A%20%20%20%20%20%20%20%20System.out.println%28%22Grade%3A%20%22%20%2B%20grade%29%3B%0A%20%20%20%20%20%20%20%20System.out.println%28%22Name%3A%20%22%20%2B%20name%29%3B%0A%20%20%20%20%20%20%20%20System.out.println%28%22Currently%20Enrolled%3F%20%22%20%2B%20isEnrolled%29%3B%0A%20%20%20%20%7D%0A%7D&mode=edit&origin=opt-frontend.js&py=java25)

<details>
<summary>Show Solution</summary>

[View the corrected code in Python Tutor](https://pythontutor.com/visualize.html#code=public%20class%20MainClass%20%7B%0A%20%20%20%20public%20static%20void%20main%28String%5B%5D%20args%29%20%7B%0A%0A%20%20%20%20%20%20%20%20//%20Declare%20and%20initialize%20variables%20here%0A%20%20%20%20%20%20%20%20int%20studentId%20%3D%2081434567%3B%0A%20%20%20%20%20%20%20%20long%20tuition%20%3D%2025_000L%3B%0A%20%20%20%20%20%20%20%20double%20gpa%20%3D%203.85%3B%0A%20%20%20%20%20%20%20%20float%20creditHours%20%3D%2012.0f%3B%0A%20%20%20%20%20%20%20%20char%20grade%20%3D%20'A'%3B%0A%20%20%20%20%20%20%20%20String%20name%20%3D%20%22Sophia%22%3B%0A%20%20%20%20%20%20%20%20boolean%20isEnrolled%20%3D%20true%3B%0A%0A%20%20%20%20%20%20%20%20//%20Please%20don't%20modify%20%0A%20%20%20%20%20%20%20%20System.out.println%28%22Student%20ID%3A%20%22%20%2B%20studentId%29%3B%0A%20%20%20%20%20%20%20%20System.out.println%28%22Tuition%3A%20%24%22%20%2B%20tuition%29%3B%0A%20%20%20%20%20%20%20%20System.out.println%28%22GPA%3A%20%22%20%2B%20gpa%29%3B%0A%20%20%20%20%20%20%20%20System.out.println%28%22Credit%20Hours%3A%20%22%20%2B%20creditHours%29%3B%0A%20%20%20%20%20%20%20%20System.out.println%28%22Grade%3A%20%22%20%2B%20grade%29%3B%0A%20%20%20%20%20%20%20%20System.out.println%28%22Name%3A%20%22%20%2B%20name%29%3B%0A%20%20%20%20%20%20%20%20System.out.println%28%22Currently%20Enrolled%3F%20%22%20%2B%20isEnrolled%29%3B%0A%20%20%20%20%7D%0A%7D&curInstr=14&mode=display&origin=opt-frontend.js&py=java25)

```java
public class MainClass {
    public static void main(String[] args) {

        // Declare and initialize variables
        int studentId = 81434567;
        long tuition = 25_000L;
        double gpa = 3.85;
        float creditHours = 12.0f;
        char grade = 'A';
        String name = "Sophia";
        boolean isEnrolled = true;

        // Do not modify
        System.out.println("Student ID: " + studentId);
        System.out.println("Tuition: $" + tuition);
        System.out.println("GPA: " + gpa);
        System.out.println("Credit Hours: " + creditHours);
        System.out.println("Grade: " + grade);
        System.out.println("Name: " + name);
        System.out.println("Currently Enrolled? " + isEnrolled);
    }
}
```

</details>

**Notice:** 
* Java uses the `+` operator to combine text with other values when printing. Java automatically converts non-String values into Strings.
* In Java SE 7 and later, any number of underscore characters (_) can appear anywhere between digits in a numerical literal. This feature enables you, for example. to separate groups of digits in numeric literals, which can improve the readability of your code.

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



---

**Happy Coding!**

=========================================================================================
