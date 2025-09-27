# The Angara Programming Language Guide

## Foreword: Philosophy

Angara is a modern, statically-typed systems programming language designed for clarity, safety, and performance. It compiles to human-readable C, providing a transparent and powerful bridge to existing low-level ecosystems.

The core philosophy of Angara rests on three pillars:

1.  **Explicit is Better than Implicit:** The language requires explicit type annotations (as <type>), making code self-documenting and easier to reason about. There are no complex, "magic" type inference rules that can obscure the programmer's intent.
    
2.  **Safety by Default:** Modern features like optionals (?), algebraic data types (enum), and a strict distinction between safe Angara code and the foreign interface provide strong compile-time guarantees against common errors like null pointer exceptions.
    
3.  **Pragmatic Interoperability:** Angara embraces the real world. Instead of reinventing every wheel, its first-class Foreign Function Interface (FFI) allows developers to directly and efficiently call into the vast, battle-tested ecosystem of C libraries, from libc to custom hardware drivers.
    

## Chapter 1: The Basics

### 1.1. Variables and Constants

All variables and constants must be declared with an explicit type. The let keyword declares a mutable variable, while const declares an immutable constant.

```angara
// A mutable 64-bit integer, initialized to 10.
let score as i64 = 10;
score = score + 5; // Valid

// An immutable string constant.
const name as string = "lumina";
// name = "Angara"; // COMPILE ERROR: Cannot assign to a 'const'.

// Declarations without an initializer default to a zero-equivalent value (0, false, nil).
let player_id as i64; // Initialized to 0
```

### 1.2. Primitive Types

Angara provides a rich set of primitive types for common data.

| Type | Description | C Equivalent | Example |
| :--- | :--- | :--- | :--- |
| `i8`, `i16`, `i32`, `i64` | Signed integers of various sizes. | `int8_t`, etc. | `let x as i32 = -100;` |
| `u8`, `u16`, `u32`, `u64` | Unsigned integers. | `uint8_t`, etc. | `let size as u64 = 4096;` |
| `f32`, `f64` | 32-bit and 64-bit floating-point numbers. | `float`, `double` | `const PI as f64 = 3.14159;`|
| `bool` | A boolean value. | `bool` | `let active as bool = true;` |
| `string` | A UTF-8 encoded, immutable string. | `const char*` | `const greeting = "Hello";` |
| `nil` | Represents the absence of a value. | (Special) | `let no_value as nil = nil;`|

### 1.3. Comments

Angara uses C-style single-line comments.

```angara
// This is a single-line comment.
let x as i64 = 10; // This comment is at the end of a line.
```
  

### 1.4. Operators

Angara supports standard arithmetic, comparison, logical, and compound assignment operators.

-   **Arithmetic:**  +, -, *, /, % (modulo)
    
-   **Comparison:**  ==, !=, <, >, <=, >=
    
-   **Logical:**  && (and), || (or), ! (not)
    
-   **Assignment:**  =, +=, -=
    

### 1.5. Control Flow

#### if / orif / else

The if statement allows for conditional execution. The condition can be any expression that evaluates to a bool.

```angara
let score as i64 = 85;
if (score > 90) {
  io.println(1, "Excellent!");
} orif (score > 70) {
  io.println(1, "Good job.");
} else {
  io.println(1, "Keep trying!");
}`
  ```

#### while Loops

Executes a block of code as long as a condition is true.

```angara
let i as i32 = 0;
while (i < 5) {
  io.println(1, "Looping: " + string(i));
  i = i + 1;
}
```

  

#### for Loops

Angara supports both C-style for loops and for-in loops for iterating over collections.
```angara
// C-style for loop
for (let i as i32 = 0; i < 5; i = i + 1) {
  io.println(1, "C-style for: " + string(i));
}

// For-in loop over a list
let names as list<string> = ["Angara", "Ulumina"];
for name in names {
  io.println(1, "Hello, " + name + "!");
}
```


----------

## Chapter 2: Compound Types

### 2.1. Lists

A list is an ordered, homogeneous collection of values. The type of its elements must be specified.

```angara
let scores as list<i64> = [98, 85, 100, 92];
let first_score = scores[0]; // Access via subscript

scores.push(77); // Add an element
```
  

### 2.2. Records

A record is a collection of key-value pairs, similar to a dictionary or map. There are two kinds of records:

#### Inline (Struct-like) Records

The shape is defined directly in the type annotation. This is the preferred, type-safe method.



```angara
let user as {name: string, id: i64, active: bool} = {
  name: "root",
  id: 0,
  active: true
};

io.println(1, "User ID: " + string(user.id));
```
  

#### Generic Records

The bare record type represents a dynamic dictionary where keys are strings and values can be of any type.

```angara
// A function returning a dynamic record
func get_config() -> record {
  return { path: "/etc/app.conf", retries: 5 };
}

let config = get_config();
// Access requires a type assertion by the programmer.
let path as string = config["path"];
```
  

----------

## Chapter 3: Functions and Modularity

### 3.1. Defining Functions

Functions are declared with the func keyword. All parameters and the return type must be explicitly annotated. A function that returns nothing has a return type of nil.

```angara
func greet(name as string, punctuation as string) -> string {
  return "Hello, " + name + punctuation;
}

