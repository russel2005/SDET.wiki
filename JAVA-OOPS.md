### JAVA
* Modifier	Visibility outside of the class
* `Private`	None
* `Default`	Classes in the package
* `Protected`	Classes in the package + subclass in/out side of the package
* `Public`	All access

### 1)	What is OPPS concept?
* a.	Object-Oriented
* b.	Inheritance
* c.	Encapsulation
* d.	Polymorphism
* e.	Abstraction
### 2)	What are the types of polymorphism?
**Two types in java**
* a.	`Compile time` polymorphism (`Static binding`)  **`Method overloading`**
* b.	`Runtime` polymorphism (`Dynamic binding`)     **`Method overriding`**
* **method overloading:** a class having multiple methods with same name but different parameters.
* **method Overriding:** is a feature that allows a subclass/child class to provide a specific implementation of a method that is already provided by one of its super/parent classes.

* url: `https://www.softwaretestingmaterial.com/method-overloading-in-java/`
* url: `https://www.softwaretestingmaterial.com/method-overriding-in-java/`
### 3)	What is Inheritance? 
The ability to reuse code is the main advantage of inheritance. Java doesn’t have multiple inheritance.
### 4)	What is Abstract method?
* Method that is declared without an implementation. An abstract class can have both “Abstract” methods and “non-abstract” methods that are a
### 5)	What is Encapsulation?
* Encapsulation in Java is a mechanism of wrapping the data (variables) and code acting on the data (methods) together as a single unit. ... Declare the variables of a class as private. Provide public setter and getter methods to modify and view the variables values.
### 6)	What do mean by interface?
* Multiple inheritance can’t be achieved in java. To overcome this problem interface concept is introduced. Ex.
* `Public abstract interface IManupulation{`
* `Public abstract void add();`
* `Public abstract void subtract();}`
### 7)	What is an Object and what is Class?
* An object is an instance of a class.
* A class is a template or blueprint from which object are created.
### **Threadsafe vs Synchronized**
* **Thread safe** means that a method or class instance can be used by multiple threads at the same time without any problems occurring. 
* **Synchronized** means only one thread can operate at single time.
## 1) ### * **Array   VS   ArrayList**
* **Array:**
1. Array contain both **primitive** & **object**
1. **Can’t change the length** after creating the Array object. length
* **ArrayList:**
1. Support only **object**
1. ArrayList is **dynamic in size & Collection class. Size()**

## 2) ### * **ArrayList   VS LinkedList**
* **ArrayList:**
1. ArrayList **search operation** is pretty fast compared to the linkedlist. It’s elements can be directly by using **get** and **set** methods.
1. ArrayList is better for storing and accessing data.
* **LinkedList**
1. On **add** and **remove** is better than Arraylist, but worse on get and set methods.
1. LinkedList is **better for Manipulating** data.

## 3) ### * **HashMap	  VS   Hashtable**
* **HashMap**
* 1) HashMap is **non synchronized**. It is not-thread safe and can't be shared between many threads without proper synchronization code.
* 2) HashMap **allows one null key** and **multiple null values**.
* 3) HashMap is **fast**.
* **Hashtable**
* 1) Hashtable is **synchronized**. It is thread-safe and can be shared with many threads.
* 2) Hashtable **doesn't allow any null key or value**.
* 3) Hashtable is **slow**.
* Note: HashMap and Hash table both implement MAP interface

## 4) ### * **HashMap    VS    HashSet**
* **HashMap**
1. HashMap permits **single null key** and **any number of null values**.
1. HashMap **does not allow duplicate keys** however it allows to have duplicate values
1. HashMap is **non synchronized**. It is not **thread-safe**
* **HashSet**
1. HashSet permits to have a **single null value**.
1. HashSet **doesn't allow duplicate**.

## 5) ### * **Abstract class    VS    Interface**
* **Abstract class:**
1. Have abstract and non abstract methods. Extends one abstract class
1. Final, non-final, static, non-static variables
1. Doesn’t support multiple inheritance
1. Can have constructor
* **Interface:**
1. Only abstract methods. Can have default and static methods.  Implements multiple interfaces.
1. Only static and final variables.
1. Supports multiple inheritance.
1. Can’t have constructor.

## 6) ### * **HashSet     VS     LinkedHashSet   VS   TreeSet**
* **HashSet:**
1.  Doesn’t maintain any order of elements 
1.  equals(), hashCode() methods to compare
1.  Allows max one null
* **LinkedHasgSet:**
1. Maintains insertion order or elements
1. equals(), hashCode() methods to compare
1. Also allows max one null
* **TreeSet**
1. elements placed in natural ascending order, Use: want to sort the elements according to some comparative.
1. compare(), compareTo() methods to compare	
1. Null doen’t alow, it throws NullPointerException.

