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