func log_message(message as string) -> nil {
  // This function does not return a value.
  io.println(1, message);
}

let greeting = greet("Angara", "!");
log_message(greeting);
```
  

### 3.2. Modules

Code can be organized into different files, or "modules." The attach keyword is used to import symbols from another module.

```angara
// In file: utils.an
export func double(x as i64) -> i64 {
  return x * 2;
}

// In file: main.an
attach utils; // Import the entire module

export func main() -> i64 {
  let result = utils.double(10); // Access via module name
  return result; // returns 20
}
```
  

----------

## Chapter 4: The Type System In-Depth

### 4.1. Optionals and Null Safety

Any type can be made "optional" by appending a ?. An optional type can hold either a value of its base type or nil. This is Angara's primary mechanism for preventing null reference errors.

```angara
// This function might find a user, or it might not.
func find_user(id as i64) -> record? {
  if (id == 0) {
    return { name: "root" };
  }
  return nil;
}
```
  

Optionals must be safely unwrapped before use:

#### if let Binding

This is the safest way to unwrap an optional. It creates a new, non-optional constant that is only available inside the if block.

```angara
let user_opt = find_user(0);
if (let user = user_opt) {
  // Inside this block, `user` is a guaranteed non-nil record.
  io.println(1, "Found user: " + user.name);
} else {
  io.println(1, "User not found.");
}
```

#### Nil Coalescing (`??`)

The `??` operator provides a default value if the optional is `nil`.

```angara
let user_name as string = find_user(1)?.name ?? "Guest"; // user_name will be "Guest"
```
  

### 4.2. Enums and Pattern Matching

An enum defines a type that can be one of several possible variants. Each variant can optionally hold associated data. This is also known as an Algebraic Data Type (ADT).

```angara
enum WebEvent {
  PageLoad,
  KeyPress(string),
  Click({x: i64, y: i64})
}
```

The `match` expression is the primary way to interact with enums. It is exhaustive, meaning the compiler will ensure you have handled all possible variants.

```angara
func describe_event(event as WebEvent) -> string {
  let description = match (event) {
    case WebEvent.PageLoad: { "User loaded a page." },
    
    // The value inside KeyPress is "destructured" into the `key` constant.
    case WebEvent.KeyPress(key): { "User pressed: " + key },
    
    case WebEvent.Click(pos): { "User clicked at " + string(pos.x) },

    // A wildcard `_` can handle any unlisted cases.
    case _: { "An unknown event occurred." }
  };
  return description;
}
```
  

### 4.3. Data Blocks

A data block defines a simple, C-style struct. It is a pure aggregation of state and has no methods. An implicit constructor is generated based on its fields.

```angara
data Point {
  const x as f64;
  const y as f64;
}

// The implicit constructor is called like a function.
let p = Point(10.5, -3.0);
```


#### 4.5. The `any` Type: The Dynamic Escape Hatch

In a language that prioritizes explicit typing and safety, there are still scenarios where you need to work with a value whose type is not known at compile time. This is common when interacting with dynamic data sources, building heterogeneous collections, or implementing certain advanced algorithms.

For these situations, Angara provides a special "top type" called `any`.

**What is `any`?**

A variable of type `any` can hold a value of **any other type** in Angara—an `i64`, a `string`, an instance of a class, a `list`, `nil`, or even another `any`. It acts as a universal, type-safe container for dynamic values.

```angara
// A variable of type 'any' can hold values of different types over its lifetime.
let container as any;

container = 10;           // Now holds an i64
container = "Hello, Angara"; // Now holds a string
container = { id: 123 };  // Now holds a record
```

#### When to Use `any`

The `any` type should be used sparingly but is essential in a few key scenarios:

1.  **Heterogeneous Collections:** When you need a list that can hold values of different types.
    ```angara
    // A list that can hold strings, integers, and booleans.
    let mixed_data as list<any> = ["config_version", 2, true];
    ```
2.  **Working with Dynamic Data:** When parsing data from an external source like a JSON file or a message queue, the structure might not be known at compile time. A function parsing JSON might return a `record?`, which is a dynamic dictionary where values are effectively of type `any`.
3.  **Advanced Polymorphism:** When writing functions that need to operate on a wide variety of types that do not share a common `contract`.

#### The Golden Rule: `any` Must Be Checked

The flexibility of `any` comes with a crucial responsibility. When you have a value of type `any`, the Angara compiler can no longer provide its usual compile-time safety guarantees. It cannot know if the value is a `string` or an `i64`, so it cannot check if an operation like string concatenation or arithmetic is valid.

To bring a value from the dynamic world of `any` back into the statically-typed world, you must perform a **runtime type check**. Angara provides the `is` operator for this purpose.

The `is` operator, when used in an `if` statement, performs **type narrowing**.

```angara
func process_value(value as any) -> nil {
  io.println(1, "Processing a dynamic value...");

  if (value is string) {
    // INSIDE THIS BLOCK: The compiler now knows `value` is a string.
    // You can safely call string methods or use it in concatenation.
    io.println(1, "It's a string: " + value.to_uppercase());

  } orif (value is i64) {
    // INSIDE THIS BLOCK: The compiler now knows `value` is an i64.
    // You can safely perform arithmetic on it.
    io.println(1, "It's an integer. Doubled is: " + string(value * 2));

  } orif (value is list<string>) {
    // The `is` operator also works with compound types.
    io.println(1, "It's a list of strings with " + string(len(value)) + " elements.");
  
  } else {
    io.println(1, "It's some other type we don't handle.");
  }
}

