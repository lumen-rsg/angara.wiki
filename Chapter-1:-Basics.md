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
for (name in names) {
  io.println(1, "Hello, " + name + "!");
}
```
