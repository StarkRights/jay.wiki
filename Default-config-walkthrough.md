This is an annotated walkthrough of the default config library, provided in `/default-config/src/lib.rs`.
<br><br>
If you're familiar with rust, skip the following section. Otherwise, the following are some brief descriptions of common rust syntax you'll see in this config file. 
<details>
<summary><h1>Rust concept primer</h1></summary>
This primer aims to clarify syntax will seem weird at first glance if you've yet to learn rust. It does *not* aim to explain all of the nuance and behavior of each piece of syntax- just to provide a baseline reference for people coming from other languages. Links to relevant rust docs are embedded in the section-headers for those interested.
<br><br>
To that end, it should be noted that rust is a very unique programming language, with a unique concept of memory management called ownership. Some of these concepts directly relate/interact with this system, but they're not *essential* to understanding how to write configuration code. 
<br><br>
If you've got a solid grasp of programming, I highly recommend reading through the rust docs on <a href="https://doc.rust-lang.org/book/ch04-01-what-is-ownership.html">ownership</a>, and additionally chapter 13 on closures. They'll clear up almost all questions you could have about rust. 

## [Imports](https://doc.rust-lang.org/reference/items/use-declarations.html)
Dead simple. The `use` keyword defines a short-name for a module from another package, or 'crate' in rust. Crate exports are accessed with the scope resolution operator (`::`)

See the walkthrough's `use {}` statement for reference

## [Functions](https://doc.rust-lang.org/book/ch03-03-how-functions-work.html)
You already know these! Defined as `fn functionName(varName: Type){body}`. There is no `return` keyword- the final statement of the function is its return value. 

## [Closures](https://doc.rust-lang.org/book/ch13-01-closures.html)
Without talking too much about rusts ownership concept, closures are lambda functions- nameless, anonymous functions which can be assigned to variables or passed as parameters to a function.

The following example from the rust docs show some more/less equivalent declarations. (**<u>NOTE:</u>** closures are NOT equivalent to functions. Functions can **NOT** be passed or assigned to variables. This just aims to show the similarity in syntax between a closure and a function)

```rust
fn  add_one_v1   (x: u32) -> u32 { x + 1 }
let add_one_v2 = |x: u32| -> u32 { x + 1 };
let add_one_v3 = |x|             { x + 1 };
let add_one_v4 = |x|               x + 1  ;
```

**IMPORTANT:** In many closure definitions, the syntax `move |x| {x + 1}` is used. This is explicitly related to rust's ownership system. Essentially what it means is this:
* Closures inherently 'capture', or are able to use, the data/variables within their surrounding scope (that is opposed to functions, which only have access to the data defined within their scope and their parameters). Think, a lambda definition can use a variable that was defined a couple of lines above it. 
* By default, closures get a *reference* to said data. 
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
```
closure_fxn is defined as a function that takes no parameters, which will print the vector in the format "[1, 2, 3]" when called. As it stands, this program will run fine. 

However, with this syntax
```rust
let data = vec![1, 2, 3];
let closure_fxn = move || println!("closure printing: {data:?}");

closure_fxn();

println!("printing: {data:?}");
```
Will throw a compiler error, because the variable data was used after being given to the closure. 

If there is no further use of the variable, the code compiles fine. E.g:
```rust
let data = vec![1, 2, 3];
let closure_fxn = move || println!("closure printing: {data:?}");