let data as list<any> = ["hello", 42, ["a", "b"]];
process_value(data[0]); // Prints: It's a string: HELLO
process_value(data[1]); // Prints: It's an integer. Doubled is: 84
process_value(data[2]); // Prints: It's a list of strings...
```

#### Type Assertions with `any`

Because Angara requires explicit types on all declarations, you can also perform a **type assertion** when assigning a value of type `any` to a variable with a specific type.

```angara
func get_dynamic_data() -> any {
  return 123; // Returns an i64 boxed in an `any`
}

// The programmer asserts that they KNOW the dynamic data will be an i64.
let my_number as i64 = get_dynamic_data();

// This is now a valid operation.
let doubled = my_number * 2;
```

**Warning:** This is a powerful feature that should be used with care. If the assertion is wrong—for example, if `get_dynamic_data()` returned a `string` instead—your program will encounter a **runtime error** when `my_number` is used in an operation that expects an integer. The `if value is <type>` pattern is always the safest way to handle `any`.

#### Summary

*   `any` is Angara's tool for working with dynamic data.
*   Use it for heterogeneous collections or when the type of a value cannot be known at compile time.
*   **Always** use the `is` operator in an `if` statement to safely check the type of an `any` value before using it.
*   Use explicit type annotations to perform a type assertion when you are certain about the underlying type of an `any` value, but understand the runtime risks.
  

----------

## Chapter 7: Foreign Function Interface (FFI)

The FFI is Angara's gateway to the C world. It allows for direct, efficient interoperability with existing C libraries.

### 5.1. foreign Declarations

The foreign keyword is used to declare C headers, functions, and data structures.

```angara
// 1. Declare the C header file. Must end with a semicolon.
foreign "unistd.h";

// 2. Declare the shape of a C struct.
foreign data utsname {
  const sysname as string;
  const machine as string;
}

// 3. Declare a C function. It has no body.
foreign func getpid() -> i32;
foreign func uname(buffer as c_ptr) -> i32;
```
  

### 5.2. The c_ptr and sizeof

-   c_ptr: A special, opaque type that represents a raw C pointer (like void*).
    
-   sizeof<T>(): A compile-time expression that returns the size in bytes of a C struct or an Angara primitive type.
    

### 5.3. retype Operator

The retype operator is a **compile-time instruction** that tells the type checker to treat a c_ptr as if it were a pointer to a specific foreign data type, allowing for safe field access.

```angara
// Use malloc from stdlib.h to get a raw memory pointer.
foreign "stdlib.h";
foreign func malloc(size as u64) -> c_ptr;

// Allocate memory for a utsname struct.
let buf as c_ptr = malloc(sizeof<utsname>());

// Call the C function.
uname(buf);

// Use `retype` to safely access the fields.
let os_name = retype<utsname>(buf).sysname;
io.println(1, "OS is: " + os_name);
```

## Chapter 6: Object-Oriented Programming

Angara embraces a powerful and flexible object-oriented model that combines traditional class-based inheritance with modern, composition-focused features. This allows you to build complex, maintainable systems by choosing the abstraction that best fits your problem.

The OOP system is built on three core concepts:
*   **`class`**: A blueprint for creating objects that bundle state (data) and behavior (methods).
*   **`contract`**: An interface that defines a "shape" or a set of capabilities that a class must provide.
*   **`trait`**: A reusable collection of methods that can be "mixed into" a class to provide shared behavior.

### 6.1. Classes: The Foundation

A `class` is the fundamental building block of Angara's OOP system. It defines a template for creating objects (called instances).

#### Defining a Class

A class can contain fields (defined with `let` or `const`) and methods (defined with `func`).

```angara
class Player {
  // Fields store the state of each instance.
  let name as string;
  let score as i64 = 0;
  const id as u32;

  // Methods define the behavior of the instance.
  func add_score(points as i64) -> nil {
    // The `this` keyword refers to the current instance of the class.
    this.score = this.score + points;
  }

  func describe() -> string {
    return "Player " + this.name + " (ID: " + string(this.id) + ") has " + string(this.score) + " points.";
  }
}
```

#### Instantiation and Constructors (`init`)

You create an instance of a class by calling it like a function. By default, a class has a basic constructor that takes no arguments. To create a custom constructor, you must define a special method named `init`.

```angara
class Player {
  let name as string;
  let score as i64;
  const id as u32;

  // This is the constructor. It's called when a new Player is created.
  func init(this, name as string, id as u32) -> nil {
    this.name = name;
    this.id = id;
    this.score = 0; // Initialize score to a default value.
  }
  
