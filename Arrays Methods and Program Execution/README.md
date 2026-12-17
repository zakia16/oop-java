
# Module 3: Java Arrays, Methods, and Program Execution

In this module, you will learn how to store and process multiple values using arrays and organize your code using methods. You will also explore how Java programs are compiled and executed. Examples comparing Java with Python will help you understand the differences between the two languages.


## 1. Arrays

An **array** is a fixed-size container that stores multiple elements of the same data type. 

### 1.1 Python vs. Java: Arrays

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


## 1.2 Python-to-Java Practice

Given the Python version, let's convert it into a Java program.
[Click here to Begin](https://pythontutor.com/visualize.html#code=public%20class%20MainClass%20%7B%0A%20%20public%20static%20void%20main%28String%5B%5D%20args%29%20%7B%0A%20%20%20%20%20%20%0A%20%20%20%20%20%20//%20TODO%3A%20Replace%20these%20Python%20code%20with%20their%20Java%20equivalents%0A%20%20%20%20%20%20grades%20%3D%20%5B98,%2075,%2082%5D%0A%0A%20%20%20%20%20%20print%28grades%5B0%5D%29%0A%20%20%20%20%20%20print%28grades%5B2%5D%29%0A%20%20%20%20%20%20print%28len%28grades%29%29%0A%20%20%20%20%20%20%0A%20%20%20%20%20%20%23%20Add%20an%20element%0A%20%20%20%20%20%20grades.append%2890%29%0A%20%20%20%20%20%20%0A%20%20%20%20%20%20print%28grades%29%20%20%0A%20%20%20%20%20%20%0A%20%20%20%20%20%20/*%0A%20%20%20%20%20%2098%0A%20%20%20%20%20%2082%0A%20%20%20%20%20%203%0A%20%20%20%20%20%20%5B98,%2075,%2082,%2090%5D%0A%20%20%20%20%20%20*/%0A%0A%20%20%7D%0A%7D&mode=edit&origin=opt-frontend.js&py=java25)

<details> <summary>Show Solution</summary>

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

</details>


**Note:**
- Python lists can grow or shrink as elements are added or removed.
- Java arrays have a fixed size after creation.
- Java requires the array's element data type to be declared.
- To add an element to a Java array, you must create a new, larger array.
  
---


### 1.3 Common Array Operations

Let's look at some common operations we can perform using arrays.

#### Example 1: Calculate the Sum

Suppose we have an array of exam scores and want to calculate their total.

```java
int[] scores = {10, 20, 30};
int sum = 0;

for (int i = 0; i < scores.length; i++) {
    sum += scores[i];
}

System.out.println("Total: " + sum);
```

**Output:**

```text
Total: 60
```


#### Example 2: Search for a Value

We can search an array to determine whether a particular value exists.

```java
int[] numbers = {10, 20, 30, 40};
int target = 30;
boolean found = false;

for (int i = 0; i < numbers.length; i++) {
    if (numbers[i] == target) {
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

## 2. Java Methods: The Building Blocks

So far, we have written code inside the `main()` method. As programs become larger, putting all the code in one method can make programs difficult to read and maintain.

A **method** is a named block of code that performs a specific task. Methods help us organize programs, reuse code, and break complex problems into smaller steps.

In Python, functions are defined using `def` and can exist outside a class. In Java, methods must be declared inside a class.



### 2.1 Python vs. Java: Methods and Functions

| Example | Python | Java |
|---|---|---|
| **No parameters, no return (`void` method)** | `def greet():`<br/> `    print("Hello!")` | `public static void greet() {`<br/> `    System.out.println("Hello!");`<br/> `}` |
| **With parameters, no return (`void` method)** | `def greet(name):`<br/> `    print("Hello", name)` | `public static void greet(String name) {`<br/> `    System.out.println("Hello " + name);`<br/> `}` |
| **With parameters, with return (method that returns a value)** | `def add(a, b):`<br/> `    return a + b` | `public static int add(int a, int b) {`<br/> `    return a + b;`<br/> `}` |



Let's break down the method:
<img width="1535" height="1024" alt="image" src="https://github.com/user-attachments/assets/1965ef48-c2cb-4fd3-a7ec-c4baafa4fa98" />


**Note:** 
- `static` means that the method belongs to the Main class and not an object of the Main class. You will learn more about objects and how to access methods through objects later lectures |
- Python uses `def`; Java uses a return type and method name.
- Java requires declared data types for parameters.
- Java uses `void` when a method does not return a value.
- Java methods must belong to a `class`.



### 2.2 Java Methods Practice

Practice using Java methods by completing this coding challenge.

#### Instructions

Inside the class:

1. Create a `static` method named `welcomeMessage`.
2. Print `Welcome to Java!` inside the method.
3. Call `welcomeMessage()` from `main()`.

**Starter Code:**

```java
public class MainClass {

    // Create your welcomeMessage() method here


    public static void main(String[] args) {
        // Call welcomeMessage() here

    }
}
```



### 2.3 Advantages of Methods


Methods make programs easier to read, reuse, test, and maintain.

<img width="815" height="500" alt="Functions help organize and reuse code" src="https://github.com/user-attachments/assets/c3530a5c-c622-4085-bf70-fe1e7e2ed021" />

Methods help organize program logic and avoid repeating code.   
As programs grow, Java also provides classes and objects to organize related data and behavior together. We will explore this in the following chapters.


---

## 3.3 How Java Works Under the Hood

You have learned how to write Java programs, but what happens behind the scenes when you click **Run**?

Java uses two main steps: **compilation** and **execution**.

1. The Java compiler translates source code into bytecode.
2. The JVM loads and executes the bytecode.

Let's look at how this process works.

### Compiler vs. Interpreter

\<img width="876" height="481" alt="Compiler vs Interpreter" src="[https://github.com/user-attachments/assets/5b1661fc-b847-4e9a-8e9e-75cb23cc73ae](https://github.com/user-attachments/assets/5b1661fc-b847-4e9a-8e9e-75cb23cc73ae)" />

### 3.3.1 Java Compilation and Execution

Java uses a combination of compilation and JVM execution.

\<ol> \<li>\<strong>Compilation:\</strong> The Java compiler (\<code>javac\</code>) converts \<code>.java\</code> source files into \<code>.class\</code> bytecode files.\</li> \<li>\<strong>Execution:\</strong> The JVM loads and executes the bytecode using interpretation and Just-In-Time (JIT) compilation.\</li> \</ol>

\<img width="1207" height="467" alt="Java Compilation and Execution" src="[https://github.com/user-attachments/assets/b3a0b2df-aef7-4377-abea-b14ddc343b12](https://github.com/user-attachments/assets/b3a0b2df-aef7-4377-abea-b14ddc343b12)" />

More information: [Why Java Is Called a Compiler-Interpreter Language](https://www.geeksforgeeks.org/java/why-java-is-called-a-compiler-interpreter-language/)

### 3.3.2 What Is Bytecode?

**Bytecode** is the intermediate code generated by the Java compiler.

- It is not Java source code.
- It is not machine code for a specific processor.
- It is designed to run on the JVM.

Because compatible JVMs can run the same bytecode on different operating systems, Java supports **Write Once, Run Anywhere (WORA)**.

### 3.3.3 What Is the JVM?

The **Java Virtual Machine (JVM)** is responsible for executing Java bytecode.

The JVM handles:

- Loading and verifying class files.
- Executing bytecode.
- Managing memory.
- Automatic garbage collection.

**What is JIT compilation?**

The **Just-In-Time (JIT) compiler** converts frequently executed bytecode into native machine code while the program runs, improving performance.

### 3.3.4 JDK, JRE, and JVM

These three terms describe different parts of the Java development and execution environment.

| Term | Full Name                | Purpose                                                            |
| ---- | ------------------------ | ------------------------------------------------------------------ |
| JDK  | Java Development Kit     | Provides development tools, including the Java compiler (`javac`). |
| JRE  | Java Runtime Environment | Provides the components needed to run Java applications.           |
| JVM  | Java Virtual Machine     | Executes Java bytecode.                                            |

**How are they related?**

- **JDK:** Used to develop Java programs.
- **JRE:** Provides the runtime environment.
- **JVM:** Executes bytecode.

**Note:** Modern Java distributions do not always provide a separate JRE installation. The JDK includes the components needed to run Java applications.

### 3.3.5 Java vs. Python: How Programs Execute

| Concept     | Java                               | Python (CPython)                               |
| ----------- | ---------------------------------- | ---------------------------------------------- |
| Source file | `.java`                            | `.py`                                          |
| Compilation | Explicit compilation using `javac` | Automatically compiles source code to bytecode |
| Bytecode    | Generates `.class` files           | Generates bytecode internally                  |
| Execution   | JVM                                | Python Virtual Machine                         |
| Runtime     | Requires a compatible JVM          | Requires a compatible Python implementation    |

**Key Takeaway:** Java explicitly compiles source code into bytecode before execution. CPython also uses bytecode, but compilation generally happens automatically when running a program.


## 3. How Java Works Under the Hood

You have learned how to write Java programs using arrays, methods, loops, and conditional statements. But have you ever wondered what happens behind the scenes when you click **Run**?

Java uses both compilation and JVM execution. First, the Java compiler translates the source code into bytecode. Then, the Java Virtual Machine (JVM) executes that bytecode.

Let's take a closer look at how Java works behind the scenes.
   
Java uses a two-step execution model: **compilation** and **JVM execution**.   


Compiler vs Interpreter in image:
<img width="876" height="481" alt="image" src="https://github.com/user-attachments/assets/5b1661fc-b847-4e9a-8e9e-75cb23cc73ae" />




### 3.3.1 Java Compilation and Execution

Java is known as a **compiler-interpreter** language because it uses **both compilation and interpretation** to execute a program.  

Java follows a two-step execution process:

1. **Compilation:** The Java compiler translates the source code into bytecode.
2. **Execution:** The JVM loads and executes the bytecode.


<img width="1207" height="467" alt="image" src="https://github.com/user-attachments/assets/b3a0b2df-aef7-4377-abea-b14ddc343b12" />
More on: https://www.geeksforgeeks.org/java/why-java-is-called-a-compiler-interpreter-language/


### 3.3.2 What Is Bytecode?

**Bytecode** is an intermediate form of code generated by the Java compiler.

- It is not the original Java source code.
- It is not native machine code for one specific processor.
- It is designed to be executed by the JVM.

Because Java bytecode can run on different systems that have compatible JVMs, Java supports the idea of **Write Once, Run Anywhere (WORA)**.

### 3.3.3 What Is the JVM?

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



In the next module, we will explore how Java uses classes and objects to organize data and behavior into reusable structures.
=======================
