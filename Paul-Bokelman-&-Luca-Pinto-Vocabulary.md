_All terms have definition and implementation._

# Type Casting

### Definition

Type casting is a process of converting one type of data to another type of data. There are two types of type casting:

**Widening Casting** is when the compiler converts a smaller type to a larger type. An example of this would be converting a `byte` to a `short` because a `byte` is smaller than a `short`.

**Narrowing Casting** is when the compiler converts a larger type to a smaller type. An example of this would be converting a `double` to a `float` because a `double` is larger than a `float`.

### Implementation

Widening Casting

```java
// Widening Casting
int a = 10; // a is an int
double b = a; // a is now a double redeclared as b
```

Narrowing Casting

```java
// Narrowing Casting
double c = 10.0; // c is a double
int d = c; // c is now an int redeclared as d
```

Division casting (widening)

```java
// Division casting (widening)
// We use the `double` type because it is larger than the `int` type and can display correct decimal values
double e = 5 / 12;
System.out.println(e); // 0.0

double f = 5 / (double) 12; // casted to double
System.out.println(f); // 0.4166666666666667
```

Rounding casting (narrowing)

```java
// Rounding casting (narrowing)
double g = 7.1;
g=(int) (g + 0.2); // casted to int which rounds to nearest whole integer

System.out.println(g); // 7.0 because 7.1 + 0.2 = 7.3 and 7.3 is rounded down to 7
```

# Wrapper classes

### Definition

Wrapper classes provide a way to use primitive data types (`byte`, `long`, `float`, etc..) as objects.

Simple conversion table to show the difference between primitive and wrapper classes:

| Primitive Data Type | Wrapper Class |
| ------------------- | ------------- |
| byte                | Byte          |
| short               | Short         |
| int                 | Integer       |
| long                | Long          |
| float               | Float         |
| double              | Double        |
| boolean             | Boolean       |
| char                | Character     |

### Implementation

Invalid and results in error

```java
// Invalid because the `int` type is not a wrapper class and cannot be used as an object
ArrayList<int> listOfNumbers = new ArrayList<int>();
```

Valid and correct usecase for **wrapper classes**

```java
// Uses `Integer` object instead of `int` primitive type making declaration valid
ArrayList<Integer> listOfNumbers = new ArrayList<Integer>();
```

# Concatenation

### Definition

Concatenation is when you add two or more strings together in order to create a new string.

### Implementation

Basic concatenation

```java
String str = "Hello" + " " + "World";
System.out.println(str); // Hello World
```

`concat()` method

```java
String first="Paul ";
String last="Bokelman";
String fullName=first.concat(last);
System.out.println(fullName); //Paul Bokelman
```

Mixed types concatenation

```java
String str=69 + 420 + "Paul&Luca" + 21 + 4; // First two numbers are added together and then the string is concatenated
System.out.println(str); // 489Paul&Luca214
```

# Math class

### Definition

The class Math contains methods for performing simple numeric operations like the elementary exponential, logarithm, square root, and trigonometric functions.

### Implementation

Always import the `java.lang.Math` class to use `Math` class methods.

`Math.sqrt()`: Returns the correctly rounded positive square root of a double value.

```java
int v = 16;

double result = Math.sqrt(v);
System.out.println(result); // 4.0
```

`Math.random()`: Returns a double value with a positive sign, greater than or equal to 0.0 and less than 1.0.

```java
int max = 10;
int min = 1;
int range = max - min + 1;

int randomNumber = (int)(Math.random() * range) + min; // Generates a random integer between min and max

System.out.println(randomNumber); // Random integer between 1 and 10
```

# Compound Boolean Expression

### Definition

Conditional outputs based on result of two or more boolean expressions.

### Implementation

```java
boolean homeworkDone = true;
boolean dogWalked = true;
int grade = 92;

if (homeworkDone && dogWalked && grade >= 60) {
    // Because all conditions are true, this block of code will execute
    System.out.println("You're allowed to hangout with friends!");
} else {
    // If any of the conditions are false, this block of code will execute
    System.out.println("You're not allowed to hangout with friends...");
}
```

# Truth Tables

### Definition

A truth table has one column for each variable, one row for each possible combination of variable values, and a column that specifies the value of the function for that combination.

### Implementation

Table visulization for `&&` operator:

| A     | B     | A && B |
| ----- | ----- | ------ |
| True  | True  | True   |
| True  | False | False  |
| False | True  | False  |
| False | False | False  |

# De Morgan's Law

### Definition

Rule that says the inverse of a boolean expression is equivalent to the negation of the original expression.

### Implementation

`(a && b) == !a || !b` is equivalent to `!(a || b) == !a && !b`

# Comparing Numbers

### Definition

Use logical `==` operator or `equals()` method to compare numbers in Java.

- `==` operator compares two numbers and returns `true` if they are equal and `false` if they are not equal.

- `equals()` method compares two numbers and returns `true` if they are equal and `false` if they are not equal.

- `int` `!==` `double`
- `int` `!==` `Integer`
- `double` `!==` `Double`

### Implementation

variables

```java
int a = 10;
int b = 10;
double d = 10.0;
```