  // ... other methods
}

// Now, we call the class with the arguments defined in `init`.
let player1 = Player("Alice", 101);
io.println(1, player1.describe()); // Prints: Player Alice (ID: 101) has 0 points.
```

### 6.2. Inheritance: The "Is-A" Relationship

Inheritance allows a class (the subclass) to derive from another class (the superclass). The subclass automatically receives all the fields and methods of its superclass. This is used to model an "is-a" relationship (e.g., a `Player` *is an* `Entity`).

```angara
class Entity {
  let x as f64;
  let y as f64;

  func move(this, dx as f64, dy as f64) -> nil {
    this.x = this.x + dx;
    this.y = this.y + dy;
  }
}

// Player inherits from Entity using the `inherits` keyword.
class Player inherits Entity {
  let name as string;

  // Player now has fields x, y, and name, and the move() method.
}

let p = Player();
p.name = "Bob";
p.x = 10.0;
p.move(5.0, 0.0); // p.x is now 15.0
```

#### Overriding and `super`

A subclass can provide its own implementation for a method inherited from its superclass (overriding). The `super` keyword is used to call the superclass's version of a method from within the subclass.

```angara
class Player inherits Entity {
  let name as string;

  func init(this, name as string, x as f64, y as f64) -> nil {
    // Call the superclass's constructor to initialize its fields.
    // In Angara, this is done by calling `super()`. A custom `init`
    // in the superclass would be called here.
    super(); 
    this.name = name;
    this.x = x;
    this.y = y;
  }

  // Override the `move` method.
  func move(this, dx as f64, dy as f64) -> nil {
    io.println(1, this.name + " is moving...");
    // Call the original implementation from Entity using `super`.
    super.move(dx, dy);
  }
}
```

### 6.3. Contracts: Defining Shape

A `contract` is an interface. It is a blueprint that defines a set of required public fields and method signatures. It contains no implementations. When a class `signs` a contract, it makes a promise to the compiler that it will provide concrete implementations for everything defined in that contract.

Contracts are used to write polymorphic code that can operate on any object, as long as it fulfills the required shape.

```angara
// A contract for any object that can be damaged.
contract IsDamageable {
  let health as i64; // Requires a public field named 'health'.
  
  // Requires a public method with this exact signature.
  // Note: There is no body.
  func take_damage(amount as i64) -> nil;
}

// Player now signs the contract.
class Player inherits Entity signs IsDamageable {
  let name as string;
  // This field fulfills the contract's requirement. It must be public.
public:
  let health as i64; 
private:
  // ... other private fields

  func init(this, ...) { ... }

  // This method fulfills the contract's requirement.
  func take_damage(this, amount as i64) -> nil {
    this.health = this.health - amount;
  }
}

// A generic function that can damage ANY object that signs the contract.
func attack(target as IsDamageable) -> nil {
  io.println(1, "Attacking target!");
  target.take_damage(10);
}

let p = Player("Carol", 100);
attack(p); // This is valid because Player fulfills the IsDamageable contract.
```

### 6.4. Traits: Sharing Behavior

A `trait` is a reusable collection of **method implementations**. It is used to "mix in" behavior to multiple classes that do not share an inheritance relationship. A trait cannot have fields; it is pure behavior.

```angara
// A trait that provides logging functionality.
trait Logger {
  func log(this, message as string) -> nil {
    // `this` inside a trait refers to the instance of the class that USES the trait.
    // It can even access fields of the using class, like `this.name`.
    io.println(1, "[LOG from " + this.name + "]: " + message);
  }
}

// Player now uses the Logger trait.
class Player inherits Entity signs IsDamageable uses Logger {
  let name as string;
  public: let health as i64;
  
  // ... other methods ...
}

class Monster uses Logger {
  let name as string;
  // ...
}

let p = Player("Dave", 100);
p.log("Ready for action!"); // The log() method is now part of Player.

