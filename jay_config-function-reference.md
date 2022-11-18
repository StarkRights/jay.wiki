# Introduction
The `jay_config` crate provides all of the functions and structs necessary for configuring and interacting with jay. The crate includes 9 modules, two of which are submodules, each with its own exports, as well as a plethora of top-level exports. Most modules are pretty self-explanatory.

#### Notation
This guide uses two forms of notation for functions. `Struct::func()` is used where `func` is 'static', or is called in absence of an instance of `Struct`. `Struct#func()` is used where `func` must be called on an instance of struct. 

Non-standard types will be specified with the submodule they come from, ie `input::InputDevice`, or `crate::Axis` for top-level exports. 

## Module listing
A brief list of the provided modules and their exports. Most descriptions are taken straight from the module's comments.
* 🔗 `jay_config::embedded` 
  * Tools to configure the compositor in embedded environments. 
* 🔗 `jay_config::exec` 
  * Tools for spawning programs. 
* 🔗 `jay_config::input` 
  * Tools for configuring input devices and seats. (Assigning input devices to seats; Configuring seats, focused windows, splits & window behavior). Not technically a submodule, but does have a secondary folder containing some utility definitions.
* 🔗 `jay_config::keyboard`
  * <u>Submodule</u> for modifying keyboard behavior. (Setting/modifying keymaps). Utility exports for keysyms & modifier keys.
* 🔗 `jay_config::logging`
  * Tools for modifying the logging behavior of the compositor. (Setting the log level)