closure_fxn();
```
</details>



###
</details> 

# Walkthrough 
### Entrypoint
The most important part of the config file is the `jay_config::config` import. At the bottom of the file, `jay_config::config` is executed as `config!()`, and is passed the `configure()` function as a parameter. That `config!()` call is what actually 'implements' or 'initializes' your configuration. 

If you haven't noticed by now, the configuration file is more/less a small rust program of its own. In a sense, for this file at least, the `configure()` function is like the main function of your program. In an abstract, metaphorical way, jay is like a computer or operating system, and calling `config!(configure)` is like having jay execute the main function of your program. 

Thus, you may want to look at the `configure()` function first. It's necessarily defined last, so that it can make use of other previously defined functions, but it's the entry-point to the configuration file. 

### The jay-config library
The jay-config library itself provides all of the functions and hooks for interacting with all components of jay- windows, displays, sizing- you name it. Some of its modules are imported under the `use { jay_config::{...} }` import. You can view those modules in the `/src/jay-config/src` directory, or view a high-level function reference elsewhere in the wiki (TBD).

```rust
use {
    chrono::{format::StrftimeItems, Local},
    jay_config::{
        config,
        exec::Command,
        get_workspace,
        input::{get_seat, input_devices, on_new_input_device, InputDevice, Seat},
        keyboard::{
            mods::{Modifiers, ALT, CTRL, SHIFT},
            syms::{
                SYM_Super_L, SYM_c, SYM_d, SYM_f, SYM_h, SYM_j, SYM_k, SYM_l, SYM_m, SYM_p, SYM_q,
                SYM_r, SYM_t, SYM_u, SYM_v, SYM_F1, SYM_F10, SYM_F11, SYM_F12, SYM_F2, SYM_F3,
                SYM_F4, SYM_F5, SYM_F6, SYM_F7, SYM_F8, SYM_F9,
            },
        },
        quit, reload,
        status::set_status,
        switch_to_vt,
        timer::{duration_until_wall_clock_is_multiple_of, get_timer},
        video::on_graphics_initialized,
        Axis::{Horizontal, Vertical},
        Direction::{Down, Left, Right, Up},
    },
    std::time::Duration,
};

const MOD: Modifiers = ALT;

fn configure_seat(s: Seat) {
    s.bind(MOD | SYM_h, move || s.focus(Left));
    s.bind(MOD | SYM_j, move || s.focus(Down));
    s.bind(MOD | SYM_k, move || s.focus(Up));
    s.bind(MOD | SYM_l, move || s.focus(Right));

    s.bind(MOD | SHIFT | SYM_h, move || s.move_(Left));
    s.bind(MOD | SHIFT | SYM_j, move || s.move_(Down));
    s.bind(MOD | SHIFT | SYM_k, move || s.move_(Up));
    s.bind(MOD | SHIFT | SYM_l, move || s.move_(Right));

    s.bind(MOD | SYM_d, move || s.create_split(Horizontal));
    s.bind(MOD | SYM_v, move || s.create_split(Vertical));

    s.bind(MOD | SYM_t, move || s.toggle_split());
    s.bind(MOD | SYM_m, move || s.toggle_mono());
    s.bind(MOD | SYM_u, move || s.toggle_fullscreen());

    s.bind(MOD | SYM_f, move || s.focus_parent());

    s.bind(MOD | SHIFT | SYM_c, move || s.close());

    s.bind(MOD | SHIFT | SYM_f, move || s.toggle_floating());

    s.bind(SYM_Super_L, || Command::new("alacritty").spawn());

    s.bind(MOD | SYM_p, || Command::new("bemenu-run").spawn());

    s.bind(MOD | SYM_q, quit);

    s.bind(MOD | SHIFT | SYM_r, reload);

    let fnkeys = [
        SYM_F1, SYM_F2, SYM_F3, SYM_F4, SYM_F5, SYM_F6, SYM_F7, SYM_F8, SYM_F9, SYM_F10, SYM_F11,
        SYM_F12,
    ];
    for (i, sym) in fnkeys.into_iter().enumerate() {
        s.bind(CTRL | ALT | sym, move || switch_to_vt(i as u32 + 1));

        let ws = get_workspace(&format!("{}", i + 1));
        s.bind(MOD | sym, move || s.show_workspace(ws));
        s.bind(MOD | SHIFT | sym, move || s.set_workspace(ws));
    }
}

fn setup_status() {
    let time_format: Vec<_> = StrftimeItems::new("%Y-%m-%d %H:%M:%S").collect();
    let update_status = move || {
        let status = format!("{}", Local::now().format_with_items(time_format.iter()));
        set_status(&status);
    };
    update_status();
    let period = Duration::from_secs(5);
    let timer = get_timer("status_timer");
    timer.repeated(duration_until_wall_clock_is_multiple_of(period), period);
    timer.on_tick(update_status);
}

pub fn configure() {
    // Configure seats and input devices
    let seat = get_seat("default");
    configure_seat(seat);
    let handle_input_device = move |device: InputDevice| {
        device.set_seat(seat);
    };
    input_devices().into_iter().for_each(handle_input_device);
    on_new_input_device(handle_input_device);

    // Configure the status message
    setup_status();

    // Start programs
    on_graphics_initialized(|| {
        Command::new("mako").spawn();
    });
}

config!(configure);
```