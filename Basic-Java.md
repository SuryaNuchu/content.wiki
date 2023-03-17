# Table of Contents

1. Introduction to Java
   - What is Java?
   - Advantages of Java
   - History of Java
   - Installing Java Development Kit (JDK)

2. Java Fundamentals
   - Data types and variables
   - Operators and expressions
   - Control statements (if-else, switch, loops)
   - Arrays
   - Strings
   - Functions (methods)

3. Object-Oriented Programming (OOP) in Java
   - Introduction to OOP
   - Classes and objects
   - Inheritance
   - Polymorphism
   - Abstraction
   - Encapsulation

4. Exception Handling
   - Types of exceptions
   - Try-catch-finally block
   - Exception hierarchy
   - Custom exceptions

5. Input/Output (I/O) in Java
   - File handling in Java
   - Reading and writing files
   - Streams
   - Serialization

6. Collections Framework
   - Introduction to collections
   - ArrayList
   - LinkedList
   - HashMap
   - HashSet
   - Comparable and Comparator

7. Multithreading in Java
   - Introduction to multithreading
   - Creating threads
   - Synchronization
   - Thread pools

8. JDBC (Java Database Connectivity)
   - Introduction to JDBC
   - Connecting to a database
   - Executing SQL queries
   - Transactions

9. GUI Programming in Java
   - Introduction to Swing
   - Components and containers
   - Event handling
   - Layout managers

10. Networking in Java
    - Introduction to networking
    - TCP/IP and UDP protocols
    - Client-server architecture
    - Sockets

# Introduction to Java
## What is Java?

Java is a popular general-purpose programming language that is designed to be platform-independent, meaning that code written in Java can be run on different operating systems and hardware architectures without requiring any modifications. Java was first released by Sun Microsystems in 1995 and is now owned by Oracle Corporation. It is widely used in web, mobile, and desktop application development, as well as in the development of server-side applications, embedded systems, and scientific applications.

## Advantages of Java

Some of the key advantages of Java are its platform independence, object-oriented nature, strong memory management, automatic garbage collection, robustness, and security features. Java also has a large and active community of developers and a rich set of libraries and frameworks that make it easier to develop complex applications.

## History of Java

Java was first conceptualized by James Gosling at Sun Microsystems in the early 1990s as a language for programming home appliances. The language was originally called Oak but was later renamed to Java. The first version of Java, known as JDK 1.0, was released in 1995. Over the years, Java has evolved with the addition of new features and improvements, with the latest version being Java 17.

## Installing Java Development Kit (JDK)

To start programming in Java, you need to install the Java Development Kit (JDK) on your system. The JDK includes the Java Runtime Environment (JRE), which is needed to run Java programs, as well as the Java Development Kit (JDK), which includes the tools needed to develop and compile Java programs. You can download the latest version of the JDK from the official Oracle website and follow the installation instructions provided.

# Java Fundamentals

## Data types and variables

Java supports several data types, including primitive data types (such as int, float, double, and boolean) and reference data types (such as String and arrays). Variables are used to store data values in a program. To declare a variable in Java, you need to specify its data type and name.

Example:

int age = 25;
float salary = 3500.50f;
double pi = 3.14159;
boolean isStudent = true;
String name = "John Doe";

## Operators and expressions

Operators are symbols that perform operations on one or more operands (variables or values). Java supports several types of operators, such as arithmetic operators, comparison operators, logical operators, and bitwise operators. Expressions are combinations of operators and operands that evaluate to a value.

Example:

int x = 10, y = 5;
int sum = x + y; // arithmetic operator
boolean result = x > y; // comparison operator
boolean isValid = x > 0 && y > 0; // logical operator

## Control statements (if-else, switch, loops)

Control statements are used to control the flow of a program. Java supports several types of control statements, such as if-else statements, switch statements, and loops (such as for loops, while loops, and do-while loops).

Example:

int x = 5;
if (x < 0) {
    System.out.println("Negative number");
} else if (x == 0) {
    System.out.println("Zero");
} else {
    System.out.println("Positive number");
}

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

for (int i = 0; i < 5; i++) {
    System.out.println(i);
}

## Arrays

Arrays are used to store multiple values of the same data type in a single variable. In Java, arrays are declared by specifying the data type of the elements and the number of elements in the array.

Example:

int[] numbers = {1, 2, 3, 4, 5};
String[] names = {"John", "Mary", "Peter"};

## Strings

Strings are used to represent sequences of characters in Java. Java provides a String class that has several methods for manipulating strings, such as concatenation, substring extraction, and searching.

Example:

String message = "Hello, World!";
int length = message.length(); // returns the length of the string
String subMessage = message.substring(7); // extracts the substring "World!"

## Functions (methods)

Functions, also known as methods in Java, are blocks of code that perform a specific task. Methods can be defined within a class and can be called from other parts of the program. Java supports several types of methods, such as static methods, instance methods, and constructors.

Example:

public static int add(int a, int b) {
    return a + b;
}

public void printMessage(String message) {
    System.out.println(message);
}

public MyClass(int value) {
    this.value = value;
}