let m = Monster();
m.name = "Goblin";
m.log("Grrr..."); // The Monster class also has the log() method.
```

### When to Use What: A Quick Guide

Choosing the right tool is key to good design.

| Construct | Purpose | Use When You Want To... | Keyword |
| :--- | :--- | :--- | :--- |
| **Inheritance**| Model an **"is-a"** relationship. | Share both code and a common identity. (A `Car` is a `Vehicle`). | `inherits` |
| **Contract** | Define a **shape** or capability. | Enforce that different types share a common API without sharing code. (A `Car` and a `Bicycle` both fulfill the `IsTransportable` contract). | `signs` |
| **Trait** | **Share implementation** (behavior). | Add the same methods to unrelated classes. (A `Car` and a `DatabaseConnection` can both use a `Logger` trait). | `uses` |


Of course. Documenting the ABI (Application Binary Interface) is crucial for enabling advanced users and C developers to extend Angara. You are wise to keep it concise, as ABIs can evolve. This chapter will focus on the core concepts and patterns.

Here is a short but comprehensive chapter on the Angara ABI for native modules.

---

## Chapter 7: The Native ABI (Application Binary Interface)

One of Angara's most powerful features is its seamless interoperability with C. This is made possible by a stable and well-defined Application Binary Interface (ABI). The ABI is a contract that allows compiled C code (in the form of shared libraries, `.so` or `.dylib`) to be loaded directly by the Angara compiler and used as if it were a native Angara module.

This chapter provides a high-level overview for C programmers who wish to create native extensions for Angara.

### 7.1. The Core Concept: `angara_runtime.h`

The entire ABI is defined in a single C header file: `angara_runtime.h`. Any C source file that wishes to become an Angara native module must include this header.

It provides three essential things:
1.  **Data Structures:** The memory layout of all Angara values, most importantly the universal `AngaraObject` tagged union.
2.  **Host API:** A suite of `angara_*` functions that C code can call to create and manipulate Angara values (e.g., `angara_create_string`, `angara_list_push`).
3.  **Module Definition Macros:** A set of C structs and macros used to define the public API of the native module.

### 7.2. The Universal Value: `AngaraObject`

All communication between Angara and C happens through the `AngaraObject` type. It is a tagged union that can represent any Angara value. A set of macros is provided to safely inspect and "unbox" these values.

**Example: Unboxing an `AngaraObject` in C**
```c
// C code inside a native function
void my_native_function(AngaraObject arg) {
    if (IS_I64(arg)) {
        int64_t value = AS_I64(arg);
        // ... do something with the integer ...
    } else if (IS_STRING(arg)) {
        const char* value = AS_CSTRING(arg);
        // ... do something with the string ...
    }
}
```

### 7.3. Defining a Native Module

A native module is a C shared library that exports a special entry point function. The Angara compiler calls this function at compile-time to discover the module's public API.

This API is defined as a C array of `AngaraFuncDef` structs.

#### Exporting a Global Function

To export a simple function, you define its C implementation and then create an entry in the definition table.

**Example: `math.c`**
```c
#include "angara_runtime.h"
#include <math.h>

// 1. The C implementation. It must have this generic signature.
static AngaraObject native_sqrt(int arg_count, AngaraObject args[]) {
    if (arg_count != 1 || !IS_F64(args[0])) {
        angara_throw_error("sqrt() requires one f64 argument.");
    }
    double result = sqrt(AS_F64(args[0]));
    return angara_create_f64(result); // Box the result back
}

// 2. The ABI definition.
static const AngaraFuncDef math_defs[] = {
    {
        "sqrt",           // Name in Angara
        native_sqrt,      // Pointer to C function
        "d->d",           // Type signature (double -> double)
        NULL              // Not a constructor
    },
    {NULL, NULL, NULL, NULL}
};

// 3. The module entry point.
const AngaraFuncDef* Angara_math_Init(int* def_count) {
    *def_count = 1;
    return math_defs;
}
```

#### The Type Signature String

The type string is a concise way to declare the function's signature.

| Character | Angara Type |
| :--- | :--- |
| `i` | `i64` |
| `d` | `f64` |
| `s` | `string` |
| `b` | `bool` |
| `a` | `any` |
| `n` | `nil` |
| `l<T>`| `list<T>` |
| `ClassName` | Instance of `ClassName` |
| `...` | Variadic arguments |

The parameters and return type are separated by `->`. For example, `sis->b` means a function that takes a `string`, an `i64`, and a `string`, and returns a `bool`.

### 7.4. Exporting Native Classes

The ABI also allows for exporting entire classes, complete with fields and methods, from C. This is done by defining `AngaraClassDef`, `AngaraMethodDef`, and `AngaraFieldDef` structs. This allows for creating highly efficient, low-level object implementations that are still safe to use from Angara.

For detailed examples, developers should consult the `angara_runtime.h` header directly, as this is an advanced feature and the API is the ultimate source of truth.


## Chapter 8: The Standard Library

Angara comes with a powerful and growing standard library that provides essential functionality for building real-world applications. These modules are implemented as high-performance, native C libraries that expose a clean and idiomatic Angara API.

To use any of these modules, you simply `attach` it by its logical name.

```angara
// Import the file system and advanced string modules.
attach fs;
attach adv_string;