### 7)Singleton Design Pattern: // constructor as private, private static instance/obj
* `Class Singleton {`
*     `private static Singleton obj = null;`
*     `private Singleton() {}`
*     `public static Singleton getInstance(){`
*         `if (obj == null) `
*             `obj = new Singleton(); `
*           `return obj; `
*     `} `
* `} `
Note: Real example: JDBC Singleton: `https://www.javatpoint.com/singleton-design-pattern-in-java`

### 8)	Equal() vs ==
* == > used for memory address comparison. Or object references.
* Equal() > used for comparing obj value or string value.
### 9) SWAP two int without temp variable. 
* `Int x=10, y=5;`
//code to swap ‘x’ and ‘y’
* `x = x + y;` //x now becomes 15
* `y = x - y;` //y now becomes 10
* `x = x - y;` //x now becomes 5

### 10) Can we execute a program without main() method?
* Yes, with static block and it is executed before main method at the time of class loading.

### 11) Can you Overload or Override main method in Java?
* main method can be overloaded but cannot be overridden in Java. Simply because it’s a static method.

### 12) How many ways to create the string obj?
1. string literal, 
1. by new keyword

### 13) What is static binding vs dynamic binding?
* Static binding type of object is determined at compile time and dynamic determined at run-time.

### 14) What is Blank or uninitialized final variable and when is initialize?
* Not initialized at the time of declaration, it can be initialized only in constructor.
* `Class Test{`
* 	`Final int i;`
* `Test(int i){`
* `i=x;`
* `}}`

### 15) Can i declare a static variable inside static member function in Java?
* No, cannot declare variable as static inside a method

### 16) Can a class have an interface and can an interface have a class?
* Yes, it is known as nested interface,
* Yes, if we define a class inside the interface, java compiler creates a static nested class.

### 17) What is garbage collection and gc() ?
* Garbage collection is a process of destroy the runtime unused objects. It is performed for memory management.
* Gc() is a daemon thread and it is used to send request to JVM to perform garbage collection. 

### 18) What is static blank final variable and when is initialize?
* Static final variable not initialized at the time of declaration, it can be initialized only in static block.
 `public class Employee {`
     `final static double salary;`
     `static`
     `{`
       `salary = 999.99;`
     `}`
     `public static void main(String[] args){`
        `system.out.println(Employee.salary);`
     `}`
 `}`

### 19) String Constant Pool, Heap memory, String literal
The Java string constant pool is an area in heap memory where Java stores literal string values. 
**String Literal**
 *  `String str = “GeeksForGeeks”;`
**String Object**
 * ` String str = new String(“GeeksForGeeks”);`

### 20) Why String objects are immutable in java?
Because java uses the concept of string literal. Suppose there are 5 reference variables, all refer to one object “name”.  if one reference variable changes the value of the object, it will be affected by all the reference variables, that’s why string objects are immutable. The String objects are cached in the String pool, and it makes the String immutable.

### 21) What is upcasting?
When reference variable of Parent class refers to child class.
* `Class A{}`
* `Class B extends A{}`
* `A a = new B();` //upcasting

### 22) What is final vs finally vs finalize?
**Final:** is a keyword, final can be variable, method and class. 
1. •	final variable   You can’t change the value, create constant variable. 
1. •	final method  can’t overridden, 
1. •	final class  prevent inheritance.
* **Finally:** finally block is used in exception handling, finally block is always executed.
* **Finalize:** finalize() method is used in garbage collection. Finalize() method is invoked just before the object is garbage collected. It used for cleanup processing.

### 23) What is the difference between String s = "test" and String s = new String("test")?
In general, `String s = "Test"` is more efficient to use than `String s = new String("Test")`.
In the case of `String s = "Test"`, a String with the value “Test” will be created in the String pool. If another String with the same value is then created (e.g., `String s2 = "Test"`), it will reference this same object in the String pool.
However, if you use `String s = new String("Test")`, in addition to creating a String with the value "Test" in the String pool, that String object will then be passed to the constructor of the String Object (i.e., `new String("Test"`)) and will create another String object (not in the String pool) with that value. Each such call will therefore create an additional String object (e.g., `String s2 = new String("Test")` would create an addition String object, rather than just reusing the same String object from the String pool).

### 24) Heap Memory divided into 3 portions:
* **Young generation:** stores objects which have a short life. It has two category: Eden space & Survivor space.
* **Old generation:** which have survived many garbage collection cycles and still being referenced.
* **Permanent generation:** Stores metadata about the program. Ex: run-time String constant pool
