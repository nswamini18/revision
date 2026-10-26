# Java Interview Preparation Guide

A complete, example-driven guide from the basics (JDK, JRE, JVM) to collections, multithreading and modern Java features.

> **Version note:** LTS (Long-Term Support) releases are Java 8, 11, 17, 21 and 25. JDK 25 is the latest LTS (September 2025). Features below are tagged with the version that introduced them where it matters for interviews.

---

## Table of Contents

1. [Java Basics: What Java Is, JDK, JRE, JVM](#1-java-basics)
2. [Features of Java](#2-features-of-java)
3. [Platform Independence and Compilation Flow](#3-platform-independence-and-compilation-flow)
4. [Data Types and Variables](#4-data-types-and-variables)
5. [Keywords and Important Differences](#5-keywords-and-important-differences)
6. [Memory Management: Stack, Heap, Metaspace](#6-memory-management)
7. [Garbage Collection and Types of GC](#7-garbage-collection)
8. [Classes and Objects](#8-classes-and-objects)
9. [Constructors, `this`, `super`](#9-constructors-this-super)
10. [OOP Pillars](#10-oop-pillars)
11. [Overloading vs Overriding](#11-overloading-vs-overriding)
12. [Abstract Class vs Interface](#12-abstract-class-vs-interface)
13. [Packages, Access Modifiers, APIs](#13-packages-access-modifiers-apis)
14. [`==` vs `equals()` and `hashCode()`](#14--vs-equals-and-hashcode)
15. [String, StringBuilder, StringBuffer](#15-string-stringbuilder-stringbuffer)
16. [Wrapper Classes, Autoboxing and Unboxing](#16-wrapper-classes-autoboxing-and-unboxing)
17. [Enum](#17-enum)
18. [Exception Handling](#18-exception-handling)
19. [`final`, `finally`, `finalize`](#19-final-finally-finalize)
20. [Collections Framework](#20-collections-framework)
21. [Fail-Fast vs Fail-Safe Iterators](#21-fail-fast-vs-fail-safe)
22. [Comparable vs Comparator](#22-comparable-vs-comparator)
23. [Generics](#23-generics)
24. [Multithreading and Concurrency](#24-multithreading-and-concurrency)
25. [Java 8+ Features: Lambda, Streams, Optional, Records and more](#25-java-8-modern-features)
26. [I/O, Serialization, Reflection, Annotations](#26-io-serialization-reflection-annotations)
27. [Inner Classes, Immutability, Cloning, Misc](#27-inner-classes-immutability-cloning-misc)
28. [Design Patterns and SOLID (Quick Reference)](#28-design-patterns-and-solid)
29. [Rapid-Fire Interview Questions](#29-rapid-fire-interview-questions)
30. [Common Coding Questions](#30-common-coding-questions)

---

## 1. Java Basics

### What is Java?

Java is a **high-level, class-based, object-oriented, general-purpose programming language** created by James Gosling at Sun Microsystems (released 1995, now owned by Oracle). Its design goal is **"Write Once, Run Anywhere" (WORA)**: you compile source code once to bytecode and run it on any machine that has a JVM.

### JDK vs JRE vs JVM

```
+-----------------------------------------------------------+
| JDK  (Java Development Kit)                               |
|   javac, jar, javadoc, jdb, jshell, jlink, jcmd ...       |
|   +---------------------------------------------------+   |
|   | JRE  (Java Runtime Environment)                   |   |
|   |   Java class libraries (java.lang, java.util ...) |   |
|   |   +-------------------------------------------+   |   |
|   |   | JVM  (Java Virtual Machine)               |   |   |
|   |   |  Class Loader | Runtime Data Areas |      |   |   |
|   |   |  Execution Engine (Interpreter, JIT, GC)  |   |   |
|   |   +-------------------------------------------+   |   |
|   +---------------------------------------------------+   |
+-----------------------------------------------------------+
```

| Component | Full form | Purpose | Contains |
|---|---|---|---|
| **JVM** | Java Virtual Machine | Runs bytecode; provides memory management, GC, security | Class loader, memory areas, execution engine |
| **JRE** | Java Runtime Environment | Everything needed to **run** Java apps | JVM + core libraries |
| **JDK** | Java Development Kit | Everything needed to **develop** Java apps | JRE + compiler (`javac`) + dev tools |

Key points interviewers love:

- JVM is **platform dependent** (different JVM for Windows, Linux, macOS), but bytecode is **platform independent**.
- JVM is a *specification*; implementations include HotSpot (Oracle/OpenJDK), OpenJ9, GraalVM.
- Since Java 11, Oracle no longer ships a standalone JRE download; use the JDK or build a custom runtime with `jlink`.

### JVM Architecture

1. **Class Loader Subsystem** loads, links (verify, prepare, resolve) and initializes classes.
   - *Bootstrap* loader: loads core classes (`java.base`).
   - *Platform* loader (formerly Extension): platform modules.
   - *Application* (System) loader: classes from the classpath.
   - **Parent delegation model:** a loader first asks its parent to load a class, and only loads it itself if the parent can't.
2. **Runtime Data Areas**: Method Area/Metaspace, Heap, Stack (per thread), PC Register (per thread), Native Method Stack (per thread).
3. **Execution Engine**: Interpreter, **JIT compiler** (C1 and C2 tiers, converts hot bytecode to native code), Garbage Collector.
4. **JNI (Java Native Interface)** and native libraries.

---

## 2. Features of Java

| Feature | Meaning |
|---|---|
| **Simple** | Syntax derived from C/C++ without pointers, operator overloading, multiple inheritance of classes |
| **Object-Oriented** | Everything (except primitives) is an object; supports encapsulation, inheritance, polymorphism, abstraction |
| **Platform Independent** | Bytecode runs on any JVM |
| **Robust** | Strong type checking, exception handling, automatic memory management |
| **Secure** | No explicit pointers, bytecode verifier, security manager (deprecated for removal), sandboxing |
| **Multithreaded** | Built-in thread support (`Thread`, `java.util.concurrent`) |
| **Portable** | Primitive sizes are fixed regardless of platform (`int` is always 32 bits) |
| **High performance** | JIT compilation, adaptive optimization |
| **Distributed** | Networking APIs (`java.net`), RMI |
| **Dynamic** | Classes loaded at runtime, reflection |
| **Automatic Garbage Collection** | Developer doesn't free memory manually |

**Is Java 100% object-oriented?** No. It has 8 primitive types that are not objects, and `static` members belong to classes, not objects.

**Why no pointers?** Security and simplicity. References exist, but you cannot do pointer arithmetic.

**Why no multiple inheritance of classes?** To avoid the **diamond problem** (ambiguity when two parents define the same method). Multiple inheritance of *type* is allowed through interfaces.

---

## 3. Platform Independence and Compilation Flow

```
Hello.java --(javac)--> Hello.class (bytecode) --(JVM)--> machine code
   source                  portable                       platform specific
```

```java
public class Hello {
    public static void main(String[] args) {
        System.out.println("Hello, Java!");
    }
}
```

```bash
javac Hello.java   # produces Hello.class
java Hello         # JVM loads and runs it
```

- **Compiled and interpreted:** `javac` compiles to bytecode; the JVM interprets it and the JIT compiles frequently used ("hot") code to native code.
- **Platform independent** = bytecode is the same everywhere. **Platform dependent** = JVM and native code.
- **Why is `main` `public static void`?**
  - `public`: JVM must call it from outside the class.
  - `static`: JVM calls it without creating an object.
  - `void`: no return value to the JVM.
  - `String[] args`: command-line arguments.
  (Java 25 finalized *instance main methods* and compact source files, so small programs can omit `public static` and the class wrapper, but the classic form is still the interview standard.)

---

## 4. Data Types and Variables

### Primitive Data Types (8)

| Type | Size | Default | Range / Notes |
|---|---|---|---|
| `byte` | 8 bit | 0 | -128 to 127 |
| `short` | 16 bit | 0 | -32,768 to 32,767 |
| `int` | 32 bit | 0 | about -2.1 billion to 2.1 billion |
| `long` | 64 bit | 0L | use `L` suffix: `10000000000L` |
| `float` | 32 bit | 0.0f | use `f` suffix; ~7 decimal digits |
| `double` | 64 bit | 0.0d | ~15 decimal digits (default for decimals) |
| `char` | 16 bit | `'\u0000'` | unsigned UTF-16 code unit, 0 to 65535 |
| `boolean` | JVM dependent | false | `true` / `false` only |

**Non-primitive (reference) types:** classes, interfaces, arrays, enums, records, Strings. Default value is `null`.

### Types of Variables

```java
public class VariableDemo {
    static int count = 0;      // 1. STATIC (class) variable: one copy per class, in Metaspace/heap
    int id;                    // 2. INSTANCE variable: one copy per object, lives in heap

    void show() {
        int local = 10;        // 3. LOCAL variable: inside method, lives on the stack, no default value
        System.out.println(local + id + count);
    }
}
```

| | Local | Instance | Static |
|---|---|---|---|
| Declared | Inside method/block/constructor | Inside class, outside methods | Inside class with `static` |
| Memory | Stack | Heap (inside object) | Class-level data (static storage; reference types point to heap objects) |
| Default value | **None** (must initialize) | Yes (0, null, false) | Yes |
| Scope | Block | Object lifetime | Class lifetime |
| Access modifiers | Not allowed | Allowed | Allowed |

### Type Casting

```java
// Widening (implicit, safe):   byte -> short -> int -> long -> float -> double
int i = 100;
double d = i;                  // 100.0

// Narrowing (explicit, may lose data)
double pi = 3.99;
int x = (int) pi;              // 3 (truncates, does not round)

int big = 130;
byte b = (byte) big;           // -126 (overflow wraps around)
```

- `char` + `int` arithmetic is promoted to `int`.
- `short s = 1; s = s + 1;` **does not compile** (result is `int`), but `s += 1;` compiles (compound assignment includes an implicit cast).
- `var` (Java 10+): local variable type inference: `var list = new ArrayList<String>();` (only for locals, still statically typed).

### Pass by Value

Java is **always pass-by-value**. For objects, the *value of the reference* is copied.

```java
static void change(StringBuilder sb, int n) {
    sb.append(" World");   // modifies the same object: caller sees it
    sb = new StringBuilder("New"); // reassigns local copy only
    n = 99;                // does not affect caller
}
```

### Operators worth remembering

- `i++` (post) vs `++i` (pre).
- `>>` signed right shift, `>>>` unsigned right shift.
- `&&` and `||` short-circuit; `&` and `|` do not.
- Integer division: `5 / 2 = 2`, `5 % 2 = 1`, `-5 % 2 = -1`.
- Floating point: `0.1 + 0.2 != 0.3`. Use `BigDecimal` for money.

---

## 5. Keywords and Important Differences

Java has about 50 reserved keywords (`class`, `public`, `static`, `final`, `abstract`, `synchronized`, `volatile`, `transient`, `native`, `strictfp`, `throws`, `instanceof`, `assert`, ...). `true`, `false`, `null` are reserved literals. `goto` and `const` are reserved but unused.

### `static`

Belongs to the class, not objects. Applies to variables, methods, blocks, nested classes and imports.

```java
class Counter {
    static int total;                 // shared
    static { total = 10; }            // static block: runs once when class is loaded
    static void print() { System.out.println(total); } // cannot use 'this' or instance members directly
}
```

- Static methods **cannot be overridden** (they can be *hidden*).
- Static methods can't access instance members directly.
- Initialization order: static blocks, then instance init blocks, then constructor.

### `this` vs `super`

| `this` | `super` |
|---|---|
| Refers to the current object | Refers to the immediate parent class part of the object |
| `this.x` resolves shadowed fields | `super.x` accesses hidden parent field |
| `this(...)` calls another constructor of same class | `super(...)` calls parent constructor |
| Cannot be used in static context | Cannot be used in static context |

Both `this(...)` and `super(...)` must be the **first statement** in a constructor (Java 22+ relaxed this for statements that don't reference the instance, finalized as *flexible constructor bodies* in Java 25), and you can't use both in the same constructor.

### Other keywords

| Keyword | Use |
|---|---|
| `abstract` | Class that can't be instantiated / method without body |
| `final` | Constant / non-overridable / non-inheritable (see section 19) |
| `synchronized` | Mutual exclusion lock on method or block |
| `volatile` | Guarantees visibility and ordering of a variable across threads (not atomicity) |
| `transient` | Excluded from serialization |
| `native` | Method implemented in C/C++ via JNI |
| `strictfp` | Strict floating-point (redundant since Java 17, all FP is strict) |
| `instanceof` | Type check (pattern matching since Java 16: `if (o instanceof String s)`) |
| `assert` | Debug assertion, disabled by default (`-ea` to enable) |
| `throw` / `throws` | Throw an exception / declare it in signature |
| `interface` / `implements` / `extends` | Type relationships |

### `throw` vs `throws`

| `throw` | `throws` |
|---|---|
| Statement that actually throws an exception object | Declaration in method signature |
| `throw new IllegalStateException("x");` | `void read() throws IOException` |
| One exception at a time | Can list several, comma-separated |

---

## 6. Memory Management

```
JVM Memory
|
+-- Heap (shared by all threads)
|     +-- Young Generation: Eden + Survivor S0 + S1
|     +-- Old (Tenured) Generation
|     +-- String Pool lives here (since Java 7)
|
+-- Metaspace (native memory, replaced PermGen in Java 8): class metadata, static fields' metadata, constant pool
|
+-- Per-thread
      +-- Stack (frames: local vars, operand stack, return address)
      +-- PC Register
      +-- Native Method Stack
```

### Stack vs Heap

| | Stack | Heap |
|---|---|---|
| Stores | Method frames, local primitives, **references** to objects | **Objects**, instance variables, arrays |
| Scope | One stack per thread | Shared by all threads |
| Allocation | Automatic, LIFO, very fast | Dynamic, slower |
| Cleanup | When method returns (frame popped) | Garbage Collector |
| Size | Small (`-Xss`, default ~1 MB) | Large (`-Xms` / `-Xmx`) |
| Error when full | `StackOverflowError` (e.g., infinite recursion) | `OutOfMemoryError: Java heap space` |
| Thread safety | Inherently thread safe (private) | Needs synchronization |

```java
void demo() {
    int a = 5;                       // 'a' on stack
    Person p = new Person("Asha");   // 'p' (reference) on stack, Person object on heap
}
```

### Other memory facts

- **Metaspace** (Java 8+) replaced PermGen; it uses native memory and grows dynamically (`-XX:MaxMetaspaceSize`). Error: `OutOfMemoryError: Metaspace`.
- **String Pool (String Intern Pool):** a cache of string literals in the heap. `String s = "hi"` reuses pooled instance; `new String("hi")` always creates a new heap object.
- **Escape analysis:** the JIT may allocate non-escaping objects on the stack or eliminate allocation entirely (scalar replacement).
- **Memory leak in Java:** unreachable objects are collected, but objects that are still *referenced* yet never used (static collections, unclosed resources, listeners, `ThreadLocal`s) leak.

### Reference Types (relevance to GC)

| Type | Collected when | Use |
|---|---|---|
| Strong (`Object o = new Object()`) | Never while reachable | Normal references |
| `SoftReference` | Memory is low | Memory-sensitive caches |
| `WeakReference` | Next GC when only weakly reachable | `WeakHashMap`, canonicalizing maps |
| `PhantomReference` | After finalization, before memory reclaimed | Cleanup actions (alternative to `finalize`) |

---

## 7. Garbage Collection

**Garbage Collection (GC)** automatically reclaims memory of objects that are no longer reachable from **GC roots** (stack variables, static fields, active threads, JNI references).

### Generational Hypothesis

Most objects die young, so the heap is split:

1. **Young Generation** (Eden + 2 Survivor spaces): new objects allocated in Eden. **Minor GC** copies survivors to a Survivor space; objects have an *age* counter.
2. **Old Generation:** objects that survive enough minor GCs (tenuring threshold) are promoted. **Major/Full GC** cleans it.

```
new Object() --> Eden --(minor GC)--> Survivor S0 <-> S1 --(age threshold)--> Old Gen
```

### Basic Algorithms

- **Mark and Sweep:** mark reachable objects, sweep unmarked ones (causes fragmentation).
- **Mark-Sweep-Compact:** also compacts live objects to remove fragmentation.
- **Copying:** copy live objects to a new space (used for young gen).
- **Stop-The-World (STW):** application threads pause during some GC phases.

### Types of Garbage Collectors

| Collector | Flag | Characteristics | Best for |
|---|---|---|---|
| **Serial GC** | `-XX:+UseSerialGC` | Single-threaded, STW | Small apps, single core, containers with tiny heaps |
| **Parallel GC** (Throughput) | `-XX:+UseParallelGC` | Multi-threaded young and old collections, STW. Default in Java 8 | Batch jobs where throughput matters more than pauses |
| **CMS** (Concurrent Mark Sweep) | removed in Java 14 | Low pause, mostly concurrent, fragmentation | Historical, deprecated in 9 |
| **G1 GC** (Garbage First) | `-XX:+UseG1GC` | Heap split into regions; collects regions with most garbage first; predictable pauses (`-XX:MaxGCPauseMillis`). **Default since Java 9** | General purpose, medium to large heaps |
| **ZGC** | `-XX:+UseZGC` | Concurrent, very low latency (sub-millisecond pauses), scales to multi-TB heaps. Generational mode since Java 21; generational is the only mode in newer versions | Latency-critical services, huge heaps |
| **Shenandoah** | `-XX:+UseShenandoahGC` | Concurrent compaction, low pauses (not in all Oracle builds; in OpenJDK builds) | Low latency |
| **Epsilon** | `-XX:+UseEpsilonGC` | No-op collector: allocates but never reclaims | Performance testing, short-lived jobs |

Interview tips:

- "Which GC is default?" **Java 8: Parallel GC. Java 9+: G1.** (Note: on small machines (<2 CPUs or <1792 MB RAM) the JVM selects Serial.)
- "Can we force GC?" `System.gc()` is only a *request*; the JVM may ignore it.
- GC logging: `-Xlog:gc*` (Java 9+).
- Typical heap flags: `-Xms512m -Xmx2g`, `-XX:NewRatio`, `-XX:SurvivorRatio`.
- Tools: `jstat`, `jmap`, `jcmd`, VisualVM, JConsole, Java Flight Recorder, Eclipse MAT for heap dumps.

### `finalize()` and Cleaners

`Object.finalize()` runs before an object is collected, but it is **unreliable, slow, and deprecated for removal since Java 18**. Use `try-with-resources` (`AutoCloseable`) or `java.lang.ref.Cleaner`.

---

## 8. Classes and Objects

- **Class:** a blueprint/template defining state (fields) and behavior (methods). It is a logical entity.
- **Object:** an instance of a class, created at runtime with `new`; it occupies heap memory. It has **state**, **behavior** and **identity**.

```java
public class Car {                       // class
    private String model;                // state
    private int speed;

    public Car(String model) {           // constructor
        this.model = model;
    }

    public void accelerate(int by) {     // behavior
        speed += by;
    }
}

Car c1 = new Car("Tesla");               // object
Car c2 = c1;                             // c2 and c1 reference the SAME object
Car c3 = new Car("Tesla");               // different object
```

Ways to create objects: `new`, `Class.forName(...).getDeclaredConstructor().newInstance()`, `clone()`, deserialization, factory methods. 

**What happens on `new Car("Tesla")`?** The class is loaded (if needed) -> memory allocated in heap -> fields set to defaults -> instance initializers and constructor run -> reference returned.

**Anonymous object:** `new Car("X").accelerate(10);` (no reference kept).

**Class vs Object (summary)**

| Class | Object |
|---|---|
| Blueprint / template | Real instance |
| No memory for instance data until instantiated | Occupies heap memory |
| Declared once | Many can be created |
| Declared with `class` | Created with `new` |

---

## 9. Constructors, `this`, `super`

A **constructor** initializes a new object. It has the **same name as the class**, **no return type**, and is called automatically by `new`.

| Type | Description |
|---|---|
| **Default** | Compiler-supplied no-arg constructor if you define none |
| **No-arg** | Written explicitly |
| **Parameterized** | Takes arguments |
| **Copy constructor** | Takes object of same class (user-written; Java has no built-in) |

```java
class Employee {
    String name; int age;

    Employee() { this("Unknown", 0); }              // constructor chaining with this(...)
    Employee(String name, int age) { this.name = name; this.age = age; }
    Employee(Employee e) { this(e.name, e.age); }   // copy constructor
}

class Manager extends Employee {
    Manager() { super("Boss", 40); }                // calls parent constructor
}
```

Rules to memorize:

- If you write **any** constructor, the compiler does **not** add the default one.
- Constructors are **not inherited** and **cannot be** `static`, `final`, `abstract`, or `synchronized`.
- Constructors can be overloaded but not overridden.
- A child constructor implicitly calls `super()` first; if parent has no no-arg constructor, you must call `super(args)` explicitly.
- A constructor can be `private` (Singleton, utility classes, factory pattern).
- **Order of initialization:** parent static -> child static -> parent instance init + constructor -> child instance init + constructor.

---

## 10. OOP Pillars

### 1. Encapsulation
Binding data and the methods that operate on it into one unit, and **hiding internal state** using `private` fields with public getters/setters.

```java
public class Account {
    private double balance;                           // hidden
    public double getBalance() { return balance; }
    public void deposit(double amt) {
        if (amt <= 0) throw new IllegalArgumentException("Invalid amount");
        balance += amt;                               // controlled access
    }
}
```
Benefits: validation, flexibility to change internals, maintainability, security.

### 2. Inheritance
A class acquires the properties and behaviors of another using `extends` (**IS-A** relationship).

```java
class Animal { void eat() { System.out.println("eating"); } }
class Dog extends Animal { void bark() { System.out.println("barking"); } }
```
- Java supports **single**, **multilevel** and **hierarchical** inheritance for classes. **Multiple** inheritance only via interfaces.
- Every class implicitly extends `java.lang.Object`.
- **Composition (HAS-A)** is often preferred over inheritance ("favor composition over inheritance").
- `private` members and constructors are not inherited. `final` classes cannot be extended.

### 3. Polymorphism
"Many forms": same interface, different behavior.

- **Compile-time (static) polymorphism:** method **overloading**. Resolved by the compiler.
- **Runtime (dynamic) polymorphism:** method **overriding**. Resolved by the JVM based on the actual object type (**dynamic method dispatch**).

```java
Animal a = new Dog();   // upcasting: reference type Animal, object type Dog
a.eat();                // runs Dog's override if present
// a.bark();            // compile error: reference type Animal doesn't know bark()
((Dog) a).bark();       // downcasting (check with instanceof to avoid ClassCastException)
```
Fields and static methods are **not** polymorphic; they're resolved by reference type.

### 4. Abstraction
Showing **what** an object does while hiding **how**. Achieved with **abstract classes** (0-100% abstraction) and **interfaces**.

### Association, Aggregation, Composition

| Relationship | Meaning | Lifetime | Example |
|---|---|---|---|
| **Association** | "uses-a" | Independent | Teacher - Student |
| **Aggregation** | HAS-A, weak | Part can exist without whole | Department - Teacher |
| **Composition** | HAS-A, strong | Part dies with whole | House - Room |

### Coupling and Cohesion
Aim for **loose coupling** (classes depend on abstractions) and **high cohesion** (a class has one focused responsibility).

---

## 11. Overloading vs Overriding

### Method Overloading
Same method name, **different parameter list** (number, type or order) in the same class (or subclass). Compile-time polymorphism.

```java
class Calc {
    int add(int a, int b)          { return a + b; }
    double add(double a, double b) { return a + b; }
    int add(int a, int b, int c)   { return a + b + c; }
    // int add(int a, int b) { ... }   // ERROR: return type alone cannot differentiate
}
```

### Method Overriding
A subclass provides its own implementation of a method already defined in the parent with the **same signature**. Runtime polymorphism.

```java
class Shape  { double area() { return 0; } }
class Circle extends Shape {
    double r = 2;
    @Override                                  // always use this annotation
    double area() { return Math.PI * r * r; }
}
Shape s = new Circle();
System.out.println(s.area());                  // Circle's area, decided at runtime
```

| Basis | Overloading | Overriding |
|---|---|---|
| Polymorphism | Compile-time (static binding) | Runtime (dynamic binding) |
| Where | Same class (or sub/super) | Parent-child (inheritance required) |
| Parameters | **Must differ** | **Must be the same** |
| Return type | Can be anything | Same or **covariant** (subtype) |
| Access modifier | Any | Same or **wider** (can't be more restrictive) |
| Exceptions | Any | Cannot throw broader **checked** exceptions than parent |
| `static` methods | Can be overloaded | Cannot be overridden (only hidden) |
| `private` / `final` methods | `private` can be overloaded | **Cannot** be overridden |
| Constructors | Can be overloaded | Cannot be overridden |
| Annotation | None | `@Override` |

Tricky questions:

- **Can we overload `main`?** Yes, but JVM only calls `public static void main(String[] args)`.
- **Can we override a static method?** No; it's *method hiding*.
- **Can an overriding method throw a RuntimeException not in parent's `throws`?** Yes, unchecked is fine.
- Overload resolution priority: exact match, widening, boxing, varargs.
- `null` passed to `m(Object)` and `m(String)` picks the **most specific** (`String`); with `String` and `Integer` it is ambiguous (compile error).

---

## 12. Abstract Class vs Interface

### Abstract Class
A class declared `abstract`; can't be instantiated; may have abstract and concrete methods, fields, constructors.

```java
abstract class Vehicle {
    protected String name;
    Vehicle(String name) { this.name = name; }
    abstract void start();                 // no body
    void stop() { System.out.println(name + " stopped"); }
}
class Bike extends Vehicle {
    Bike() { super("Bike"); }
    void start() { System.out.println("Kick start"); }
}
```

### Interface
A contract of behavior. Since Java 8 it may contain `default` and `static` methods; since Java 9 `private` methods. Fields are implicitly `public static final`; methods implicitly `public abstract` (unless default/static/private).

```java
interface Payment {
    double FEE = 1.5;                       // public static final
    void pay(double amount);                // public abstract
    default void receipt() { System.out.println("Receipt generated"); }  // Java 8
    static boolean validate(double a) { return a > 0; }                  // Java 8
}
class Upi implements Payment {
    public void pay(double amount) { System.out.println("UPI paid " + amount); }
}
```

### Differences

| Basis | Abstract Class | Interface |
|---|---|---|
| Keyword | `abstract class`, extended with `extends` | `interface`, implemented with `implements` |
| Methods | Abstract + concrete | Abstract, `default`, `static`, `private` |
| Variables | Any kind (instance, static, final or not) | Only `public static final` constants |
| Constructors | **Yes** | **No** |
| Inheritance | A class extends **one** abstract class | A class implements **many** interfaces; interface extends many interfaces |
| Access modifiers | Any on members | Members are `public` (private for helper methods) |
| State | Can hold instance state | Cannot hold instance state |
| Use when | Related classes share code/state ("IS-A" with common base) | Unrelated classes share a capability ("CAN-DO") |
| Speed/Design | Partial abstraction | Full contract |
| Functional interface | No | Yes (single abstract method, usable with lambdas) |

### Interface-specific questions

- **Marker interface:** empty interface used to tag classes (`Serializable`, `Cloneable`, `RandomAccess`). Annotations are the modern alternative.
- **Functional interface:** exactly one abstract method (`Runnable`, `Comparator`, `Function`). Annotate with `@FunctionalInterface`.
- **Diamond problem with default methods:** if two interfaces provide the same default method, the implementing class **must override** it and may pick one: `A.super.hello();`.
- **Sealed types (Java 17):** `sealed interface Shape permits Circle, Square {}` restricts who can implement.
- **Can an abstract class have a constructor?** Yes, called via `super(...)` from subclasses.
- **Can an abstract class have no abstract methods?** Yes.
- **Can an abstract method be `private`, `final` or `static`?** No (they conflict with the need to override).

---

## 13. Packages, Access Modifiers, APIs

### Packages
A **package** is a namespace that groups related classes/interfaces, avoiding name conflicts and controlling access.

```java
package com.company.billing;          // must be first statement

import java.util.List;                // single-type import
import java.util.*;                   // on-demand import (no performance penalty)
import static java.lang.Math.*;       // static import
```

- `java.lang` is imported automatically.
- Package name `com.company.billing` maps to folder `com/company/billing`.
- Importing a package doesn't import its sub-packages.

Common packages: `java.lang`, `java.util`, `java.io`, `java.nio`, `java.time`, `java.net`, `java.sql`, `java.util.concurrent`, `java.util.stream`, `java.util.function`.

### Access Modifiers

| Modifier | Same class | Same package | Subclass (other pkg) | Everywhere |
|---|---|---|---|---|
| `private` | Yes | No | No | No |
| *default* (package-private) | Yes | Yes | No | No |
| `protected` | Yes | Yes | Yes | No |
| `public` | Yes | Yes | Yes | Yes |

- Top-level classes can only be `public` or package-private.
- Constructors, methods and fields can use all four.

### Modules (Java 9+)
Java Platform Module System (JPMS): `module-info.java` declares `requires` / `exports` for strong encapsulation of large systems.

### What is an API?
**Application Programming Interface**: a set of classes, interfaces and methods that other code uses without needing to know the internals. In Java, "Java API" usually means the standard library documented in Javadoc (`java.util`, etc.). Also: REST API (HTTP endpoints), library API (public classes of a JAR).

---

## 14. `==` vs `equals()` and `hashCode()`

| `==` | `equals()` |
|---|---|
| **Operator** | **Method** of `Object` |
| For primitives: compares **values** | Compares **logical content** (if overridden) |
| For objects: compares **references** (same memory address) | Default implementation in `Object` is `==` |
| Cannot be overridden | Overridden by `String`, wrapper classes, collections, etc. |

```java
String a = "java";
String b = "java";
String c = new String("java");

System.out.println(a == b);          // true  (same pooled object)
System.out.println(a == c);          // false (c is a new heap object)
System.out.println(a.equals(c));     // true  (same content)
System.out.println(a == c.intern()); // true  (intern returns pooled string)

Integer x = 127, y = 127;
System.out.println(x == y);          // true  (Integer cache -128..127)
Integer p = 128, q = 128;
System.out.println(p == q);          // false (different objects)
System.out.println(p.equals(q));     // true
```

### The equals() and hashCode() Contract

1. **Reflexive:** `x.equals(x)` is true.
2. **Symmetric:** `x.equals(y)` iff `y.equals(x)`.
3. **Transitive:** x equals y and y equals z implies x equals z.
4. **Consistent:** repeated calls give same result if nothing changed.
5. `x.equals(null)` is false.
6. **If two objects are equal, they MUST have the same `hashCode()`.** The reverse is not required (collisions allowed).

```java
public class Point {
    private final int x, y;
    public Point(int x, int y) { this.x = x; this.y = y; }

    @Override
    public boolean equals(Object o) {
        if (this == o) return true;
        if (!(o instanceof Point p)) return false;
        return x == p.x && y == p.y;
    }

    @Override
    public int hashCode() { return java.util.Objects.hash(x, y); }
}
```

**Why must you override `hashCode()` with `equals()`?** `HashMap`/`HashSet` first use the hash to find the bucket, then `equals()`. If equal objects have different hashes, they land in different buckets, so lookups fail and duplicates appear in sets.

**Don't use mutable fields in `hashCode()` for keys**, or the key becomes "lost" after mutation.

Records (Java 16+) auto-generate `equals`, `hashCode` and `toString`.

### The `Object` class methods

`equals`, `hashCode`, `toString`, `getClass`, `clone`, `finalize` (deprecated), `wait`, `notify`, `notifyAll`.

---

## 15. String, StringBuilder, StringBuffer

| | `String` | `StringBuilder` | `StringBuffer` |
|---|---|---|---|
| Mutability | **Immutable** | Mutable | Mutable |
| Thread safe | Yes (immutable) | **No** | **Yes** (synchronized methods) |
| Performance | Slow for repeated concatenation | **Fastest** | Slower than StringBuilder |
| Since | 1.0 | 1.5 | 1.0 |
| Use | Constants, keys | Single-threaded string building | Multi-threaded string building (rare) |

```java
String s = "Hello";
s.concat(" World");              // returns new String, s unchanged
s = s.concat(" World");          // now s = "Hello World"

StringBuilder sb = new StringBuilder("Hello");
sb.append(" World").reverse();   // modifies same object
```

### Why is String immutable?
1. **String pool** can safely share instances.
2. **Security** (class names, file paths, DB URLs can't be altered after validation).
3. **Thread safety** without synchronization.
4. **Hash code caching**: makes it a great `HashMap` key.

### String pool details

```java
String a = "hi";               // pool
String b = new String("hi");   // creates 1 object in heap (and "hi" in pool if absent)
String c = b.intern();         // pooled reference
```

`new String("hi")` creates **up to 2 objects** (one in pool if not present, one in heap).

### Useful methods
`length()`, `charAt()`, `substring()`, `indexOf()`, `contains()`, `equalsIgnoreCase()`, `compareTo()`, `split()`, `trim()`, `strip()` (Java 11, Unicode aware), `isBlank()`, `repeat()`, `lines()`, `chars()`, `String.join()`, `String.valueOf()`, `formatted()`, text blocks `"""..."""` (Java 15).

---

## 16. Wrapper Classes, Autoboxing and Unboxing

Each primitive has a wrapper **object** in `java.lang`:

| Primitive | Wrapper |
|---|---|
| byte, short, int, long | Byte, Short, Integer, Long |
| float, double | Float, Double |
| char | Character |
| boolean | Boolean |

**Why wrappers?** Collections and generics only store objects; wrappers provide utility methods (`Integer.parseInt`) and can be `null`.

- **Autoboxing:** automatic conversion primitive -> wrapper (`Integer i = 5;` compiles to `Integer.valueOf(5)`).
- **Unboxing:** wrapper -> primitive (`int n = i;` compiles to `i.intValue()`).

```java
List<Integer> list = new ArrayList<>();
list.add(10);                // autoboxing int -> Integer
int v = list.get(0);         // unboxing Integer -> int
```

### Gotchas

```java
Integer a = null;
int b = a;                         // NullPointerException (unboxing null)

Integer x = 127, y = 127;  System.out.println(x == y);  // true  (cached)
Integer m = 1000, n = 1000; System.out.println(m == n); // false (not cached)

list.remove(1);                    // removes by INDEX 1
list.remove(Integer.valueOf(1));   // removes the VALUE 1
```

- `Integer` cache covers **-128 to 127** (`Byte`, `Short`, `Long`, `Character` 0-127, and `Boolean` are cached similarly).
- Boxing in tight loops creates garbage and hurts performance; prefer primitives.
- **Immutable:** all wrapper classes are immutable.
- `Integer.parseInt("12")` returns `int`; `Integer.valueOf("12")` returns `Integer`.

---

## 17. Enum

An **enum** is a special class representing a fixed set of constants. Type-safe, implicitly `final`, extends `java.lang.Enum`, and its constructor is implicitly `private`.

```java
public enum Day { MON, TUE, WED }

public enum Planet {
    MERCURY(3.303e+23, 2.4397e6),
    EARTH(5.976e+24, 6.37814e6);

    private final double mass, radius;
    Planet(double mass, double radius) { this.mass = mass; this.radius = radius; }
    double gravity() { return 6.67300E-11 * mass / (radius * radius); }
}

// Constant-specific behavior
enum Operation {
    ADD { int apply(int a, int b) { return a + b; } },
    MUL { int apply(int a, int b) { return a * b; } };
    abstract int apply(int a, int b);
}

Day d = Day.valueOf("MON");
for (Day x : Day.values()) System.out.println(x + " " + x.ordinal() + " " + x.name());

switch (d) {
    case MON -> System.out.println("Start of week");
    default -> System.out.println("Other");
}
```

Key facts:

- Can have fields, constructors, methods and implement interfaces, but **cannot extend** other classes.
- Compare with `==` (safe, and one instance per constant).
- `values()`, `valueOf()`, `ordinal()`, `name()`, `compareTo()` (by ordinal).
- `EnumMap` and `EnumSet` are fast, compact collections for enum keys.
- **Best Singleton:** `enum Singleton { INSTANCE; }` is serialization- and reflection-safe.
- Enum constants are created once when the enum class loads.

---

## 18. Exception Handling

An **exception** is an event that disrupts normal program flow. Java handles them with `try`, `catch`, `finally`, `throw`, `throws`.

### Hierarchy

```
Throwable
|-- Error                         (serious JVM problems: don't catch)
|     |-- OutOfMemoryError, StackOverflowError, VirtualMachineError
|
|-- Exception
      |-- Checked (compile-time)  IOException, SQLException, ClassNotFoundException, InterruptedException
      |-- RuntimeException        (unchecked)
            NullPointerException, ArrayIndexOutOfBoundsException, ArithmeticException,
            ClassCastException, IllegalArgumentException, NumberFormatException, ConcurrentModificationException
```

| | Checked | Unchecked |
|---|---|---|
| Parent | `Exception` (not `RuntimeException`) | `RuntimeException` and `Error` |
| Compiler enforces handling | **Yes** (catch or declare) | No |
| Typical cause | External/recoverable conditions (file, network, DB) | Programming bugs |
| Example | `IOException` | `NullPointerException` |

### Syntax

```java
try {
    int r = 10 / 0;
} catch (ArithmeticException | NullPointerException e) {   // multi-catch (Java 7)
    System.out.println("Error: " + e.getMessage());
} finally {
    System.out.println("Always runs");
}
```

### try-with-resources (Java 7)

```java
try (BufferedReader br = new BufferedReader(new FileReader("a.txt"));
     Scanner sc = new Scanner(System.in)) {
    System.out.println(br.readLine());
}   // resources closed automatically in reverse order; they must implement AutoCloseable
```

### Custom exceptions

```java
class InsufficientFundsException extends Exception {          // checked
    public InsufficientFundsException(String msg) { super(msg); }
}
```

### Rules and tricky questions

- Catch blocks must go from **specific to general**, or the code won't compile.
- A `try` needs at least one `catch` or `finally` (or be try-with-resources).
- **Does `finally` always run?** Almost: not if `System.exit()` is called, the JVM crashes, or the thread is killed.
- **`return` in `try` and `finally`:** the `finally` value overrides (bad practice).

```java
static int test() {
    try { return 1; }
    finally { return 2; }   // returns 2
}
```
- **Exception in `finally`** masks the original exception (try-with-resources keeps it as *suppressed*).
- An overriding method can't throw broader **checked** exceptions than the overridden method.
- `NoClassDefFoundError` (class existed at compile time, missing at runtime) vs `ClassNotFoundException` (checked, thrown by `Class.forName` when class is not found).
- **Exception chaining:** `throw new RuntimeException("msg", cause);`
- **Best practices:** don't swallow exceptions, don't catch `Throwable`, log once, use specific exceptions, clean up in `finally`/try-with-resources.

---

## 19. `final`, `finally`, `finalize`

| | `final` | `finally` | `finalize()` |
|---|---|---|---|
| What | **Keyword** (modifier) | **Block** in exception handling | **Method** of `Object` |
| Purpose | Restrict modification | Run cleanup code always | Cleanup before GC (legacy) |
| Applies to | Variable, method, class | `try`-`catch` | Objects |
| Status | Current | Current | **Deprecated for removal (Java 18)** |

### `final` in detail

```java
final int MAX = 100;             // variable: constant, can't be reassigned
final List<String> list = new ArrayList<>();
list.add("ok");                  // allowed: the REFERENCE is final, the object is still mutable
// list = new ArrayList<>();     // compile error

class Parent { final void show() {} }      // method can't be overridden
final class Utility {}                      // class can't be extended (e.g., String, Integer)
void m(final int x) {}                      // parameter can't be reassigned
```

- **Blank final:** a final field not initialized at declaration must be assigned in every constructor (or an initializer block).
- `final` is **not** immutability by itself. For immutability, see section 27.
- Constants are written `static final` with UPPER_CASE names.

### `finally`

```java
try { riskyCall(); }
catch (Exception e) { log(e); }
finally { closeResources(); }   // runs whether exception occurred or not
```

### `finalize()`

```java
@Override @Deprecated
protected void finalize() throws Throwable { /* cleanup */ }
```
Called at most once by the GC, with no guarantee when (or if). Prefer `AutoCloseable` / `Cleaner`.

---

## 20. Collections Framework

The **Java Collections Framework (JCF)** in `java.util` provides interfaces, implementations and algorithms for storing and manipulating groups of objects.

### Hierarchy

```
Iterable
  +-- Collection
        |-- List        ArrayList, LinkedList, Vector (-> Stack), CopyOnWriteArrayList
        |-- Set         HashSet, LinkedHashSet, TreeSet (SortedSet/NavigableSet), EnumSet
        |-- Queue       PriorityQueue, ArrayDeque (Deque), LinkedList, BlockingQueue types
              +-- Deque

Map  (NOT part of Collection)
  |-- HashMap, LinkedHashMap, TreeMap (SortedMap/NavigableMap), Hashtable, ConcurrentHashMap, WeakHashMap, EnumMap, IdentityHashMap
```

**Collection vs Collections:** `Collection` is the root **interface**; `Collections` is a **utility class** with static methods (`sort`, `reverse`, `shuffle`, `unmodifiableList`, `synchronizedList`, `max`, `min`, `binarySearch`).

### Quick Comparison

| Interface | Ordered | Duplicates | Null | Notes |
|---|---|---|---|---|
| **List** | Insertion order, index access | Allowed | Allowed | |
| **Set** | Depends on impl | **Not allowed** | HashSet: one null; TreeSet: none | |
| **Queue** | FIFO (or priority) | Allowed | Mostly no | |
| **Map** | Depends on impl | Keys unique, values may repeat | HashMap: 1 null key | |

### List implementations

| | ArrayList | LinkedList | Vector |
|---|---|---|---|
| Structure | Dynamic array | Doubly linked list | Dynamic array |
| Get by index | **O(1)** | O(n) | O(1) |
| Add at end | O(1) amortized | O(1) | O(1) amortized |
| Insert/delete in middle | O(n) (shifting) | O(1) once positioned (O(n) to find) | O(n) |
| Memory | Compact | Extra for node pointers | Compact |
| Thread safe | No | No | Yes (synchronized, legacy) |
| Growth | 50% (`newCap = old + old/2`) | n/a | 100% (doubles) |
| Implements | List, RandomAccess | List, Deque | List |

- Default `ArrayList` capacity is 10 (lazily allocated on first add).
- **Prefer `ArrayList`** in nearly all cases; `ArrayDeque` beats `LinkedList` for queue/stack use.
- Thread-safe lists: `Collections.synchronizedList(list)`, `CopyOnWriteArrayList`.
- Immutable lists: `List.of(...)` (Java 9; no nulls) and `List.copyOf()`; `Arrays.asList()` is fixed-size backed by the array.

### Set implementations

| | HashSet | LinkedHashSet | TreeSet |
|---|---|---|---|
| Backed by | HashMap | LinkedHashMap | TreeMap (Red-Black tree) |
| Order | None | Insertion order | Sorted (natural or Comparator) |
| add/remove/contains | O(1) avg | O(1) avg | O(log n) |
| Null | One allowed | One allowed | Not allowed (NPE) |

### Map implementations

| | HashMap | LinkedHashMap | TreeMap | Hashtable | ConcurrentHashMap |
|---|---|---|---|---|---|
| Order | None | Insertion (or access) order | Sorted by key | None | None |
| Null key/value | 1 null key, many null values | Same | No null key | **No nulls** | **No nulls** |
| Thread safe | No | No | No | Yes (whole-map lock) | Yes (fine-grained) |
| Performance | O(1) avg | O(1) | O(log n) | Slow | Fast concurrent |

### How HashMap works internally (very common!)

1. Backed by an array of **buckets** (`Node<K,V>[] table`), default capacity **16**, **load factor 0.75**.
2. `put(key, value)`: compute `hash = key.hashCode()` (spread with `h ^ (h >>> 16)`), find index `(n - 1) & hash`.
3. If bucket empty, place node. Otherwise **collision**: traverse the chain and use `equals()` to check if key exists; update value if found, else append.
4. **Java 8 improvement:** if a bucket's chain length reaches **8** (and table capacity is at least **64**), the chain converts to a **balanced Red-Black tree** (O(log n) worst case instead of O(n)). It converts back to a list when it shrinks to 6.
5. **Resize:** when `size > capacity * loadFactor` (12 for default), capacity **doubles** and entries are rehashed/redistributed.
6. `get(key)`: hash -> bucket -> compare with `==`/`equals`.
7. Not thread safe: concurrent modification may corrupt data. Use `ConcurrentHashMap`.

```java
Map<String, Integer> map = new HashMap<>();
map.put("a", 1);
map.putIfAbsent("b", 2);
map.merge("a", 5, Integer::sum);                 // a = 6
map.computeIfAbsent("c", k -> 3);
for (Map.Entry<String, Integer> e : map.entrySet()) System.out.println(e.getKey() + "=" + e.getValue());
map.forEach((k, v) -> System.out.println(k + v));
```

**HashMap vs Hashtable:** HashMap is unsynchronized, allows one null key, faster, non-legacy. Hashtable is synchronized, no nulls, legacy.

**HashMap vs ConcurrentHashMap:** CHM allows safe concurrent access using CAS and per-bucket locking (Java 8+); no nulls; iterators are weakly consistent (never throw `ConcurrentModificationException`).

**HashSet internals:** a `HashMap` where elements are keys and a dummy constant object `PRESENT` is the value.

### Queue and Deque

- `PriorityQueue`: min-heap by default, O(log n) insert/remove, `peek()` O(1). Not thread safe.
- `ArrayDeque`: resizable array, fast stack (`push/pop`) and queue (`offer/poll`). No nulls.
- `BlockingQueue` (`ArrayBlockingQueue`, `LinkedBlockingQueue`): producer-consumer.
- Methods: `add` throws on failure; `offer` returns false; `remove` throws if empty; `poll` returns null; `element` throws; `peek` returns null.

### Iterator

```java
Iterator<String> it = list.iterator();
while (it.hasNext()) {
    String s = it.next();
    if (s.isEmpty()) it.remove();       // safe removal during iteration
}
```
`ListIterator` supports bidirectional traversal and `add/set`. `Iterator` vs `Enumeration`: Iterator has `remove()` and is fail-fast.

### Java 21 Sequenced Collections
`SequencedCollection`, `SequencedSet`, `SequencedMap` add `getFirst()`, `getLast()`, `reversed()`, etc. to ordered collections (`List`, `LinkedHashSet`, `LinkedHashMap`, `Deque`).

### Choosing a collection (cheat sheet)

| Need | Use |
|---|---|
| Fast random access, general list | `ArrayList` |
| Unique elements, no order | `HashSet` |
| Unique + insertion order | `LinkedHashSet` |
| Unique + sorted | `TreeSet` |
| Key-value lookup | `HashMap` |
| Key-value sorted | `TreeMap` |
| LRU cache | `LinkedHashMap` with `removeEldestEntry` and access order |
| Thread-safe map | `ConcurrentHashMap` |
| Stack or queue | `ArrayDeque` |
| Priority scheduling | `PriorityQueue` |

---

## 21. Fail-Fast vs Fail-Safe

| | **Fail-Fast** | **Fail-Safe** (weakly consistent) |
|---|---|---|
| Behavior | Throws `ConcurrentModificationException` if the collection is structurally modified during iteration (other than through the iterator itself) | Does **not** throw; iterates over a snapshot or a weakly consistent view |
| Mechanism | `modCount` counter checked on each `next()` | Works on a **copy** (CopyOnWrite) or concurrent structure |
| Examples | `ArrayList`, `HashMap`, `HashSet`, `LinkedList`, `Vector` iterators | `CopyOnWriteArrayList`, `ConcurrentHashMap`, `ConcurrentLinkedQueue` |
| Memory | No extra | May copy (extra memory) |
| Sees latest changes | N/A (fails) | May not see updates made after iterator creation |

```java
List<Integer> list = new ArrayList<>(List.of(1, 2, 3));
for (Integer i : list) {
    if (i == 2) list.remove(i);      // ConcurrentModificationException (typically)
}

// Fixes:
list.removeIf(i -> i == 2);                                  // best
Iterator<Integer> it = list.iterator();
while (it.hasNext()) if (it.next() == 2) it.remove();        // iterator's own remove
List<Integer> safe = new CopyOnWriteArrayList<>(list);       // fail-safe
```

Notes: fail-fast is **best-effort** (not guaranteed), meant to detect bugs, not for synchronization. Single-threaded code can also hit it.

---

## 22. Comparable vs Comparator

| | `Comparable<T>` | `Comparator<T>` |
|---|---|---|
| Package | `java.lang` | `java.util` |
| Method | `int compareTo(T o)` | `int compare(T a, T b)` |
| Sorting logic location | Inside the class itself | Separate class / lambda |
| Number of orderings | **One** (natural order) | **Many** |
| Modifies class | Yes | No |
| Used by | `Collections.sort(list)`, `TreeSet`, `TreeMap` default | `Collections.sort(list, cmp)`, `list.sort(cmp)` |

```java
class Student implements Comparable<Student> {
    String name; int marks;
    public int compareTo(Student o) { return Integer.compare(this.marks, o.marks); }
}

List<Student> list = new ArrayList<>();
Collections.sort(list);                                              // natural order (marks)
list.sort(Comparator.comparing((Student s) -> s.name));              // by name
list.sort(Comparator.comparingInt((Student s) -> s.marks).reversed().thenComparing(s -> s.name));
```

Return value: negative = first is smaller, 0 = equal, positive = first is larger. Avoid `a - b` for ints (overflow); use `Integer.compare`.

---

## 23. Generics

Generics provide **compile-time type safety** and eliminate casts.

```java
List<String> list = new ArrayList<>();      // diamond operator (Java 7)
list.add("hi");
// list.add(10);                            // compile error

class Box<T> {                              // generic class
    private T value;
    public void set(T v) { value = v; }
    public T get() { return value; }
}

static <T extends Comparable<T>> T max(T a, T b) {   // generic method with bound
    return a.compareTo(b) >= 0 ? a : b;
}
```

### Wildcards

| Syntax | Meaning | Use |
|---|---|---|
| `List<?>` | Unknown type | Read as Object |
| `List<? extends Number>` | Number or subtype (**upper bound**) | **Producer**: read only |
| `List<? super Integer>` | Integer or supertype (**lower bound**) | **Consumer**: write |

**PECS:** Producer Extends, Consumer Super.

### Type erasure
Generic type information is erased at compile time (replaced by `Object` or the bound). Consequences:

- `List<String>` and `List<Integer>` are the same class at runtime.
- Cannot do `new T()`, `new T[10]`, `instanceof List<String>`.
- Cannot use primitives as type args (`List<int>` is invalid; use `List<Integer>`).
- `List<Object>` is **not** a supertype of `List<String>` (generics are invariant; arrays are covariant).

---

## 24. Multithreading and Concurrency

### Process vs Thread

| Process | Thread |
|---|---|
| Independent program with own memory | Lightweight unit inside a process |
| Heavy context switch, IPC needed | Light, shares heap with other threads |
| Isolated | Shares memory (hence synchronization needed) |

Each thread has its own **stack** and **PC register**, but shares the **heap** and **metaspace**.

### Creating threads

```java
// 1. Extend Thread
class MyThread extends Thread {
    public void run() { System.out.println("Thread: " + getName()); }
}
new MyThread().start();

// 2. Implement Runnable (preferred)
Runnable task = () -> System.out.println("Runnable running");
new Thread(task).start();

// 3. Callable + ExecutorService (returns a result, can throw checked exceptions)
ExecutorService ex = Executors.newFixedThreadPool(4);
Callable<Integer> c = () -> 42;
Future<Integer> f = ex.submit(c);
System.out.println(f.get());       // blocks until done
ex.shutdown();
```

### Thread vs Runnable vs Callable

| | `Thread` (extend) | `Runnable` | `Callable<V>` |
|---|---|---|---|
| Type | Class | Interface | Interface |
| Method | `run()` | `void run()` | `V call() throws Exception` |
| Return value | No | No | **Yes** (via `Future`) |
| Checked exceptions | No | No | **Yes** |
| Can extend another class | **No** (single inheritance) | **Yes** | Yes |
| Reusable by many threads | No | **Yes** | Yes |
| Since | 1.0 | 1.0 | 1.5 |

**Prefer Runnable/Callable**: separates task from execution, allows extending another class, works with thread pools.

### `start()` vs `run()`
`start()` creates a **new thread** and calls `run()` on it. Calling `run()` directly executes in the **current** thread (no new thread). Calling `start()` twice throws `IllegalThreadStateException`.

### Thread life cycle

```
NEW --start()--> RUNNABLE <--> RUNNING (scheduler)
                    |
        BLOCKED (waiting for monitor lock)
        WAITING (wait(), join(), park()) - until notified
        TIMED_WAITING (sleep(ms), wait(ms), join(ms))
                    |
                TERMINATED
```
Official `Thread.State` values: `NEW`, `RUNNABLE`, `BLOCKED`, `WAITING`, `TIMED_WAITING`, `TERMINATED`.

### Important thread methods

| Method | Behavior |
|---|---|
| `start()` | Begins execution in a new thread |
| `sleep(ms)` | Pauses current thread; **does not release lock** |
| `join()` | Waits for another thread to finish |
| `yield()` | Hint to scheduler to let others run |
| `interrupt()` | Sets interrupt flag / wakes sleeping or waiting thread (`InterruptedException`) |
| `setDaemon(true)` | Daemon threads don't prevent JVM exit (e.g., GC thread); set **before** `start()` |
| `wait()`, `notify()`, `notifyAll()` | Inter-thread communication (on `Object`; must hold the monitor) |

**`sleep()` vs `wait()`:** `sleep` is a static `Thread` method that keeps the lock; `wait` is an `Object` method, **releases the lock**, and needs `synchronized` context.

### Synchronization and race conditions

A **race condition** occurs when threads access shared mutable data without coordination, so the result depends on timing.

```java
class Counter {
    private int count = 0;

    public synchronized void increment() { count++; }   // method-level lock on 'this'

    public void incrementBlock() {
        synchronized (this) { count++; }                // block-level (smaller critical section)
    }

    private static int total;
    public static synchronized void inc() { total++; }  // lock on Counter.class
}
```

- `count++` is **not atomic** (read, add, write).
- **Object lock (instance)** vs **class lock (static)**: independent locks.
- Synchronization provides **mutual exclusion** and **visibility** (happens-before).
- Locks are **reentrant**: a thread holding a lock can re-acquire it.

### `volatile`

```java
private volatile boolean running = true;
```
Guarantees **visibility** (writes seen by other threads immediately) and prevents certain instruction reordering. It does **not** make compound actions (`count++`) atomic. Use `AtomicInteger` for that.

### Atomic classes and CAS

```java
AtomicInteger counter = new AtomicInteger();
counter.incrementAndGet();        // lock-free using Compare-And-Swap
```
`LongAdder` is faster under heavy contention.

### Locks (java.util.concurrent.locks)

```java
ReentrantLock lock = new ReentrantLock();
lock.lock();
try { /* critical section */ }
finally { lock.unlock(); }        // always unlock in finally
```
Advantages over `synchronized`: `tryLock()` (with timeout), interruptible locking, fairness option, multiple `Condition`s. Also `ReadWriteLock`, `StampedLock`.

### synchronized vs ReentrantLock

| | `synchronized` | `ReentrantLock` |
|---|---|---|
| Release | Automatic | Manual (`unlock()` in finally) |
| tryLock / timeout | No | Yes |
| Fairness | No | Optional |
| Interruptible | No | Yes (`lockInterruptibly`) |
| Conditions | One (wait set) | Multiple |

### Deadlock

Two or more threads wait forever for each other's locks.

```java
// Thread 1: lock A then B      Thread 2: lock B then A  --> deadlock
```
**Four conditions:** mutual exclusion, hold and wait, no preemption, circular wait.
**Prevention:** acquire locks in a **consistent global order**, use `tryLock` with timeout, minimize lock scope, avoid nested locks. Detect with `jstack`/`jcmd Thread.print`.

Related: **livelock** (threads keep reacting to each other without progress) and **starvation** (a thread never gets CPU/lock).

### Producer-Consumer

```java
BlockingQueue<Integer> queue = new ArrayBlockingQueue<>(10);
Thread producer = new Thread(() -> { try { for (int i = 0; i < 5; i++) queue.put(i); } catch (InterruptedException ignored) {} });
Thread consumer = new Thread(() -> { try { while (true) System.out.println(queue.take()); } catch (InterruptedException ignored) {} });
```

### Executor Framework

```java
ExecutorService pool = Executors.newFixedThreadPool(4);
pool.execute(() -> System.out.println("task"));
pool.shutdown();                                   // graceful (finish queued tasks)
pool.awaitTermination(1, TimeUnit.MINUTES);
```

| Factory | Behavior |
|---|---|
| `newFixedThreadPool(n)` | Fixed number of threads, unbounded queue |
| `newCachedThreadPool()` | Grows as needed, reuses idle threads (60s) |
| `newSingleThreadExecutor()` | One thread, tasks in order |
| `newScheduledThreadPool(n)` | Delayed/periodic tasks |
| `newWorkStealingPool()` | `ForkJoinPool` based |
| `newVirtualThreadPerTaskExecutor()` | One virtual thread per task (Java 21) |

In production prefer constructing `ThreadPoolExecutor` directly (core size, max size, **bounded queue**, rejection policy) to avoid unbounded queues/thread creation.

`shutdown()` vs `shutdownNow()`: first lets running/queued tasks finish; second attempts to stop actively running tasks and returns the queued ones.

### CompletableFuture (Java 8)

```java
CompletableFuture<String> cf = CompletableFuture
        .supplyAsync(() -> "Hello")
        .thenApply(s -> s + " World")
        .thenCombine(CompletableFuture.supplyAsync(() -> "!"), String::concat)
        .exceptionally(ex -> "Failed");
System.out.println(cf.join());
```
Non-blocking, composable async pipelines (`thenApply`, `thenCompose`, `thenAccept`, `allOf`, `anyOf`).

### Concurrent utilities

| Utility | Purpose |
|---|---|
| `CountDownLatch` | Wait until N events happen (one-shot) |
| `CyclicBarrier` | N threads wait for each other at a barrier (reusable) |
| `Semaphore` | Limit concurrent access to N permits |
| `Phaser` | Flexible multi-phase barrier |
| `Exchanger` | Swap data between two threads |
| `ConcurrentHashMap`, `CopyOnWriteArrayList`, `BlockingQueue` | Thread-safe collections |
| `ThreadLocal<T>` | Per-thread variable copy (call `remove()` in thread pools to avoid leaks) |
| `ForkJoinPool` | Divide-and-conquer work-stealing; used by parallel streams |

### Virtual Threads (Java 21)

Lightweight threads managed by the JVM, not the OS. You can run **millions** of them; ideal for blocking I/O-heavy server code with the simple thread-per-request style.

```java
Thread.startVirtualThread(() -> System.out.println("virtual"));
try (var exec = Executors.newVirtualThreadPerTaskExecutor()) {
    exec.submit(() -> handleRequest());
}
```
Don't pool virtual threads; avoid long-held `synchronized` blocks around blocking calls (pinning, improved in recent releases). Structured Concurrency and Scoped Values are the companion APIs (Scoped Values final in Java 25; Structured Concurrency still preview as of Java 25).

### Java Memory Model (JMM) basics

- Defines **happens-before**: actions before an unlock / volatile write / thread start are visible to actions after a matching lock / volatile read / the started thread.
- Without it, CPU caching and reordering can cause **visibility** problems.

### Thread safety techniques (summary)

1. Immutability. 2. `synchronized` / locks. 3. `volatile` for flags. 4. Atomic classes. 5. Concurrent collections. 6. Thread confinement (`ThreadLocal`, local variables). 7. Message passing (queues).

### Singleton (thread safe, double-checked locking)

```java
public class Singleton {
    private static volatile Singleton instance;          // volatile is essential
    private Singleton() {}
    public static Singleton getInstance() {
        if (instance == null) {                           // first check (no lock)
            synchronized (Singleton.class) {
                if (instance == null) instance = new Singleton(); // second check
            }
        }
        return instance;
    }
}
```
Alternatives: eager initialization, Bill Pugh holder idiom (static inner class), or `enum` Singleton (most robust).

---

## 25. Java 8+ Modern Features

### Java 8 headline features
Lambdas, functional interfaces, Stream API, `Optional`, default/static methods in interfaces, method references, new Date-Time API, `CompletableFuture`, `forEach`.

### Lambda expressions

```java
// (parameters) -> expression/body
Runnable r = () -> System.out.println("run");
Comparator<String> byLen = (a, b) -> a.length() - b.length();
BiFunction<Integer, Integer, Integer> add = (a, b) -> a + b;
```
Variables captured from enclosing scope must be **effectively final**. A lambda is an instance of a functional interface (not an anonymous class: `this` refers to the enclosing class, and it uses `invokedynamic`).

### Functional interfaces (`java.util.function`)

| Interface | Method | Example |
|---|---|---|
| `Predicate<T>` | `boolean test(T)` | `s -> s.isEmpty()` |
| `Function<T,R>` | `R apply(T)` | `s -> s.length()` |
| `Consumer<T>` | `void accept(T)` | `System.out::println` |
| `Supplier<T>` | `T get()` | `() -> new ArrayList<>()` |
| `UnaryOperator<T>` | `T apply(T)` | `String::toUpperCase` |
| `BinaryOperator<T>` | `T apply(T,T)` | `Integer::sum` |
| `BiFunction`, `BiPredicate`, `BiConsumer` | two inputs | |

### Method references
`Class::staticMethod`, `object::instanceMethod`, `Class::instanceMethod`, `Class::new`.

### Stream API

A **Stream** is a pipeline over a data source: **source -> intermediate operations (lazy) -> terminal operation (triggers execution)**. Streams don't store data and can be consumed only once.

```java
List<String> names = List.of("anu", "ravi", "amit", "zoya", "ben");

List<String> result = names.stream()
        .filter(n -> n.startsWith("a"))       // intermediate
        .map(String::toUpperCase)              // intermediate
        .sorted()                              // intermediate
        .collect(Collectors.toList());         // terminal -> [AMIT, ANU]

int sum = IntStream.rangeClosed(1, 5).sum();                       // 15
Map<Integer, List<String>> byLen = names.stream().collect(Collectors.groupingBy(String::length));
Optional<String> first = names.stream().findFirst();
long cnt = names.stream().distinct().count();
double avg = names.stream().mapToInt(String::length).average().orElse(0);
String joined = names.stream().collect(Collectors.joining(", ", "[", "]"));
List<Integer> all = lists.stream().flatMap(List::stream).toList();   // toList() is Java 16
```

| Intermediate | Terminal |
|---|---|
| `filter`, `map`, `flatMap`, `distinct`, `sorted`, `limit`, `skip`, `peek` | `forEach`, `collect`, `reduce`, `count`, `min`, `max`, `findFirst`, `anyMatch`, `allMatch`, `noneMatch`, `toList` |

- **`map` vs `flatMap`:** `map` is one-to-one; `flatMap` is one-to-many and flattens nested streams.
- **Parallel streams:** `list.parallelStream()` uses the common `ForkJoinPool`; good for CPU-heavy, large, independent work; bad for small data, I/O or shared mutable state.
- **Stream vs Collection:** collections store data (eager, reusable); streams compute on demand (lazy, single use).
- **Stream Gatherers** (custom intermediate operations) became final in Java 24.

### Optional

```java
Optional<String> opt = Optional.ofNullable(getName());
String name = opt.map(String::trim).filter(s -> !s.isEmpty()).orElse("Guest");
opt.ifPresent(System.out::println);
opt.ifPresentOrElse(System.out::println, () -> System.out.println("none"));  // Java 9
String v = opt.orElseThrow(() -> new IllegalStateException("missing"));
```
Use as a **return type**, not for fields or parameters. `orElse(x)` always evaluates `x`; `orElseGet(supplier)` is lazy.

### Date and Time API (`java.time`)
Immutable and thread safe: `LocalDate`, `LocalTime`, `LocalDateTime`, `ZonedDateTime`, `Instant`, `Duration`, `Period`, `DateTimeFormatter`. Replaces the mutable, non-thread-safe `java.util.Date` / `SimpleDateFormat`.

### Modern language features by version

| Version | Features |
|---|---|
| **9** | Modules (JPMS), `List.of/Set.of/Map.of`, private interface methods, JShell, G1 default |
| **10** | `var` (local variable type inference) |
| **11** (LTS) | String methods (`isBlank`, `strip`, `lines`, `repeat`), `var` in lambdas, HTTP Client, single-file run `java File.java` |
| **14** | Switch expressions (`->`, `yield`) |
| **15** | Text blocks `"""` |
| **16** | **Records**, pattern matching for `instanceof`, `Stream.toList()` |
| **17** (LTS) | **Sealed classes**, strong encapsulation of JDK internals |
| **21** (LTS) | **Virtual threads**, pattern matching for `switch`, **record patterns**, sequenced collections, generational ZGC |
| **22-24** | Unnamed variables `_`, Stream Gatherers, Class-File API, and more |
| **25** (LTS) | Scoped Values, flexible constructor bodies, compact source files / instance `main`, module import declarations, compact object headers |

```java
// Record: immutable data carrier (auto: constructor, getters-like accessors, equals, hashCode, toString)
record Person(String name, int age) {
    Person {                                    // compact constructor for validation
        if (age < 0) throw new IllegalArgumentException();
    }
}
var p = new Person("Asha", 30);
p.name();                                       // accessor (not getName)

// Sealed hierarchy + pattern matching switch
sealed interface Shape permits Circle, Rect {}
record Circle(double r) implements Shape {}
record Rect(double w, double h) implements Shape {}

double area(Shape s) {
    return switch (s) {
        case Circle c -> Math.PI * c.r() * c.r();
        case Rect(double w, double h) -> w * h;   // record pattern, exhaustive without default
    };
}

// Switch expression
String type = switch (day) {
    case SAT, SUN -> "Weekend";
    default -> { yield "Weekday"; }
};

// Text block
String json = """
        {"name": "Asha"}
        """;
```

Records can't extend classes, are implicitly `final`, can implement interfaces, and their fields are `private final`.

---

## 26. I/O, Serialization, Reflection, Annotations

### I/O

| Byte streams | Character streams |
|---|---|
| `InputStream` / `OutputStream` (`FileInputStream`, `BufferedInputStream`) | `Reader` / `Writer` (`FileReader`, `BufferedReader`, `PrintWriter`) |

- **NIO (`java.nio.file`)**: `Path`, `Files.readAllLines`, `Files.readString`, `Files.write`, `Files.walk`, channels, buffers, selectors (non-blocking I/O).
- Always wrap in a buffered stream and use try-with-resources.

```java
Path p = Path.of("data.txt");
String text = Files.readString(p);
Files.writeString(p, "hello");
```

### Serialization
Converting an object to a byte stream (to store or send) and back (**deserialization**).

```java
class User implements Serializable {
    private static final long serialVersionUID = 1L;   // version control
    private String name;
    private transient String password;                  // not serialized
    private static int count;                           // static: not serialized
}
try (ObjectOutputStream out = new ObjectOutputStream(new FileOutputStream("u.ser"))) {
    out.writeObject(new User());
}
```
- Class must implement `Serializable` (marker interface); all non-transient fields must be serializable too.
- `transient` and `static` fields are skipped; after deserialization transient fields get default values.
- If a parent class is not serializable, it needs an accessible no-arg constructor.
- Java native serialization has security risks (deserialization attacks); prefer JSON/Protobuf and never deserialize untrusted data.
- `Externalizable` gives full control (`writeExternal`/`readExternal`).

### Reflection
Inspect and manipulate classes, methods and fields at **runtime**.

```java
Class<?> c = Class.forName("com.example.User");
Object o = c.getDeclaredConstructor().newInstance();
Method m = c.getDeclaredMethod("getName");
m.setAccessible(true);                    // can break encapsulation
Object result = m.invoke(o);
```
Used by frameworks (Spring, Hibernate, JUnit). Downsides: slower, bypasses safety, harder to maintain; modules restrict deep reflection.

### Annotations
Metadata attached to code: `@Override`, `@Deprecated`, `@SuppressWarnings`, `@FunctionalInterface`, `@SafeVarargs`.

```java
@Retention(RetentionPolicy.RUNTIME)   // SOURCE, CLASS, RUNTIME
@Target(ElementType.METHOD)
@interface Audit { String value() default ""; }
```

### JDBC (brief)

```java
try (Connection con = DriverManager.getConnection(url, user, pwd);
     PreparedStatement ps = con.prepareStatement("SELECT * FROM emp WHERE id = ?")) {
    ps.setInt(1, 5);
    try (ResultSet rs = ps.executeQuery()) {
        while (rs.next()) System.out.println(rs.getString("name"));
    }
}
```
`PreparedStatement` vs `Statement`: precompiled, **prevents SQL injection**, faster for repeated queries. Use connection pools (HikariCP).

---

## 27. Inner Classes, Immutability, Cloning, Misc

### Nested / Inner classes

| Type | Description |
|---|---|
| **Static nested** | `static class` inside another; no outer instance needed |
| **Inner (non-static)** | Tied to an outer instance; can access its members |
| **Local** | Declared inside a method |
| **Anonymous** | Unnamed, one-off implementation: `new Runnable() { public void run() {} }` |

### Creating an immutable class

1. Make the class `final`.
2. Make all fields `private final`.
3. No setters.
4. Initialize via constructor.
5. **Defensively copy** mutable inputs and outputs (collections, arrays, `Date`).

```java
public final class Employee {
    private final String name;
    private final List<String> skills;

    public Employee(String name, List<String> skills) {
        this.name = name;
        this.skills = List.copyOf(skills);               // defensive copy
    }
    public String getName() { return name; }
    public List<String> getSkills() { return skills; }  // already unmodifiable
}
```
Or use a `record`.

### Cloning: shallow vs deep

| Shallow copy | Deep copy |
|---|---|
| Copies field values; **object references are shared** | Recursively copies referenced objects too |
| Default `Object.clone()` (class must implement `Cloneable`) | Manual clone, copy constructor, or serialization |

Prefer **copy constructors or factory methods** to `clone()` (which is considered broken).

### Other frequently asked topics

- **Static vs dynamic binding:** static (compile time) for `private`, `static`, `final` methods and overloading; dynamic (runtime) for overridden instance methods.
- **Shadowing vs hiding:** local variable shadows a field; static method in subclass hides parent's static method.
- **`instanceof`:** returns false for `null`.
- **Varargs:** `void f(int... nums)`; must be the last parameter; treated as an array.
- **Array vs ArrayList:** array is fixed size, holds primitives, faster, covariant; ArrayList is resizable, holds objects, type-safe with generics.
- **`Arrays.asList` vs `List.of`:** `asList` is fixed-size, writeable via `set`, allows nulls; `List.of` is fully immutable, no nulls.
- **Initializer blocks:** `{ }` instance initializer runs before constructor body.
- **Command-line args:** `args` in `main`.
- **Classpath vs module path.**
- **JIT, HotSpot tiered compilation.**
- **JAR, WAR, EAR:** Java ARchive, Web ARchive, Enterprise ARchive.
- **Wrapper `Integer.MAX_VALUE + 1`** overflows to `Integer.MIN_VALUE`.
- **`char` in switch / `String` in switch** (since Java 7) supported; `long`, `float`, `double`, `boolean` not.
- **Can main be `final`?** Yes. **Can a class have multiple main methods?** Yes (overloads), only the standard signature is the entry point.
- **Is `String[] args` required to be named `args`?** No.
- **Daemon vs user thread.**
- **Serializable vs Externalizable.**
- **WeakHashMap, IdentityHashMap.**
- **Object.clone() protected.**
- **Garbage collection of `static` variables:** collected only when the class is unloaded.

---

## 28. Design Patterns and SOLID

### SOLID

| Principle | Meaning |
|---|---|
| **S**ingle Responsibility | A class has one reason to change |
| **O**pen/Closed | Open for extension, closed for modification |
| **L**iskov Substitution | Subtypes must be usable wherever the parent is expected |
| **I**nterface Segregation | Many small, specific interfaces beat one fat interface |
| **D**ependency Inversion | Depend on abstractions, not concretions (basis of Dependency Injection) |

### Common design patterns

| Category | Patterns | One-liner |
|---|---|---|
| **Creational** | Singleton | One instance globally |
| | Factory / Abstract Factory | Create objects without exposing concrete class |
| | Builder | Step-by-step construction of complex objects |
| | Prototype | Create by cloning |
| **Structural** | Adapter | Make incompatible interfaces work together |
| | Decorator | Add behavior dynamically (e.g., `BufferedReader` wrapping `FileReader`) |
| | Facade | Simplified interface to a subsystem |
| | Proxy | Placeholder controlling access (Spring AOP) |
| **Behavioral** | Observer | Notify dependents on change |
| | Strategy | Swap algorithms at runtime (`Comparator`) |
| | Template Method | Skeleton in base class, steps in subclasses |
| | Iterator | Sequential access (`Iterator`) |

### Builder example

```java
public class Pizza {
    private final String size; private final boolean cheese;
    private Pizza(Builder b) { size = b.size; cheese = b.cheese; }
    public static class Builder {
        private String size; private boolean cheese;
        public Builder size(String s) { size = s; return this; }
        public Builder cheese(boolean c) { cheese = c; return this; }
        public Pizza build() { return new Pizza(this); }
    }
}
Pizza p = new Pizza.Builder().size("L").cheese(true).build();
```

---

## 29. Rapid-Fire Interview Questions

**Core**

1. *JDK vs JRE vs JVM?* JDK = JRE + dev tools; JRE = JVM + libraries; JVM runs bytecode.
2. *Why is Java platform independent?* Source compiles to bytecode that any JVM can run.
3. *Is Java pass-by-value or reference?* Always pass-by-value (references are passed by value).
4. *Can we have multiple public classes in one file?* No; only one public top-level class, and the file must match its name.
5. *What happens if you don't write `main`?* Compiles, but fails at run: "main method not found".
6. *What is the default value of a local variable?* None; must be initialized, or compile error.
7. *What is the size of `boolean`?* JVM dependent (commonly 1 byte in arrays, 4 bytes as a local).
8. *Difference between `int` and `Integer`?* Primitive vs wrapper object (nullable, usable in collections).

**OOP**

9. *Can we override private/static/final methods?* No.
10. *Can a constructor be private?* Yes (Singleton, utility classes).
11. *What is the diamond problem?* Ambiguity from multiple inheritance; solved with interfaces and explicit `X.super.method()`.
12. *Can an interface extend a class?* No; interface extends interfaces only.
13. *Can we instantiate an abstract class?* No (but an anonymous subclass can).
14. *What is covariant return type?* An override may return a subtype of the parent's return type.
15. *Composition vs Inheritance?* HAS-A (flexible, loosely coupled) vs IS-A (tight coupling); prefer composition.

**Strings / Memory**

16. *Why is String immutable?* Pooling, security, thread safety, cached hash.
17. *How many objects does `new String("a")` create?* 1 or 2 (heap object, plus pool entry if absent).
18. *Where are String literals stored?* String pool in heap (since Java 7).
19. *StackOverflowError vs OutOfMemoryError?* Stack exhausted (deep recursion) vs heap/metaspace exhausted.
20. *What is a memory leak in Java?* Objects still referenced but never used again.
21. *What are GC roots?* Local variables on thread stacks, static fields, JNI references, active threads.

**Collections**

22. *ArrayList vs LinkedList?* Array vs doubly-linked list; ArrayList wins for random access.
23. *HashMap vs HashSet?* Key-value vs unique elements (HashSet uses HashMap internally).
24. *How does HashMap handle collisions?* Chaining via linked list, converted to a Red-Black tree at 8 entries (capacity >= 64).
25. *Why is HashMap capacity a power of 2?* Allows fast index calculation using `(n-1) & hash`.
26. *Can a HashMap key be null? Mutable?* One null key allowed; mutable keys are dangerous (hash changes).
27. *Why use `ConcurrentHashMap` over `synchronizedMap`?* Finer-grained locking and CAS, so far better scalability.
28. *Iterator vs ListIterator?* ListIterator is bidirectional and for lists only; supports `add`/`set`.
29. *HashSet vs TreeSet vs LinkedHashSet?* Unordered O(1), sorted O(log n), insertion-ordered O(1).
30. *Why doesn't Map extend Collection?* Map holds key-value pairs, which doesn't fit `Collection`'s single-element model.

**Concurrency**

31. *`synchronized` vs `volatile`?* Mutual exclusion + visibility vs visibility only.
32. *What is a daemon thread?* Background service thread that doesn't block JVM shutdown.
33. *How to avoid deadlock?* Lock ordering, timeouts, minimal lock scope.
34. *`wait()` vs `sleep()`?* `wait` releases the lock; `sleep` doesn't.
35. *Why are `wait/notify` in `Object`?* Locks (monitors) are per-object.
36. *Runnable vs Callable?* Callable returns a value and may throw checked exceptions.
37. *What is thread starvation?* A thread is perpetually denied resources.
38. *What is `ThreadLocal`?* Per-thread variable copy; clean up in pools.
39. *What are virtual threads?* JVM-managed lightweight threads (Java 21) for scalable blocking I/O.

**Exceptions / Misc**

40. *Checked vs unchecked?* Compile-time enforced vs runtime bug-type exceptions.
41. *Can `finally` be skipped?* Only via `System.exit`, JVM crash, or infinite loop/thread death.
42. *Can we have `try` without `catch`?* Yes, with `finally` (or try-with-resources).
43. *`final` vs `finally` vs `finalize`?* Modifier vs cleanup block vs deprecated GC hook.
44. *`throw` vs `throws`?* Statement that throws vs signature declaration.
45. *What is `transient`?* Excludes a field from serialization.
46. *What is `serialVersionUID`?* Version ID to verify serialized/deserialized class compatibility.
47. *Autoboxing pitfalls?* NPE on unboxing null, `==` on cached/uncached `Integer`, performance in loops.
48. *Is `main` thread a daemon?* No, user thread.
49. *What is a functional interface?* Exactly one abstract method; target type for lambdas.
50. *`map()` vs `flatMap()`?* One-to-one transform vs one-to-many flatten.

---

## 30. Common Coding Questions

### Reverse a string
```java
String rev = new StringBuilder(s).reverse().toString();
```

### Palindrome check
```java
boolean isPal(String s) {
    int i = 0, j = s.length() - 1;
    while (i < j) if (s.charAt(i++) != s.charAt(j--)) return false;
    return true;
}
```

### Fibonacci (iterative)
```java
long a = 0, b = 1;
for (int i = 0; i < n; i++) { long t = a + b; a = b; b = t; }   // a is fib(n)
```

### Factorial
```java
long fact(int n) { return n <= 1 ? 1 : n * fact(n - 1); }
```

### Prime check
```java
boolean isPrime(int n) {
    if (n < 2) return false;
    for (int i = 2; (long) i * i <= n; i++) if (n % i == 0) return false;
    return true;
}
```

### Find duplicates / character frequency
```java
Map<Character, Integer> freq = new HashMap<>();
for (char c : s.toCharArray()) freq.merge(c, 1, Integer::sum);

// Streams
Map<Character, Long> f = s.chars().mapToObj(c -> (char) c)
        .collect(Collectors.groupingBy(Function.identity(), Collectors.counting()));
```

### First non-repeating character
```java
Map<Character, Integer> m = new LinkedHashMap<>();
for (char c : s.toCharArray()) m.merge(c, 1, Integer::sum);
for (var e : m.entrySet()) if (e.getValue() == 1) return e.getKey();
```

### Anagram check
```java
char[] a = s1.toCharArray(), b = s2.toCharArray();
Arrays.sort(a); Arrays.sort(b);
boolean anagram = Arrays.equals(a, b);
```

### Swap two numbers without a temp
```java
a = a + b; b = a - b; a = a - b;      // or XOR: a ^= b; b ^= a; a ^= b;
```

### Second highest number (streams)
```java
Optional<Integer> second = list.stream().distinct().sorted(Comparator.reverseOrder()).skip(1).findFirst();
```

### Binary search
```java
int bs(int[] arr, int key) {
    int lo = 0, hi = arr.length - 1;
    while (lo <= hi) {
        int mid = lo + (hi - lo) / 2;          // avoids overflow
        if (arr[mid] == key) return mid;
        if (arr[mid] < key) lo = mid + 1; else hi = mid - 1;
    }
    return -1;
}
```

### Detect deadlock demo (for understanding)
```java
Object a = new Object(), b = new Object();
new Thread(() -> { synchronized (a) { sleep(); synchronized (b) { } } }).start();
new Thread(() -> { synchronized (b) { sleep(); synchronized (a) { } } }).start();
```

### LRU Cache with LinkedHashMap
```java
class LRU<K, V> extends LinkedHashMap<K, V> {
    private final int cap;
    LRU(int cap) { super(16, 0.75f, true); this.cap = cap; }   // true = access order
    @Override protected boolean removeEldestEntry(Map.Entry<K, V> e) { return size() > cap; }
}
```

---

## Final Preparation Checklist

- [ ] Explain JDK/JRE/JVM and the compile-run flow without notes.
- [ ] Draw stack vs heap and explain where each variable lives.
- [ ] Explain G1 vs ZGC vs Parallel, and the generational heap.
- [ ] Write `equals`/`hashCode` and explain the contract.
- [ ] Explain HashMap internals (hashing, buckets, resize, treeification).
- [ ] Explain fail-fast vs fail-safe with an example.
- [ ] Write a producer-consumer and a deadlock example.
- [ ] Explain `synchronized` vs `volatile` vs atomic vs `ReentrantLock`.
- [ ] Use streams, `Optional` and lambdas fluently.
- [ ] Know what's new in Java 17, 21 and 25 (records, sealed, virtual threads, pattern matching).
- [ ] Practice 10 coding problems in each of: strings, arrays, collections, recursion.

*Good luck with the interview!*
