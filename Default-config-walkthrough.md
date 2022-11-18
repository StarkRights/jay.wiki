This is an annotated walkthrough of the default config library, provided in `/default-config/src/lib.rs`.
<br><br>
in this config file. 
# Rust concept primer

If you're familiar with rust, skip the following section. Otherwise, the following are some brief descriptions of common rust syntax you'll see
<br><br>
The following are some quick definitions for rust syntax that is likely to be new to non-rustaceans. Features unique to rust that are likely to result in confusion are also highlighted. 

### [Imports](https://doc.rust-lang.org/reference/items/use-declarations.html) (`use`)
<details><summary></summary>
Dead simple. The `use` keyword defines a short-name for a module from another package, or 'crate' in rust. Crate exports are accessed with the scope resolution operator (`::`)

See the walkthrough's `use {}` statement for reference
</details>

### [Functions](https://doc.rust-lang.org/book/ch03-03-how-functions-work.html")
<details><summary></summary>
Functions are functions ¯\_(ツ)_/¯ 
Defined as `fn functionName(paramName: paramType){body}`. There is no `return` keyword- the final statement of the function is its return value. 
</details>

### [Closures](https://doc.rust-lang.org/book/ch13-01-closures.html) (`||`, `move ||`)
<details><summary></summary>
Closures are (essentially) lambda functions; They are nameless, anonymous functions that can be assigned to variables or passed to a function as a parameter.


The following example from the <a href="https://doc.rust-lang.org/book/ch13-01-closures.html">rust docs</a> show a few different forms of closure syntax, compared with function syntax. (**<u>NOTE:</u>** closures are NOT equivalent to functions. Functions can **NOT** be passed or assigned to variables.)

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
</details> <!-- Closure Example close-->
</details> <!-- Closure Section close-->


# Walkthrough
<details> 
<summary><h2>Entrypoint</h2></summary>
The most important part of the config file is the `jay_config::config` import. It's a macro that takes a closure as a parameter.

Thus, if you want to walk through the configuration file yourself, you may want to look at the `configure()` function first. It's necessarily defined last, so that it can make use of other previously defined functions.
</details>
<details> 
<summary><h2>The jay-config library<h2></summary>
The jay-config library itself provides all of the functions and hooks for interacting with all components of jay- windows, displays, sizing- you name it. Some of its modules are imported under the `use { jay_config::{...} }` import. You can view those modules in the `/src/jay-config/src` directory, or view a high-level function reference elsewhere in the wiki (TBD).

The following are a few select functions essential to configuring jay. 
* Fxn: `Seat#bind(key_sym , action)`
  * Parameters:
    * `key_sym:` 
      * Type: `keyboard::syms::KeySym`
      * The combination of keys you want to bind the action to. Multi-key combinations should be passed as such: `MOD | SYM`
    * `action`
      * Type: `Closure`
      * A closure that executes whatever action you want. This could be a seat action (changing focus, splitting, spawning a new process), or could modify an arbitrary internal state.
* Struct: `Command`
  * `Command::new(command: &str)`
    * Returns a struct representing a command-line command (the provided string) to execute. (A 'constructor' of sorts)
  * `Command#arg(arg: &str)`
    * Appends the specified argument to the command
  * `Command#env(key: &str, val: &str)`
    * Sets the given environment variable (key=val) for the specified command only
  * `Command#spawn()`
    * Executes the command
</details>

Below is an annotated version of the `lib.rs` file included in the `src/default-config` crate. 
<details open>
<summary><h2>Annotated config file</h2></summary>

```rust
use {
    chrono::{format::StrftimeItems, Local},

    // These are the various functions this config uses to interface with jay.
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

// A constant 
const MOD: Modifiers = ALT;

/**
 * configure_seat(s: Seat)
 *
 * A utility function for applying a custom set of keybinds to a given seat.
 * 
 * Sets up the following binds: (alt = a, shift = s, ctrl = c, super = *)
 *   - A    + {h,j,k,l} => change seat's focused window {Left, Down, Up, Right}
 *   - AS   + {h,j,k,l} => move focused window {Left, Down, Up, Right}
 *
 *   - A    + {d,v}     => create a {horizontal, vertical} split
 *   - A    + {t}       => toggle the split axis of the current container (of the focused window)
 *   - A    + {m}       => toggle mono-mode for focused window
 *   - A    + {u}       => toggle fullscreen mode for focused window
 *
 *   - AS   + {f}       => focus parent node of focused window
 *   - AS   + {c}       => close the current window
 *   - AS   + {f}       => toggle current window floating 
 *
 *   - *                => start a new alacritty shell
 *   - A    + {p}       => start a new bemenu instance
 *   - A    + {q}       => quit jay
 *   - AS   + {r}       => reload jay
 * 
 *   - CA   + {fn1-12}  => switch to specified VT
 *   - A    + {fn1-12}  => show & switch kb focus to specified workspace
 *   - AS   + {fn1-12}  => move currently focused window into specified workspace
 */  
fn configure_seat(s: Seat) {
    // focus-change bindings
    s.bind(MOD | SYM_h, move || s.focus(Left));
    s.bind(MOD | SYM_j, move || s.focus(Down));
    s.bind(MOD | SYM_k, move || s.focus(Up));
    s.bind(MOD | SYM_l, move || s.focus(Right));
    
    //focused-window move bindings
    s.bind(MOD | SHIFT | SYM_h, move || s.move_(Left));
    s.bind(MOD | SHIFT | SYM_j, move || s.move_(Down));
    s.bind(MOD | SHIFT | SYM_k, move || s.move_(Up));
    s.bind(MOD | SHIFT | SYM_l, move || s.move_(Right));

    //split bindings
    s.bind(MOD | SYM_d, move || s.create_split(Horizontal));
    s.bind(MOD | SYM_v, move || s.create_split(Vertical));

    //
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


    //Virtual terminal / workspace swap bindings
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

/**
 *  setup_status()
 *
 *  Initializes a timer with the internal tracker. 
 */
fn setup_status() {
    // Setup time formatting
    let time_format: Vec<_> = StrftimeItems::new("%Y-%m-%d %H:%M:%S").collect();

    // Closure to create the status text & set jay's status
    let update_status = move || {
        let status = format!("{}", Local::now().format_with_items(time_format.iter()));

        // <<< This >>> is the jay function.
        set_status(&status);
    };

    // Init the status bar
    update_status();

    // Snag a timer from the internal module w/ ID status_timer, set and have it update the status on a 5 sec duration
    let period = Duration::from_secs(5);
    let timer = get_timer("status_timer");
    timer.repeated(duration_until_wall_clock_is_multiple_of(period), period);
    timer.on_tick(update_status);
}



/**
 * configure()
 *
 * Runs all setup tasks for this configuration. 
 *
 * - Gets default seat and configures bindings for it. 
 * - 
 */
pub fn configure() {
    // Configure seats and input devices
    let seat = get_seat("default");
    configure_seat(seat);

    // Closure to assign an InputDevice to the default seat
    let handle_input_device = move |device: InputDevice| {
        device.set_seat(seat);
    };

    // Assume all new input devices into the default seat
    input_devices().into_iter().for_each(handle_input_device);
    on_new_input_device(handle_input_device);

    // Configure the status message
    setup_status();

    // Start notification daemon once graphics are up
    on_graphics_initialized(|| {
        Command::new("mako").spawn();
    });
}

// Generate config
config!(configure);
```
</details>