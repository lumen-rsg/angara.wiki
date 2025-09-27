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
  