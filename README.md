# 🦀 Beginner Rust - Learn Rust from Scratch

Welcome to your comprehensive guide to learning Rust! This repository is designed for absolute beginners who want to master Rust programming from the ground up.

## 📚 Table of Contents

- [What is Rust?](#what-is-rust)
- [Why Learn Rust?](#why-learn-rust)
- [Setup and Installation](#setup-and-installation)
- [Your First Rust Program](#your-first-rust-program)
- [Beginner Concepts](#beginner-concepts)
  - [1. Variables and Mutability](#1-variables-and-mutability)
  - [2. Data Types](#2-data-types)
  - [3. Functions](#3-functions)
  - [4. Control Flow](#4-control-flow)
  - [5. Ownership Basics](#5-ownership-basics)
  - [6. Structs](#6-structs)
  - [7. Enums and Pattern Matching](#7-enums-and-pattern-matching)
  - [8. Error Handling](#8-error-handling)
  - [9. Collections](#9-collections)
  - [10. Modules and Packages](#10-modules-and-packages)
- [Next Steps](#next-steps)
- [Resources](#resources)

---

## 🦀 What is Rust?

Rust is a modern systems programming language that focuses on **safety**, **speed**, and **concurrency**. It prevents common programming errors like null pointer dereferences and data races at compile time, making it incredibly reliable for building high-performance applications.

## 🎯 Why Learn Rust?

- **Memory Safety**: No garbage collector, yet memory-safe
- **Performance**: Comparable to C/C++
- **Concurrency**: Fearless concurrency without data races
- **Modern Tooling**: Excellent package manager (Cargo) and developer experience
- **Growing Ecosystem**: Used by major companies like Mozilla, Microsoft, Amazon, and Google
- **Versatility**: From embedded systems to web development

---

## 🚀 Setup and Installation

### Windows

1. **Download Rust Installer**
   - Visit [https://rustup.rs/](https://rustup.rs/)
   - Download and run `rustup-init.exe`

2. **Run the Installer**
   ```powershell
   # Follow the on-screen instructions
   # Press 1 for default installation
   ```

3. **Verify Installation**
   ```powershell
   rustc --version
   cargo --version
   ```

### macOS

1. **Open Terminal and Install Rust**
   ```bash
   curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
   ```

2. **Follow the installation prompts** (press 1 for default)

3. **Configure your shell**
   ```bash
   source $HOME/.cargo/env
   ```

4. **Verify Installation**
   ```bash
   rustc --version
   cargo --version
   ```

### Linux

1. **Open Terminal and Install Rust**
   ```bash
   curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
   ```

2. **Follow the installation prompts** (press 1 for default)

3. **Configure your shell**
   ```bash
   source $HOME/.cargo/env
   ```

4. **Verify Installation**
   ```bash
   rustc --version
   cargo --version
   ```

### IDE Setup (Optional but Recommended)

- **VS Code**: Install the `rust-analyzer` extension
- **IntelliJ IDEA**: Install the Rust plugin
- **Sublime Text**: Install Rust Enhanced package

---

## 👋 Your First Rust Program

### Creating a New Project

```bash
cargo new hello_rust
cd hello_rust
```

### Writing "Hello, World!"

**File: `src/main.rs`**
```rust
fn main() {
    println!("Hello, World!");
}
```

### Running Your Program

```bash
cargo run
```

**Output:**
```
   Compiling hello_rust v0.1.0
    Finished dev [unoptimized + debuginfo] target(s) in 1.23s
     Running `target/debug/hello_rust`
Hello, World!
```

---

## 📖 Beginner Concepts

### 1. Variables and Mutability

#### Immutable Variables (Default)

```rust
fn main() {
    let x = 5;
    println!("The value of x is: {}", x);
    // x = 6; // This would cause a compile error!
}
```

**Output:**
```
The value of x is: 5
```

#### Mutable Variables

```rust
fn main() {
    let mut y = 5;
    println!("The value of y is: {}", y);
    
    y = 6;
    println!("Now the value of y is: {}", y);
}
```

**Output:**
```
The value of y is: 5
Now the value of y is: 6
```

#### Constants

```rust
const MAX_POINTS: u32 = 100_000;

fn main() {
    println!("The maximum points are: {}", MAX_POINTS);
}
```

**Output:**
```
The maximum points are: 100000
```

#### Shadowing

```rust
fn main() {
    let x = 5;
    let x = x + 1;
    let x = x * 2;
    
    println!("The value of x is: {}", x);
}
```

**Output:**
```
The value of x is: 12
```

---

### 2. Data Types

#### Scalar Types

```rust
fn main() {
    // Integer types
    let integer: i32 = 42;
    let unsigned: u32 = 100;
    
    // Floating-point types
    let float: f64 = 3.14159;
    
    // Boolean type
    let is_rust_fun: bool = true;
    
    // Character type
    let letter: char = 'R';
    let emoji: char = '🦀';
    
    println!("Integer: {}", integer);
    println!("Unsigned: {}", unsigned);
    println!("Float: {}", float);
    println!("Boolean: {}", is_rust_fun);
    println!("Letter: {}", letter);
    println!("Emoji: {}", emoji);
}
```

**Output:**
```
Integer: 42
Unsigned: 100
Float: 3.14159
Boolean: true
Letter: R
Emoji: 🦀
```

#### Compound Types

```rust
fn main() {
    // Tuple
    let tuple: (i32, f64, char) = (500, 6.4, 'x');
    let (a, b, c) = tuple; // Destructuring
    
    println!("Tuple values: {}, {}, {}", a, b, c);
    println!("First element: {}", tuple.0);
    
    // Array
    let array = [1, 2, 3, 4, 5];
    let first = array[0];
    let second = array[1];
    
    println!("First element: {}", first);
    println!("Second element: {}", second);
    
    // Array with same value
    let same_value = [3; 5]; // [3, 3, 3, 3, 3]
    println!("Array: {:?}", same_value);
}
```

**Output:**
```
Tuple values: 500, 6.4, x
First element: 500
First element: 1
Second element: 2
Array: [3, 3, 3, 3, 3]
```

---

### 3. Functions

#### Basic Function

```rust
fn main() {
    greet();
    let result = add(5, 3);
    println!("5 + 3 = {}", result);
}

fn greet() {
    println!("Hello from a function!");
}

fn add(a: i32, b: i32) -> i32 {
    a + b // No semicolon = return value
}
```

**Output:**
```
Hello from a function!
5 + 3 = 8
```

#### Functions with Multiple Return Values

```rust
fn main() {
    let (sum, product) = calculate(4, 5);
    println!("Sum: {}, Product: {}", sum, product);
}

fn calculate(a: i32, b: i32) -> (i32, i32) {
    (a + b, a * b)
}
```

**Output:**
```
Sum: 9, Product: 20
```

---

### 4. Control Flow

#### If/Else Statements

```rust
fn main() {
    let number = 7;
    
    if number < 5 {
        println!("Number is less than 5");
    } else if number == 5 {
        println!("Number is equal to 5");
    } else {
        println!("Number is greater than 5");
    }
    
    // If as an expression
    let condition = true;
    let value = if condition { 5 } else { 6 };
    println!("The value is: {}", value);
}
```

**Output:**
```
Number is greater than 5
The value is: 5
```

#### Loops

**Loop (Infinite)**

```rust
fn main() {
    let mut counter = 0;
    
    let result = loop {
        counter += 1;
        
        if counter == 10 {
            break counter * 2;
        }
    };
    
    println!("The result is: {}", result);
}
```

**Output:**
```
The result is: 20
```

**While Loop**

```rust
fn main() {
    let mut number = 3;
    
    while number != 0 {
        println!("{}!", number);
        number -= 1;
    }
    
    println!("LIFTOFF!!!");
}
```

**Output:**
```
3!
2!
1!
LIFTOFF!!!
```

**For Loop**

```rust
fn main() {
    let array = [10, 20, 30, 40, 50];
    
    for element in array.iter() {
        println!("The value is: {}", element);
    }
    
    // Range
    for number in 1..4 {
        println!("Number: {}", number);
    }
}
```

**Output:**
```
The value is: 10
The value is: 20
The value is: 30
The value is: 40
The value is: 50
Number: 1
Number: 2
Number: 3
```

---

### 5. Ownership Basics

Ownership is Rust's most unique feature. It enables memory safety without a garbage collector.

#### Ownership Rules

1. Each value in Rust has a variable that's called its owner
2. There can only be one owner at a time
3. When the owner goes out of scope, the value will be dropped

```rust
fn main() {
    // s1 owns the String
    let s1 = String::from("hello");
    
    // s1 is moved to s2, s1 is no longer valid
    let s2 = s1;
    
    // This would error: println!("{}", s1);
    println!("s2: {}", s2);
    
    // Clone creates a deep copy
    let s3 = s2.clone();
    println!("s2: {}, s3: {}", s2, s3);
}
```

**Output:**
```
s2: hello
s2: hello, s3: hello
```

#### References and Borrowing

```rust
fn main() {
    let s1 = String::from("hello");
    
    let len = calculate_length(&s1);
    
    println!("The length of '{}' is {}.", s1, len);
}

fn calculate_length(s: &String) -> usize {
    s.len()
}
```

**Output:**
```
The length of 'hello' is 5.
```

#### Mutable References

```rust
fn main() {
    let mut s = String::from("hello");
    
    change(&mut s);
    
    println!("{}", s);
}

fn change(some_string: &mut String) {
    some_string.push_str(", world");
}
```

**Output:**
```
hello, world
```

---

### 6. Structs

#### Defining and Using Structs

```rust
struct User {
    username: String,
    email: String,
    sign_in_count: u64,
    active: bool,
}

fn main() {
    let user1 = User {
        email: String::from("user@example.com"),
        username: String::from("user123"),
        active: true,
        sign_in_count: 1,
    };
    
    println!("User: {}", user1.username);
    println!("Email: {}", user1.email);
}
```

**Output:**
```
User: user123
Email: user@example.com
```

#### Struct Methods

```rust
struct Rectangle {
    width: u32,
    height: u32,
}

impl Rectangle {
    fn area(&self) -> u32 {
        self.width * self.height
    }
    
    fn can_hold(&self, other: &Rectangle) -> bool {
        self.width > other.width && self.height > other.height
    }
}

fn main() {
    let rect1 = Rectangle { width: 30, height: 50 };
    let rect2 = Rectangle { width: 10, height: 40 };
    
    println!("Area of rect1: {}", rect1.area());
    println!("Can rect1 hold rect2? {}", rect1.can_hold(&rect2));
}
```

**Output:**
```
Area of rect1: 1500
Can rect1 hold rect2? true
```

---

### 7. Enums and Pattern Matching

#### Defining Enums

```rust
enum IpAddrKind {
    V4,
    V6,
}

enum Message {
    Quit,
    Move { x: i32, y: i32 },
    Write(String),
    ChangeColor(i32, i32, i32),
}

fn main() {
    let four = IpAddrKind::V4;
    let six = IpAddrKind::V6;
    
    let msg = Message::Write(String::from("hello"));
}
```

#### Pattern Matching with Match

```rust
enum Coin {
    Penny,
    Nickel,
    Dime,
    Quarter,
}

fn value_in_cents(coin: Coin) -> u8 {
    match coin {
        Coin::Penny => {
            println!("Lucky penny!");
            1
        },
        Coin::Nickel => 5,
        Coin::Dime => 10,
        Coin::Quarter => 25,
    }
}

fn main() {
    let coin = Coin::Penny;
    println!("Value: {} cents", value_in_cents(coin));
}
```

**Output:**
```
Lucky penny!
Value: 1 cents
```

#### Option Enum

```rust
fn main() {
    let some_number = Some(5);
    let some_string = Some("a string");
    let absent_number: Option<i32> = None;
    
    match some_number {
        Some(i) => println!("Got a number: {}", i),
        None => println!("No number"),
    }
    
    // Using if let
    if let Some(value) = some_string {
        println!("Got a string: {}", value);
    }
}
```

**Output:**
```
Got a number: 5
Got a string: a string
```

---

### 8. Error Handling

#### Result Enum

```rust
use std::fs::File;
use std::io::ErrorKind;

fn main() {
    let file_result = File::open("hello.txt");
    
    let file = match file_result {
        Ok(file) => file,
        Err(error) => match error.kind() {
            ErrorKind::NotFound => {
                println!("File not found, creating new file would go here");
                return;
            }
            other_error => {
                println!("Problem opening file: {:?}", other_error);
                return;
            }
        },
    };
}
```

**Output:**
```
File not found, creating new file would go here
```

#### Propagating Errors

```rust
use std::fs::File;
use std::io::{self, Read};

fn read_username_from_file() -> Result<String, io::Error> {
    let mut file = File::open("username.txt")?;
    let mut username = String::new();
    file.read_to_string(&mut username)?;
    Ok(username)
}

fn main() {
    match read_username_from_file() {
        Ok(name) => println!("Username: {}", name),
        Err(e) => println!("Error reading file: {}", e),
    }
}
```

**Output:**
```
Error reading file: No such file or directory (os error 2)
```

#### Using unwrap and expect

```rust
fn main() {
    let number = Some(7);
    
    // unwrap: panics if None
    let unwrapped = number.unwrap();
    println!("Unwrapped value: {}", unwrapped);
    
    // expect: panics with custom message
    let expected = number.expect("Should have a number here");
    println!("Expected value: {}", expected);
}
```

**Output:**
```
Unwrapped value: 7
Expected value: 7
```

---

### 9. Collections

#### Vectors

```rust
fn main() {
    // Creating a vector
    let mut v: Vec<i32> = Vec::new();
    v.push(1);
    v.push(2);
    v.push(3);
    
    // Using vec! macro
    let v2 = vec![1, 2, 3, 4, 5];
    
    // Accessing elements
    let third = &v2[2];
    println!("The third element is {}", third);
    
    match v2.get(2) {
        Some(third) => println!("The third element is {}", third),
        None => println!("There is no third element."),
    }
    
    // Iterating
    for i in &v2 {
        println!("{}", i);
    }
}
```

**Output:**
```
The third element is 3
The third element is 3
1
2
3
4
5
```

#### Strings

```rust
fn main() {
    // Creating strings
    let mut s = String::from("Hello");
    
    // Appending
    s.push_str(", world");
    s.push('!');
    
    println!("{}", s);
    
    // Concatenation
    let s1 = String::from("Hello, ");
    let s2 = String::from("world!");
    let s3 = s1 + &s2; // s1 is moved
    
    println!("{}", s3);
    
    // format! macro
    let s4 = format!("{}-{}-{}", "tic", "tac", "toe");
    println!("{}", s4);
}
```

**Output:**
```
Hello, world!
Hello, world!
tic-tac-toe
```

#### HashMaps

```rust
use std::collections::HashMap;

fn main() {
    let mut scores = HashMap::new();
    
    scores.insert(String::from("Blue"), 10);
    scores.insert(String::from("Yellow"), 50);
    
    // Accessing values
    let team_name = String::from("Blue");
    let score = scores.get(&team_name);
    
    match score {
        Some(s) => println!("Score for {}: {}", team_name, s),
        None => println!("Team not found"),
    }
    
    // Iterating
    for (key, value) in &scores {
        println!("{}: {}", key, value);
    }
    
    // Updating
    scores.insert(String::from("Blue"), 25); // Overwrite
    
    // Only insert if key doesn't exist
    scores.entry(String::from("Red")).or_insert(30);
    
    println!("{:?}", scores);
}
```

**Output:**
```
Score for Blue: 10
Blue: 10
Yellow: 50
{"Blue": 25, "Yellow": 50, "Red": 30}
```

---

### 10. Modules and Packages

#### Creating Modules

```rust
mod restaurant {
    pub mod hosting {
        pub fn add_to_waitlist() {
            println!("Adding to waitlist");
        }
        
        pub fn seat_at_table() {
            println!("Seating at table");
        }
    }
    
    pub mod serving {
        pub fn take_order() {
            println!("Taking order");
        }
        
        pub fn serve_order() {
            println!("Serving order");
        }
    }
}

fn main() {
    restaurant::hosting::add_to_waitlist();
    restaurant::serving::take_order();
}
```

**Output:**
```
Adding to waitlist
Taking order
```

#### Using `use` Keyword

```rust
mod restaurant {
    pub mod hosting {
        pub fn add_to_waitlist() {
            println!("Adding to waitlist");
        }
    }
}

use restaurant::hosting;

fn main() {
    hosting::add_to_waitlist();
}
```

**Output:**
```
Adding to waitlist
```

---

## 🎓 Next Steps

Now that you've learned the basics, here are some projects to practice:

1. **Command-Line Calculator**: Build a simple calculator
2. **To-Do List CLI**: Create a task management tool
3. **File Reader**: Read and process text files
4. **Web Scraper**: Use crates like `reqwest` and `scraper`
5. **Simple Web Server**: Use the `actix-web` or `rocket` framework
6. **Guessing Game**: Classic beginner project from the Rust book

---

## 📚 Resources

### Official Documentation
- [The Rust Book](https://doc.rust-lang.org/book/) - Comprehensive guide
- [Rust by Example](https://doc.rust-lang.org/rust-by-example/) - Learn by examples
- [Rustlings](https://github.com/rust-lang/rustlings) - Small exercises
- [Rust Standard Library](https://doc.rust-lang.org/std/) - API documentation

### Online Courses
- [Microsoft's Rust Course](https://docs.microsoft.com/en-us/learn/paths/rust-first-steps/)
- [Exercism Rust Track](https://exercism.org/tracks/rust)
- [Rust Cookbook](https://rust-lang-nursery.github.io/rust-cookbook/)

### Community
- [Rust Users Forum](https://users.rust-lang.org/)
- [Rust Discord](https://discord.gg/rust-lang)
- [r/rust on Reddit](https://www.reddit.com/r/rust/)
- [This Week in Rust](https://this-week-in-rust.org/)

### Practice Platforms
- [Codewars](https://www.codewars.com/)
- [LeetCode](https://leetcode.com/)
- [HackerRank](https://www.hackerrank.com/domains/tutorials/10-days-of-rust)

---

## 🤝 Contributing

Found an error or want to add more examples? Feel free to open an issue or submit a pull request!

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

**Happy Coding! 🦀**

*Remember: The Rust compiler is your friend. Read error messages carefully - they're incredibly helpful!*
