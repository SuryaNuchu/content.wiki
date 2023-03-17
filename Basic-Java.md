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

# Object-Oriented Programming (OOP) in Java
## Introduction to OOP

Object-oriented programming (OOP) is a programming paradigm that is based on the concept of objects, which can contain data and methods. OOP is based on four key principles: encapsulation, inheritance, polymorphism, and abstraction.

## Classes and objects

In Java, a class is a blueprint or template for creating objects. Objects are instances of classes that contain data and methods. To create a new object in Java, you need to use the "new" keyword and specify the name of the class.

Example:

public class Person {
    private String name;
    private int age;

    public Person(String name, int age) {
        this.name = name;
        this.age = age;
    }

    public void sayHello() {
        System.out.println("Hello, my name is " + name);
    }
}

Person john = new Person("John Doe", 25);
john.sayHello();

## Inheritance

Inheritance is a mechanism in Java that allows you to create a new class from an existing class, inheriting its fields and methods. The new class is called the subclass, and the existing class is called the superclass.

Example:

public class Student extends Person {
    private int studentId;

    public Student(String name, int age, int studentId) {
        super(name, age);
        this.studentId = studentId;
    }

    public void sayStudentId() {
        System.out.println("My student ID is " + studentId);
    }
}

Student mary = new Student("Mary Smith", 20, 12345);
mary.sayHello();
mary.sayStudentId();

## Polymorphism

Polymorphism is a feature in Java that allows objects of different classes to be treated as if they are objects of the same class. Polymorphism can be achieved in Java through method overloading and method overriding.

Example:

public class Animal {
    public void makeSound() {
        System.out.println("The animal makes a sound");
    }
}

public class Dog extends Animal {
    public void makeSound() {
        System.out.println("The dog barks");
    }
}

public class Cat extends Animal {
    public void makeSound() {
        System.out.println("The cat meows");
    }
}

Animal animal1 = new Dog();
Animal animal2 = new Cat();
animal1.makeSound();
animal2.makeSound();

## Abstraction

Abstraction is a feature in Java that allows you to focus on the essential features of an object, while ignoring the non-essential details. Abstraction can be achieved in Java through abstract classes and interfaces.

Example:

public abstract class Shape {
    public abstract double getArea();
}

public class Rectangle extends Shape {
    private double length;
    private double width;

    public Rectangle(double length, double width) {
        this.length = length;
        this.width = width;
    }

    public double getArea() {
        return length * width;
    }
}

Shape shape = new Rectangle(5, 10);
double area = shape.getArea();
System.out.println("Area: " + area);

## Encapsulation

Encapsulation is a feature in Java that allows you to hide the implementation details of an object from the outside world, and to only expose a public interface for interacting with the object. Encapsulation can be achieved in Java through access modifiers (such as private, protected, and public).

Example:

public class BankAccount {
    private String accountNumber;
    private double balance;

    public BankAccount(String accountNumber) {
        this.accountNumber = accountNumber;
    }

    public void deposit(double amount) {
        balance += amount;
    }

    public double getBalance() {
        return balance;
    }
}

BankAccount account = new BankAccount("12345");
account.deposit(100.0);
double balance = account.getBalance();
System.out.println("Balance: " + balance);

# Exception Handling
## Types of Exceptions

In Java, there are two types of exceptions: checked exceptions and unchecked exceptions. Checked exceptions are checked at compile time and must be either handled using a try-catch block or declared in the method signature using the throws keyword. Unchecked exceptions, on the other hand, are not checked at compile time and do not need to be handled explicitly.

Example of a checked exception:

public void readFile() throws IOException {
    FileReader reader = new FileReader("example.txt");
    // code to read file
}

Example of an unchecked exception:

public int divide(int numerator, int denominator) {
    return numerator / denominator;
}

If the `denominator` is zero, a `java.lang.ArithmeticException` will be thrown.

## Try-Catch-Finally Block

