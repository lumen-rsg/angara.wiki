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
  