```java
if (a == b) {
    return true; // will eval to true because a and b are equal
}
```

```java
if (a == d) {
    return true; // will eval to false because a and d are not same data type
}
```

# Comparing Strings

### Definition

Use logical `==` operator or `equals()` method to compare strings in Java.

### Implementation

```java
int str1 = "Hello There";
int str2 = "Hello There";
int str3 = "HelloThere";
```

```java
if (str1 == str2) {
    return true; // will eval to true because str1 and str2 are equal
}
```

```java
if (str1 == str3 || str2 == str3) {
    return true; // will eval to false because str1 and str2 are not equal to str3
}
```

# Comparing Objects

### Definition

Use logical `==` operator or `equals()` method to compare objects in Java.

### Implementation

```java
Integer a = new Integer(1); // Wrapper class
Integer b = a; // Wrapper class

assertThat(a == b).isTrue();
```

# for loop, enhanced for loop

### Definition

Checks for certain conditions and then repeatedly executes a block of code as long as those conditions are met.

- `for` loop: Iterates over a collection of objects.
- `enhanced for (for each)` loop: Iterates over a collection of objects and allows you to access the elements in the collection.

### Implementation

for loop

```java
for (int i = 0; i < 10; i++) {
    System.out.println(i); // Prints 0 to 9
}
```

Enhanced for loop

```java
int[] numbers = {3, 9, 5, -5};

// for each loop (enhanced for loop)
for (int number: numbers) {
    System.out.println(number); // Prints 3, 9, 5, -5
}
```

# While loop versus do while loop

### Definition

A While Loop is used to repeat a specific block of code an unknown number of times, until a condition is met.

### Implementation

While Loop

```java
int i = 0;
while (i < 5) {
  System.out.println(i); // Prints 0, 1, 2, 3, 4
  i++;
}
```

Do/While loop

```java
int i = 0;
do {
  System.out.println(i); // Prints 0, 1, 2, 3, 4
  i++;
}
while (i < 5); // This condition is checked at the end of the loop
```

# Nested loops

### Definition

A loop inside of a loop is called a nested loop.

### Implementation

```java
for (int i = 1; i <= 5; ++i) {
    System.out.println("value i = " + i);
    for(int j = 1; j <=2; ++j) {
        System.out.println("value j = " + j);
    }
}
// Output:
// value i = 1
// value j = 1
// value j = 2
// value i = 2
// value j = 1
// value j = 2
// value i = 3
// value j = 1
// value j = 2
// value i = 4
// value j = 1
// value j = 2
// value i = 5
// value j = 1
// value j = 2
```

# Big O notation

### Definition

Mathematical notation that describes the limiting behavior of a function when the argument tends towards a particular value or infinity.

### Implementation

```java
// polynomial time (O(n^p))
for (int i = 1; i <= n; i++) {
    for(int j = 1; j <= n; j++) {
        System.out.println("Hey - I'm busy looking at: " + i + " and " + j);
    }
}

// O(n^3) algorithm
```

# Creating a Class/Naming Conventions

### Definition

Class names should be written in PascalCase.

- Class names should be descriptive.
- Class names should be short.
- Class names should be meaningful.

### Implementation

Incorrect convention

```java
public class my_special_class {
    ...
}
```

Correct convention

```java
public class MySpecialClass {
  ...
}
```

# Constructor
### Definition
A Java constructor is special method that is called when an object is instantiated. In other words, when you use the new keyword. The purpose of a Java constructor is to initializes the newly created object before it is used. ... A Java class constructor initializes instances (objects) of that class.

### Implementation
```java
// Constructors
Data d = new Data(); // this is a  constructor created under the type of Data under the name "d"
```
# Accessor Methods
### Definition
An Accessor method is commonly known as a get method or simply a getter. A property of the object is returned by the accessor method. They are declared as public. A naming scheme is followed by accessors, in other words they add a word to get in the start of the method name. They are used to return the value of a private field. The same data type is returned by these methods depending on their private field.

### Implementation
```java
// Accessor Methods
private int number;  
    public int getNumber() {  
        return number;  
    }  
    public void setNumber(int newNumber) {  
        number = newNumber;  
    }  
```
# Mutator Methods
### Definition
A Mutator method is commonly known as a set method or simply a setter. A Mutator method mutates things, in other words change things. It shows us the principle of encapsulation. They are also known as modifiers. They are easily spotted because they started with the word set. They are declared as public. Mutator methods do not have any return type and they also accept a parameter of the same data type depending on their private field. After that it is used to set the value of the private field.

### Implementation
```java
// Accessor Methods
private int Age;  
    public int getAge() {  
        return this.Age;  
    }  
    public void set Age(int Age) {  
        this.Age = Age;  
    } 
```
# Static Variables
### Definition
When a variable is declared as static, then a single copy of the variable is created and shared among all objects at the class level. Static variables are, essentially, global variables. All instances of the class share the same static variable.

### Implementation
```java
class Test
{
    // static variable
    static int a = m1();
```
# Static Methods
### Definition
When a method is declared with the static keyword, it is known as the static method. The most common example of a static method is the main( ) method. As discussed above, Any static member can be accessed before any objects of its class are created, and without reference to any object. Methods declared as static have several restrictions: 

