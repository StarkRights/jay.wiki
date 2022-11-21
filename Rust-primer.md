# Rust concept primer

The following are some brief descriptions of common rust syntax you'll see when configuring jay. 
<br><br>
These descriptions will not teach you rust. Even if the wiki wanted to do so, Rust itself has done an amazing job of documenting its syntax and features, and you should check out [their docs](https://www.rust-lang.org/learn) yourself to learn more. This guide is intended solely to explain select rust syntax in the context of other, more traditional, programming languages' syntax. It also provides a few hints in certain areas to try and help prevent you from making mistakes that are very non-obvious if you don't already know rust. 

That said, if you try to start doing some more advanced configuration programming and run into compile error after compile error, you should probably just head to the rust docs and do a bit of reading yourself. If you want recommendations (from someone who was a competent programmer before, but had no experience with rust), read the rust-by-example sections on ownership and closures, and then jump around a bit. Read it all at somepoint, but that will give you a solid first look at what is really going on with rust. 

## Imports (`use`)
Dead simple. The `use` keyword defines a short-name for a module from another package, or 'crate' in rust. Crate exports are accessed with the scope resolution operator, `::`. See the config file walk through for an example. 

See the walkthrough's `use {}` statement for reference

## Functions
Functions are functions ¯\_(ツ)_/¯. 
Defined as `fn functionName(paramName: paramType){body}`. There is no `return` keyword- the final statement of the function is its return value. 
Rust certainly has some other unique behaviors for functions, related to the ownership system, but they're not absolutely essential to know for basic configuration. 

## Closures (`||`, `move ||`)
Closures are (essentially) lambda functions; They are nameless, anonymous functions that can be assigned to variables or passed to a function as a parameter.


The following example from the [rust docs](https://doc.rust-lang.org/book/ch13-01-closures.html) show a few different forms of closure syntax, compared to the 'equivalent' function syntax.

```rust
fn  add_one_v1   (x: u32) -> u32 { x + 1 }
let add_one_v2 = |x: u32| -> u32 { x + 1 };
let add_one_v3 = |x|             { x + 1 };
let add_one_v4 = |x|               x + 1  ;
```

**IMPORTANT:** In many closure definitions, the syntax `move |x| {x + 1}` is used. This is explicitly related to rust's ownership system. Essentially what it means is this:
* Closures inherently 'capture', or are able to use, the data/variables within their surrounding scope (that is opposed to functions, which only have access to the data defined within their scope and their parameters). That is, a lambda definition can use a variable that was defined a couple of lines above it, whereas a function cannot. 
* By default in rust, closures get a *reference* to said data. 
* With the `move ||` syntax, the closure actually receives the *value* to the data it captures. Because of the way rust's ownership system works, this means that any use of that data *after* the closure has been defined is <u>invalid</u>, and will throw a compiler error. (This is intentional, and really a cool feature.)

Explaining why this behavior is so is outside the scope of this guide. A couple of code examples are provided for clarity below. 
<details>
<summary>Examples</summary>

For example:
```rust
let data = vec![1, 2, 3];
let closure_fxn = || println!("closure printing: {data:?}");

closure_fxn();

println!("printing: {data:?}");
// Output:
// closure printing: [1, 2, 3]
// printing: [1, 2, 3]
```
closure_fxn is defined as a function that takes no parameters, which will print the vector in the format "[1, 2, 3]" when called. As it stands, this program will run fine. 

However, with this syntax
```rust
let data = vec![1, 2, 3];
let closure_fxn = move || println!("closure printing: {data:?}");

closure_fxn();

println!("printing: {data:?}");
// >>>WILL NOT COMPILE<<<
```
Will throw a compiler error, because the variable data was used after being given to the closure. In specific, it throws:
* error[[E0382]](https://doc.rust-lang.org/stable/error-index.html#E0382): borrow of moved value: `data`

It should be noted, however, that if there is no further use of the variable, the code compiles fine.
```rust
let data = vec![1, 2, 3];
let closure_fxn = move || println!("closure printing: {data:?}");

closure_fxn();
// Output:
// closure printing: [1, 2, 3]
```
</details>