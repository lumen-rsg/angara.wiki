The FFI is Angara's gateway to the C world. It allows for direct, efficient interoperability with existing C libraries.

### 9.1. foreign Declarations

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
  

### 9.2. The c_ptr and sizeof

-   c_ptr: A special, opaque type that represents a raw C pointer (like void*).
    
-   sizeof<T>(): A compile-time expression that returns the size in bytes of a C struct or an Angara primitive type.
    

### 9.3. retype Operator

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
