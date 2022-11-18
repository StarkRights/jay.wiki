# Introduction
The `jay_config` crate provides all of the functions and structs necessary for configuring and interacting with jay. The crate includes 9 modules, two of which are submodules, each with its own exports, as well as a plethora of top-level exports. Most modules are pretty self-explanatory.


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
