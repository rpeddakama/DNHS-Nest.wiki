_All terms have definition and implementation._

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