* 🔗 `jay_config::status` 
  * Knobs for changing the status text (the text displayed at the right of the bar). Uses the [pango](https://docs.gtk.org/Pango/pango_markup.html) markup language.
* 🔗 `jay_config::theme`
  * Tools for configuring the look of the compositor. (Fonts and colors/sizes of various elements)
* 🔗 `jay_config::timer`
  * An interface for globally tracking timers with jay's internal timer tracker (one-time or repeated actions. Essentially a wrapper for rusts `timer::Timer`, attached to the main jay client)
* 🔗 `jay_config::video`
  * Tools for configuring graphics cards & monitors. (getting connectors like "DP-1-2", setting modes, refresh rates, etc.)

# Function reference:

## Top level (`lib.rs`)
<details> 
<summary>Functions</summary>

* `fn quit()`
  * Quits the compositor
* `fn switch_to_vt(n: u32)`
  * Switches to the specified vt number
* `fn reload()`
  * Reloads the configuration. If the config cannot be reloaded, has no effect.
* `fn is_reload() -> bool`
  * Returns whether this execution of the configuration function is due to a reload. (This can be used to decide whether the configuration should auto-start programs.)
* `fn on_idle<F: Fn() + 'static>(f: F)`
  * Executes the provided closure when the display goes idle.
* `fn on_devices_enumerated<F: FnOnce() + 'static>(f: F)`
  * Executes the provided closure when all devices have been enumerated
  * This callback is only invoked once during the lifetime of the compositor. This is a good place to select the DRM device used for rendering.
</details>

<details> 
<summary>Enums</summary>

* `enum Direction`
  * Values: `{Left, Down, Up, Right}`
* `enum Axis`
  * Values: `{Horizontal, Vertical}
  * Implements:
    * `Axis#other`
      * Switches self to the other axis (H->V, V->H)
</details>

<details> 
<summary>Structs</summary>

* `struct Workspace(pub u64)
  * Represents workspace as an id
* `struct PciId`
  * Represents a PCI ID, used to identify a hardware component. See the Debian [documenation](https://wiki.debian.org/HowToIdentifyADevice/PCI)
  * Fields:
    * `vendor: u32`
    * `model: u32`
  * Implements:
    * Display

</details>




## `embedded`
<details> 
<summary>Functions</summary>

* `fn grab_input_device(kb: InputDevice, grab: bool)`
  * Grab the input device
  * This usually only works if the compositor is running as an application under X. It will probably not work under XWayland.
</details>

<!-- Currently no enums or structs.
<details> 
<summary>Enums</summary>
Fx. 
</details>

<details> 
<summary>Structs</summary>
Fx. 
</details>
-->



## `exec`
<details> 
<summary>Functions</summary>

* `fn set_env(key: &str, val: &str`
  * Sets a global environment variable for *all* commands.
  * **NOTE:** This does not affect the compositor itself- only programs spawned by the compositor with `Command#exec`
</details>

<!-- Currently no enums
<details> 
<summary>Enums</summary>
Fx. 
</details>
-->

<details> 
<summary>Structs</summary>

* `struct Command`
  * Represents a terminal command / spawnable process.
  * Implements: 
    * `Command::new(prog: &str) -> Self`
      * Creates a new command from the provided string. 
    * `Command#arg(arg: &str) -> &mut Self`
      * Appends an argument to the end of the command.
    * `Command#env()`
      * Executes the command
</details>




## `input`
<details> 
<summary>/input/capability.rs exports</summary>

* `struct Capability(pub u32)`
  * Represents a capability of an input device. 

Provided enumerations for `Capability` and their IDs:
| Capability| Id|
| --- | --- |
| `const CAP_KEYBOARD` | 0 |
| `const CAP_POINTER` | 1 |
| `const CAP_TOUCH` | 2 |
| `const CAP_TABLET_TOOL` | 3 |
| `const CAP_TABLET_PAD` | 4 |
| `const CAP_GESTURE` | 5 |
| `const CAP_SWITCH` | 6 |

</details>
<details> 
<summary>Functions</summary>

* `fn get_seats() -> Vec<input::Seat>`
  * Returns a vector containing all seats.
* `fn input_devices() -> Vec<input::InputDevice>
  * Returns a vector containing all input devices.
* `fn get_seat(name: &str) -> Seat`
  * If a seat with the provided name exists, returns that seat. Otherwise, creates a new seat with that name.
* `fn on_new_seat<F: Fn(Seat) + 'static>(f: F)`
  * Executes the provided closure whenever a new seat is created.
* `fn on_new_input_device<F: Fn(InputDevice) + 'static>(f: F)`
  * Executes the provided closure whenever a new input device has been added
</details>

<!-- Currently no enums
<details> 
<summary>Enums</summary>
Fx. 
</details>
-->

<details> 
<summary>Structs</summary>

* `struct InputDevice(pub u64)`
  * Represents an input device
  * Implements:
    * `InputDevice#set_seat(seat: Seat)`
      * Assigns this input device to the specified seat
    * `has_capability(cap: Capability) -> bool`
      * Returns whether the device has the specified capability
    * `InputDevice#set_left_handed(left_handed: bool)`
    * `InputDevice#set_accel_profile(profile: AccelProfile)`
    * `InputDevice#set_accel_speed(speed: f64)`
    * `InputDevice#set_tranform_matrix(matrix: [[f64; 2]; 2])`
    * `InputDevice#name() -> String`
    * `InputDevice#set_px_per_wheel_scroll(px: f64)`
    * `InputDevice#set_tap_enabled(enabled: bool)`
    * `InputDevice#set_drag_enabled(enabled: bool)`
    * `InputDevice#set_drag_lock_enabled(enabled: bool)`
* `struct Seat`
  * Represents a seat
  * Implements:
  * **<u>Input config functions</u>**
    * `fn Seat#is_invalid() -> bool`
      * Returns whether or not the seat is invalid. 
    * `fn Seat#use_hardware_cursor(use_hardware_cursor: bool)`
      * Sets whether this seat's cursor uses the hardware cursor, if available. 
      * **NOTE:** Only one seat  at a time can use the hardware cursor. Setting this to `true` for a given seat will unset it for all other seats. 
    * `fn Seat#set_cursor_size(size: i32)`
      * Sets the size of the cursor theme. Defaults to 16
    * `fn Seat#set_keymap(keymap: Keyboard::Keymap)`
      * Sets the keymap of the seat
    * `fn Seat#repeat_rate() -> (i32, i32)`
      * Returns a tuple in the form `(rate, delay)`, where `rate` is the number of times keys repeat per second, and `delay` is the time after the button press after which keys start repeating.
    * `fn Seat#set_repeat_rate(rate: i32, delay: i32)`
      * Sets the repeat rate of the seat. 
    * `fn Seat#bind<T: Into<ModifiedKeySym>, F: Fn() + 'static>(mod_sym: T, f: F)`
      * Creates a compositor-wide hotkey.
      * The closure is invoked when the user presses the last key of the modified keysym. 
      * **NOTE:** The keysym is calculated without modifiers applied. To perform an action when `SHIFT+K` is pressed, use `SHIFT | SYM_k`, not `SHIFT | SYM_K` (lowercase k.)
    * `fn Seat#unbind<T: Into<ModifiedKeySym>>(mod_sym: T)`
      * Unbinds the provided hotkey.
    * `fn Seat#input_devices() -> Vec<InputDevice>`
      * Returns a vector of the input devices assigned to this seat.
    * `fn Seat#disable_pointer_constraint()`
      * Disables the currently active pointer constraint on this seat.
  * **<u>Movement functions</u>**
    * `fn Seat#focus(direction: crate::Direction)`
      * Moves the keyboard-focus of the seat in the specified direction.
    * `fn Seat#move_(direction: crate::Direction)`
      * Moves the focused window in the specified direction. 
    * `fn Seat#show_workspace(workspace: crate::Workspace)`
      * Shows the workspace and sets the seat's keyboard-focus  to that workspace.
    * `fn Seat#set_workspace(workspace: crate::Workspace)`
      * Moves the currently focused window to the specified workspace.
  * **<u>Window interaction functions</u>**  
    * `fn Seat#mono() -> bool`
      * Returns whether the parent-container of the currently focused window is in mono-mode
    * `fn Seat#set_mono(mono: bool)`
      * Sets whether the parent=container of the currently focused window is in mono-mode.
    * `fn Seat#toggle_mono()`
      * Toggles whether the parent-container of the currently focused window is in mono mode
    * **<u>Window modes</u>**
    * `fn Seat#toggle_fullscreen()`
      * Toggles whether the currently focused window is fullscreen.
    * `fn Seat#fullscreen() -> bool`
      * Returns whether the currently focused window is fullscreen.
    * `fn Seat#set_fullscreen(fullscreen: bool)`
      * sets whether the currently focused window is fullscreen.
    * **<u>Splits:</u>**
    * `fn Seat#split() -> crate::Axis`
      * Returns the split axis of the parent-container of the currently focused window. 
    * `fn Seat#set_split(axis, crate::Axis)`
      * Sets the split axis of the parent-container of the currently focused window. 
    * `fn Seat#toggle_split()`
      * Toggles split axis of the parent-container of the currently focused window. 
    * `fn Seat#create_split(axis: crate::Axis)`
      * Create new container with the specified split in place of the currently focused window.
    * **<u>Misc:</u>**
    * `fn Seat#focus_parent()`
      * Focuses the parent node of the currently focused window.
    * `fn Seat#close()`
      * Requests the currently focused window to be closed.
    * `fn Seat#get_floating() -> bool`
      * Returns whether currently focused window is floating.
    * `fn Seat#set_floating(floating: bool)
      * Sets whether the currently focused window is floating.
    * `fn Seat#toggle_floating()`
      * toggles whether the currently focused window is floating.
</details>




## `logging`
<details> 
<summary>Functions</summary>
Fx. 
</details>

<details> 
<summary>Enums</summary>
Fx. 
</details>

<details> 
<summary>Structs</summary>
Fx. 
</details>




## `macros`
<details> 
<summary>Functions</summary>
Fx. 
</details>

<details> 
<summary>Enums</summary>
Fx. 
</details>

<details> 
<summary>Structs</summary>
Fx. 
</details>




## `status`
<details> 
<summary>Functions</summary>
Fx. 
</details>

<details> 
<summary>Enums</summary>
Fx. 
</details>

<details> 
<summary>Structs</summary>
Fx. 
</details>




## `theme`
<details> 
<summary>Functions</summary>
Fx. 
</details>

<details> 
<summary>Enums</summary>
Fx. 
</details>

<details> 
<summary>Structs</summary>
Fx. 
</details>




## `timer`
<details> 
<summary>Functions</summary>
Fx. 
</details>

<details> 
<summary>Enums</summary>
Fx. 
</details>

<details> 
<summary>Structs</summary>
Fx. 
</details>




## `video`
<details> 
<summary>Functions</summary>
Fx. 
</details>

<details> 
<summary>Enums</summary>
Fx. 
</details>

<details> 
<summary>Structs</summary>
Fx. 
</details>



