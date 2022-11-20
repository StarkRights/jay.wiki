# Welcome to the jay wiki!

Currently, this wiki only serves to provide baseline documentation for the end-user configuration of jay. 

## Required knowledge
This guide caters to a wide audience. The aim is to both be curt and concise enough not to bore an advanced user, while also providing brief context for niche concepts related to rust and the linux desktop stack.

* ### **Rust**
  * <u>If you're new to rust, but you're a competent-enough programmer</u> in another language (C++, js, java- anything really), you shouldn't have any trouble. Rust is unique, but the guide clarifies some common syntaxes and pitfalls in the rust primer; It will not teach you rust, merely explain odd-looking syntax & behaviors you can see in the default config. A deep understanding of the rust internals is not required to configure jay.
  * <u>If you've never programmed before in your life</u>, jay is probably not for you. Functional programming skills are not hard to pick up, but teaching basic programming skills is infinitely-far outside the scope of this project and wiki.
* ### The linux desktop stack (Wayland, X11, etc.)
  * As needed, the guide defines concepts related to the underlying/low-level technologies, unrelated to jay. It is not an end-all-be-all guide to the linux desktop stack, merely brief descriptions.

## Docs
If this is your first time configuring jay, read the example config walkthrough first. It lays out the structure and important components of the lib.rs file, as well as some basic configuration concepts (e.g. binding keys to actions). Afterward, see the functionr reference for a full overview of the available functions from `jay-config`
### Current/available docs:
* Rust primer
* Default config lib.rs walkthrough
* Creating a config from scratch
* Function reference
  * keyboard
    * mod.rs
    * mods.rs
    * syms.rs
  * embedded.rs
  * exec.rs
  * input.rs

### Planned docs:
* Quickstart walkthrough (rehash of readme.md blurb)
* Function reference
  * lib.rs
  * logging.rs
  * macros.rs
  * status.rs
  * theme.rs
  * timer.rs
  * video.rs