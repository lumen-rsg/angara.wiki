Angara embraces a powerful and flexible object-oriented model that combines traditional class-based inheritance with modern, composition-focused features. This allows you to build complex, maintainable systems by choosing the abstraction that best fits your problem.

The OOP system is built on three core concepts:
*   **`class`**: A blueprint for creating objects that bundle state (data) and behavior (methods).
*   **`contract`**: An interface that defines a "shape" or a set of capabilities that a class must provide.
*   **`trait`**: A reusable collection of methods that can be "mixed into" a class to provide shared behavior.

### 5.1. Classes: The Foundation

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

### 5.2. Inheritance: The "Is-A" Relationship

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

### 5.3. Contracts: Defining Shape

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

### 5.4. Traits: Sharing Behavior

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
