One of Angara's most powerful features is its seamless interoperability with C. This is made possible by a stable and well-defined Application Binary Interface (ABI). The ABI is a contract that allows compiled C code (in the form of shared libraries, `.so` or `.dylib`) to be loaded directly by the Angara compiler and used as if it were a native Angara module.

This chapter provides a high-level overview for C programmers who wish to create native extensions for Angara.

### 8.1. The Core Concept: `angara_runtime.h`

The entire ABI is defined in a single C header file: `angara_runtime.h`. Any C source file that wishes to become an Angara native module must include this header.

It provides three essential things:
1.  **Data Structures:** The memory layout of all Angara values, most importantly the universal `AngaraObject` tagged union.
2.  **Host API:** A suite of `angara_*` functions that C code can call to create and manipulate Angara values (e.g., `angara_create_string`, `angara_list_push`).
3.  **Module Definition Macros:** A set of C structs and macros used to define the public API of the native module.

### 8.2. The Universal Value: `AngaraObject`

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

### 8.3. Defining a Native Module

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

The parameters and return type are separated by `->`. For example, `sis->b` means a function that takes a `string`, an `i64`, and a `string`, and returns a `bool`. Adding `?` makes the argument optional.

### 8.4. Exporting Native Classes

The ABI also allows for exporting entire classes, complete with fields and methods, from C. This is done by defining `AngaraClassDef`, `AngaraMethodDef`, and `AngaraFieldDef` structs. This allows for creating highly efficient, low-level object implementations that are still safe to use from Angara.

For detailed examples, developers should consult the `angara_runtime.h` header directly, as this is an advanced feature and the API is the ultimate source of truth.