let content = fs.read_file("/etc/hostname");
let padded = adv_string.pad_end(content, 20, " ");
```

### 8.1. `io` - Standard Input/Output

The `io` module provides fundamental functions for interacting with the standard input, output, and error streams.

**Functions:**
*   `write(stream as i64, content as string) -> nil`
    Writes `content` to a specific stream. `1` for standard output, `2` for standard error.
*   `println(stream as i64, content as string) -> nil`
    Same as `write`, but appends a newline character.
*   `flush(stream as i64) -> nil`
    Flushes the output buffer of the specified stream.
*   `read_line() -> string`
    Reads a single line of text from standard input.
*   `read_all() -> string`
    Reads from standard input until the end of the stream is reached.

### 8.2. `fs` - File System

The `fs` module contains functions for interacting with the file system, such as reading and writing files and managing directories.

**Functions:**
*   `read_file(path as string) -> string`
*   `write_file(path as string, content as string) -> nil`
*   `remove_file(path as string) -> nil`
*   `create_dir(path as string) -> nil`
*   `remove_dir(path as string) -> nil`
*   `rename_path(old_path as string, new_path as string) -> nil`
*   `create_symlink(target as string, link_path as string) -> nil`
*   `create_hardlink(old_path as string, new_path as string) -> nil`
*   `exists(path as string) -> bool`
*   `is_file(path as string) -> bool`
*   `is_dir(path as string) -> bool`
*   `is_symlink(path as string) -> bool`

### 8.3. `adv_string` - Advanced String Manipulation

This module provides common string utilities that are not built into the core `string` type.

**Functions:**
*   `get(base as string, index as i64) -> string`
    Returns the character at the given index.
*   `substring(base as string, start as i64, length as i64) -> string`
    Extracts a portion of the string.
*   `is_digit(s as string) -> bool`
    Returns true if the string contains only numeric digits.
*   `is_whitespace(s as string) -> bool`
    Returns true if the string contains only whitespace characters.
*   `pad_end(base as string, length as i64, pad_char as string) -> string`
    Pads the end of the string with `pad_char` until it reaches `length`.

### 8.4. `path` - Path Manipulation

The `path` module provides utilities for working with file system paths in a cross-platform way.

**Functions:**
*   `join(part1 as string, ...) -> string`
    Joins multiple path components with the correct directory separator. (This function is variadic).
*   `basename(p as string) -> string`
    Returns the last component of a path (e.g., `/etc/hostname` -> `hostname`).
*   `dirname(p as string) -> string`
    Returns the directory part of a path (e.g., `/etc/hostname` -> `/etc`).
*   `extension(p as string) -> string`
    Returns the file extension of a path (e.g., `archive.zip` -> `.zip`).

### 8.5. `time` - Time and Measurement

The `time` module provides functions for getting the current time, sleeping, and performance measurement.

**Classes:**
*   `Stopwatch`
    A class for measuring time intervals.
    *   **Constructor:** `time.Stopwatch() -> Stopwatch`
    *   **Methods:**
        *   `elapsed(this) -> f64`: Returns the time in seconds since creation or the last reset.
        *   `reset(this) -> nil`: Resets the stopwatch's start time to now.

**Functions:**
*   `now() -> f64`
    Returns the current system time as a Unix timestamp (seconds since epoch).
*   `sleep(seconds as f64) -> nil`
    Pauses program execution for a given duration.
*   `format_iso(timestamp as f64) -> string`
    Formats a Unix timestamp into an ISO 8601 string (e.g., `YYYY-MM-DDTHH:MM:SSZ`).

### 8.6. `http` - HTTP Client

The `http` module provides a simple way to make HTTP requests.

**Functions:**
*   `request(options as record) -> any`
    Makes an HTTP request. The `options` record should define the `url`, `method`, `headers`, and `body`. The return value is the response body, typically a `string` or `record` (if the response is JSON).

### 8.7. `websocket` - WebSocket Client and Server

This module provides classes for building WebSocket applications.

**Classes:**
*   `WebSocket`
    Represents a single client connection.
    *   **Methods:**
        *   `send(this, message as string) -> nil`
        *   `close(this) -> nil`
        *   `service(this) -> nil`: Services the connection (must be called in a loop).
        *   `is_open(this) -> bool`
*   `Server`
    Represents a WebSocket server.
    *   **Methods:**
        *   `service(this) -> nil`: Services all server connections (must be called in a loop).

**Functions:**
*   `connect(url as string, callbacks as record) -> WebSocket`
    Creates a new client connection. The `callbacks` record must sign the `WebSocketCallbacks` contract.
*   `createServer(port as i64, callbacks as record) -> Server`
    Creates a new server. The `callbacks` record must sign the `WebSocketServerCallbacks` contract.

### 8.8. `amqp` - AMQP (RabbitMQ) Client

The `amqp` module provides an interface for interacting with an AMQP message broker like RabbitMQ.

**Classes:**
*   `Connection`
    Represents a connection to the broker.
    *   **Methods:**
        *   `channel(this) -> Channel`: Opens a new channel on the connection.
        *   `close(this) -> nil`
*   `Channel`
    A multiplexed channel on a connection for performing AMQP operations.
    *   **Methods:**
        *   `queue_declare(this, queue_name as string, passive as bool, durable as bool, exclusive as bool?) -> nil`
        *   `publish(this, exchange as string, routing_key as string, message as string) -> nil`
        *   `consume(this, queue_name as string, timeout_ms as i64?) -> record?`: Consumes one message. Returns `nil` on timeout, or a record that signs the `AmqpMessage` contract.
        *   `ack(this, delivery_tag as i64) -> nil`: Acknowledges a message.
        *   `close(this) -> nil`

**Functions:**
*   `connect(uri as string) -> Connection`
    Connects to an AMQP broker (e.g., `amqp://guest:guest@localhost:5672/`).


## Chapter 9: Concurrency and Threading

Angara provides a simple and direct model for concurrent programming, allowing you to perform tasks in parallel and leverage modern multi-core processors. The model is built around a few core concepts: threads for executing code in parallel, and mutexes for safely sharing data between them.