### Implementation
```java
// static method
    static void m1()
    {
        a = 20;
        System.out.println("from m1");
```
# This Keyword
### Definition
This keyword in Java is a reference variable that refers to the current object of a method or a constructor. The main purpose of using this keyword in Java is to remove the confusion between class attributes and parameters that have the same name.

### Implementation
```java
class Account{
int a;
int b;

 public void setData(int a ,int b){
 this.a =a;
 this.b =b;
 }
```
# Main Method
### Definition
Java main method is the entry point of any java program. Its syntax is always public static void main(String[] args). You can only change the name of String array argument, for example you can change args to myStringArgs.

### Implementation
```java
public static void main(String[] args){
// Code you would like to run straight out the gate of a program
}
```
# Inheritance/Extends Keyword
### Definition
Inheritance in Java is a concept that acquires the properties from one class to other classes; for example, the relationship between father and son. 

The extends keyword extends a class and is an indicator that a class is being inherited by another class. When you say class B extends a class A, it means that class B is inheriting the properties(methods, attributes) from class A. Here, class A is the superclass or parent class and class B is the subclass or child class.

### Implementation
```java
class​ superclass 
{ 
 // superclass data variables 
 // superclass member functions 
} 
class​ subclass ​extends​ superclass 
{ 
 // subclass data variables 
 // subclass member functions 
}
```
# Subclass constructor/Super Keyword
### Definition
The super keyword in java is a reference variable that is used to refer parent class objects.  The keyword “super” came into the picture with the concept of Inheritance. It is majorly used in the following contexts:

### Implementation
```java
class Person
{
    Person()
    {
        System.out.println("Person class Constructor");
    }
}
  
/* subclass Student extending the Person class */
class Student extends Person
{
    Student()
    {
        // invoke or call parent class constructor
        super();
```
# Overloading a method/Same name different parameters
### Definition
Overloading allows different methods to have the same name, but different signatures where the signature can differ by the number of input parameters or type of input parameters or both. Overloading is related to compile-time (or static) polymorphism.

### Implementation
```java
class Demo {
    public void show(int x)
    {
        System.out.println("In int" + x);
    }
    public void show(String s)
    {
        System.out.println("In String" + s);
    }
    public void show(byte b)
    {
        System.out.println("In byte" + b);
    }
}
```
# Overriding a method/Same signature of a method
### Definition
Overriding is a feature that allows a subclass or child class to provide a specific implementation of a method that is already provided by one of its super-classes or parent classes. When a method in a subclass has the same name, same parameters or signature, and same return type(or sub-type) as a method in its super-class, then the method in the subclass is said to override the method in the super-class.

### Implementation
```java
class Parent {
    void show()
    {
        System.out.println("Parent's show()");
    }
}
  
// Inherited class
class Child extends Parent {
    // This method overrides show() of Parent
    @Override
    void show()
    {
        System.out.println("Child's show()");
    }
}
```
# Abstract Class/Abstract Method
### Definition
An abstract class is a class that is declared abstract—it may or may not include abstract methods. Abstract classes cannot be instantiated, but they can be subclassed.

An abstract method is a method that is declared without an implementation (without braces, and followed by a semicolon),

### Implementation
```java
public abstract class GraphicObject {
   // declare fields
   // declare nonabstract methods
   abstract void draw();
}
```
# Object superclass methods: toString(), compare(), clone()
### Definition
The Object class, in the java.lang package, sits at the top of the class hierarchy tree. Every class is a descendant, direct or indirect, of the Object class. Every class you use or write inherits the instance methods of Object. You need not use any of these methods, but, if you choose to do so, you may need to override them with code that is specific to your class. The methods inherited from Object that are discussed in this section are

An abstract method is a method that is declared without an implementation (without braces, and followed by a semicolon),

### Implementation
```java
System.out.println(firstBook.toString()); // Use of toString to display a text representation of an object, such as an instance of Book
```
```java
aCloneableObject.clone(); // Use of the clone() method to create a copy from an existing object
```
```java
public int compare(Object obj1, Object obj2); // Use of the compare() method in order to compare obj1 and obj2
```
# Late binding of object
### Definition
 Method Overriding is an example of late binding as in overriding both parent and child classes have same method and in this case the type of the object determines which method is to be executed. The type of object is determined at the run time so this is known as dynamic binding.

### Implementation
```java
class Human{
   //Overridden Method
   public void walk()
   {
       System.out.println("Human walks");
   }
}
class Demo extends Human{
   //Overriding Method
   public void walk(){
       System.out.println("Boy walks");
   }
```
# Polymorphism
### Definition
Polymorphism uses methods from another class to perform different tasks. This allows us to perform a single action in different ways.
### Implementation
```java
class Animal {
  public void animalSound() {
    System.out.println("The animal makes a sound");
  }
}

class Pig extends Animal {
  public void animalSound() {
    System.out.println("The pig says: wee wee");
  }
}

class Dog extends Animal {
  public void animalSound() {
    System.out.println("The dog says: bow wow");
  }
}
```