The try-catch-finally block is used in Java to handle exceptions. The code that may throw an exception is placed in the try block, and the code that handles the exception is placed in the catch block. The finally block is used to execute code that should be executed regardless of whether an exception is thrown or not.

Example:

try {
    int result = 1 / 0;
} catch (ArithmeticException e) {
    System.out.println("An exception occurred: " + e.getMessage());
} finally {
    System.out.println("This will always be executed.");
}

## Exception Hierarchy

In Java, exceptions are organized into a hierarchy. The `Throwable` class is the superclass of all exceptions in Java. The two main subclasses of `Throwable` are `Exception` and `Error`. `Exception` is further subclassed into checked and unchecked exceptions.

## Custom Exceptions

In Java, you can create your own exceptions by extending the `Exception` class or one of its subclasses. This allows you to define your own exception types and handle them in a custom way.

Example:

public class InvalidInputException extends Exception {
    public InvalidInputException(String message) {
        super(message);
    }
}

public void processInput(int input) throws InvalidInputException {
    if (input < 0 || input > 10) {
        throw new InvalidInputException("Input must be between 0 and 10.");
    }
    // process input
}

# Input/Output (I/O) in Java
## File Handling in Java

In Java, file handling is done through the `java.io` package. This package provides classes for reading and writing to files, creating directories, and more.

Example of creating a file in Java:

File file = new File("example.txt");
if (file.createNewFile()) {
    System.out.println("File created successfully.");
} else {
    System.out.println("File already exists.");
}

## Reading and Writing Files

In Java, you can use the `FileReader` and `FileWriter` classes to read and write files, respectively. These classes allow you to read and write data character by character.

Example of reading a file in Java:

try (FileReader reader = new FileReader("example.txt")) {
    int character;
    while ((character = reader.read()) != -1) {
        System.out.print((char) character);
    }
} catch (IOException e) {
    System.out.println("An exception occurred: " + e.getMessage());
}

Example of writing to a file in Java:

try (FileWriter writer = new FileWriter("example.txt")) {
    writer.write("Hello, world!");
} catch (IOException e) {
    System.out.println("An exception occurred: " + e.getMessage());
}

## Streams

In Java, a stream is a sequence of data that can be read from or written to. The `java.io` package provides classes for reading and writing streams, such as the `InputStream` and `OutputStream` classes.

Example of reading from an InputStream in Java:

try (InputStream input = new FileInputStream("example.txt")) {
    int character;
    while ((character = input.read()) != -1) {
        System.out.print((char) character);
    }
} catch (IOException e) {
    System.out.println("An exception occurred: " + e.getMessage());
}

Example of writing to an OutputStream in Java:

try (OutputStream output = new FileOutputStream("example.txt")) {
    output.write("Hello, world!".getBytes());
} catch (IOException e) {
    System.out.println("An exception occurred: " + e.getMessage());
}

## Serialization

Serialization is the process of converting an object into a stream of bytes, which can be stored in a file or transmitted over a network. In Java, you can serialize and deserialize objects using the `ObjectInputStream` and `ObjectOutputStream` classes.

Example of serializing an object in Java:

public class Person implements Serializable {
    private String name;
    private int age;

    public Person(String name, int age) {
        this.name = name;
        this.age = age;
    }

    public String getName() {
        return name;
    }

    public int getAge() {
        return age;
    }
}

try (ObjectOutputStream output = new ObjectOutputStream(new FileOutputStream("person.ser"))) {
    Person person = new Person("John", 30);
    output.writeObject(person);
} catch (IOException e) {
    System.out.println("An exception occurred: " + e.getMessage());
}

Example of deserializing an object in Java:

try (ObjectInputStream input = new ObjectInputStream(new FileInputStream("person.ser"))) {
    Person person = (Person) input.readObject();
    System.out.println("Name: " + person.getName());
    System.out.println("Age: " + person.getAge());
} catch (IOException | ClassNotFoundException e) {
    System.out.println("An exception occurred: " + e.getMessage());
}
# Collections Framework