All concurrency features are built into the language and do not require a separate module to be attached.

### 9.1. Spawning Threads with `spawn`

The primary way to create a new thread of execution is with the built-in `spawn` function. It takes a function to run as its first argument, followed by any arguments that the target function requires.

`spawn` immediately returns a `Thread` object, which acts as a handle to the newly created thread, while the provided function begins executing in the background.

```angara
attach io;
attach time;

// This function will be run on a new thread.
func count_to(n as i64) -> nil {
  for (let i as i32 = 0; i <= n; i = i + 1) {
    io.println(1, "Worker thread: " + string(i));
    time.sleep(0.5);
  }
}

export func main() -> i64 {
  io.println(1, "Main thread: Spawning a worker.");
  
  // Call `spawn`, passing the function to run and its arguments.
  let worker_thread as Thread = spawn(count_to, 5);
  
  io.println(1, "Main thread: Worker has been spawned and is running in the background.");
  io.println(1, "Main thread: Continuing with other work...");
  
  // The main thread can continue its own work here while the worker runs.
  
  // The program will not exit until all threads have completed.
  return 0;
}
```

### 9.2. Retrieving Results with `thread.join()`

Often, you need to wait for a background thread to finish its work and get its return value. The `thread.join()` method serves this purpose.

Calling `join()` on a `Thread` object will **pause the current thread's execution** until the target thread has completed. It then returns the value that was returned by the thread's function.

Because a thread can return a value of any type, the return type of `join()` is `any`.

```angara
attach io;
attach time;

// This function performs a "heavy computation" and returns a result.
func compute_data(input as i64) -> i64 {
  time.sleep(2.0); // Simulate work
  return input * 10;
}

export func main() -> i64 {
  io.println(1, "Main: Spawning computation thread...");
  let computation as Thread = spawn(compute_data, 42);

  io.println(1, "Main: Waiting for computation to finish...");
  
  // This line will block for approximately 2 seconds.
  let result_any as any = computation.join();

  // We must use `is` or a type assertion to safely use the result.
  if (result_any is i64) {
    io.println(1, "Main: Computation finished. Result is: " + string(result_any));
  }
  
  return 0;
}
```

### 9.3. Sharing Data and `Mutex`

When multiple threads need to access and modify the same piece of data (like a shared counter or a list), you must protect that data from being corrupted. If two threads try to modify a value at the exact same time, the result can be unpredictable. This is known as a "race condition."

Angara provides a **Mutex** (Mutual Exclusion) object to prevent race conditions. A mutex is like a lock that only one thread can hold at a time. To safely access shared data, a thread must:
1.  **Lock** the mutex.
2.  Read or modify the shared data.
3.  **Unlock** the mutex, allowing other threads to acquire the lock.

```angara
attach io;
attach time;

// A global list and a mutex to protect it.
let shared_log as list<string> = [];
let log_mutex as Mutex = Mutex();

func worker(id as string) -> nil {
  for (let i as i32 = 0; i < 3; i = i + 1) {
    let message = "Log entry from worker " + id + ", message #" + string(i);

    // --- Critical Section ---
    log_mutex.lock(); // Wait for and acquire the lock
    
    // This is the protected code. Only one thread can be here at a time.
    shared_log.push(message);
    
    log_mutex.unlock(); // Release the lock for other threads
    // --- End Critical Section ---
    
    time.sleep(0.1);
  }
}

export func main() -> i64 {
  // Spawn two workers that will compete for the mutex.
  let t1 = spawn(worker, "A");
  let t2 = spawn(worker, "B");
  
  // Wait for both threads to finish.
  t1.join();
  t2.join();
  
  io.println(1, "--- Final Shared Log ---");
  for entry in shared_log {
    io.println(1, "- " + entry);
  }

  return 0;
}
```

In the example above, even though the workers are running concurrently, the mutex guarantees that each call to `shared_log.push(message)` is an **atomic** operation. Without the lock/unlock calls, the internal state of the list could become corrupted, leading to crashes or incorrect data.


## Chapter 10: Angara Grammar Specification 

**Notation:**
*   `UPPERCASE`: A terminal symbol (a token from the Lexer).
*   `lowercase`: A non-terminal symbol (a rule in the grammar).
*   `->`: "is defined as".
*   `|`: "or".
*   `{ ... }`: Grouping.
*   `[ ... ]`: Optional (0 or 1 time).
*   `( ... )*`: Repetition (0 or more times).
*   `( ... )+`: Repetition (1 or more times).
*   `"text"`: A literal string.

---

#### 1. Top-Level Declarations

```ebnf
program        -> { declaration }* EOF_TOKEN ;

declaration    -> foreign_decl
               | [ "export" ] { class_decl | trait_decl | contract_decl | data_decl | enum_decl | func_decl | var_decl }
               | statement ;

foreign_decl   -> "foreign" { foreign_header | foreign_func | foreign_data } ;

foreign_header -> STRING ";" ;
foreign_func   -> func_decl ; // A func_decl with no body
foreign_data   -> data_decl ; // A data_decl with no constructor logic

var_decl       -> { "let" | "const" } IDENTIFIER "as" type [ "=" expression ] ";" ;
```

#### 2. Statements

```ebnf
statement      -> expr_stmt
               | if_stmt
               | while_stmt
               | for_stmt
               | return_stmt
               | throw_stmt
               | try_stmt
               | break_stmt
               | block_stmt
               | ";" ; // Empty statement

expr_stmt      -> expression ";" ;
if_stmt        -> "if" "(" { expression | let_binding } ")" block_stmt [ "orif" if_stmt | "else" block_stmt ] ;
let_binding    -> "let" IDENTIFIER "=" expression ;
while_stmt     -> "while" "(" expression ")" block_stmt ;
for_stmt       -> "for" "(" { for_initializer | ";" } [ expression ] ";" [ expression ] ")" block_stmt
               | "for" "(" IDENTIFIER "in" expression ")" block_stmt ;
for_initializer-> var_decl | expr_stmt ;
return_stmt    -> "return" [ expression ] ";" ;
throw_stmt     -> "throw" expression ";" ;
try_stmt       -> "try" block_stmt "catch" "(" IDENTIFIER ")" block_stmt ;
break_stmt     -> "break" ";" ;
block_stmt     -> "{" { declaration }* "}" ;
```

#### 3. Type System Declarations

```ebnf
func_decl      -> "func" IDENTIFIER "(" [ param_list ] ")" [ "->" type ] { block_stmt | ";" } ;
param_list     -> parameter { "," parameter }* ;
parameter      -> IDENTIFIER "as" type ;

class_decl     -> "class" IDENTIFIER [ "inherits" IDENTIFIER ] [ "uses" IDENTIFIER { "," IDENTIFIER }* ] [ "signs" IDENTIFIER { "," IDENTIFIER }* ] "{" { class_member }* "}" ;
class_member   -> [ "public" | "private" ] ":"
               | [ "static" ] { var_decl | func_decl } ;

trait_decl     -> "trait" IDENTIFIER "{" { func_decl }* "}" ; // func_decl must have no body
contract_decl  -> "contract" IDENTIFIER "{" { var_decl | func_decl }* "}" ; // func_decl must have no body

data_decl      -> "data" IDENTIFIER "{" { var_decl }* "}" ;
enum_decl      -> "enum" IDENTIFIER "{" [ enum_variant { "," enum_variant }* ] "}" ;
enum_variant   -> IDENTIFIER [ "(" type { "," type }* ")" ] ;
```

#### 4. Type Annotations

```ebnf
type           -> base_type [ "?" ] ;
base_type      -> simple_type | generic_type | record_type | function_type ;
simple_type    -> IDENTIFIER | "nil" | "string" | "i64" | ... | "c_ptr" ;
generic_type   -> "list" "<" type ">" ;
record_type    -> "{" [ record_field { "," record_field }* ] "}" ;
record_field   -> IDENTIFIER ":" type ;
function_type  -> "function" "(" [ type { "," type }* ] ")" "->" type ;
```

#### 5. Expressions (in order of precedence, lowest to highest)

```ebnf
expression     -> assignment ;
assignment     -> call [ assignment_op assignment ] ;
assignment_op  -> "=" | "+=" | "-=" | "*=" | "/=" ;

ternary        -> nil_coalescing [ "?" expression ":" ternary ] ;
nil_coalescing -> logical_or [ "??" nil_coalescing ] ;
logical_or     -> logical_and { "||" logical_and }* ;
logical_and    -> equality { "&&" equality }* ;
equality       -> comparison { ( "!=" | "==" ) comparison | "is" type }* ;
comparison     -> term { ( ">" | ">=" | "<" | "<=" ) term }* ;
term           -> factor { ( "-" | "+" ) factor }* ;
factor         -> unary { ( "/" | "*" | "%" ) unary }* ;

unary          -> { "!" | "-" } unary
               | call ;

call           -> primary { "(" [ arg_list ] ")" | "." IDENTIFIER | "[" expression "]" }* ;
arg_list       -> expression { "," expression }* ;

primary        -> NUMBER_INT | NUMBER_FLOAT | STRING | "true" | "false" | "nil"
               | IDENTIFIER
               | "this"
               | "super" [ "." IDENTIFIER ]
               | "(" expression ")"
               | list_literal
               | record_literal
               | match_expr
               | sizeof_expr
               | retype_expr ;

list_literal   -> "[" [ expression { "," expression }* ] "]" ;
record_literal -> "{" [ IDENTIFIER ":" expression { "," IDENTIFIER ":" expression }* ] "}" ;

match_expr     -> "match" "(" expression ")" "{" [ match_case { "," match_case }* ] "}" ;
match_case     -> "case" pattern ":" { expression | block_stmt } ;
pattern        -> ( IDENTIFIER | "_" ) | ( IDENTIFIER { "." IDENTIFIER }* [ "(" IDENTIFIER ")" ] ) ;

sizeof_expr    -> "sizeof" "<" type ">" "(" ")" ;
retype_expr    -> "retype" "<" type ">" "(" expression ")" ;
```

