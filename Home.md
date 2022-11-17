# Welcome to the jay wiki!

Currently, this wiki only serves to provide baseline documentation for the end-user configuration of jay. 

## Required knowledge
If you are a certifiable power-user (used other TWMs, regularly configure your GUI from the command line, and/or avoid desktop environments like the plague), skip this section. Docs are below, knock yourself out! 

This guide will try its best to cater to a (somewhat) universal audience. The aim is to both be curt and concise enough not to bore an advanced user, while also providing context for specific concepts related to rust and the linux desktop stack.

That said, being perfectly universal is impossible. Here's a short list of things that will help immensely in configuring this TWM. 

* ### **Rust**
  * <u>**If you're new to rust**</u> or haven't ever touched it before, <u>**but you're a competent-enough programmer**</u> in another language (C++, js, java- anything), you shouldn't have any trouble with this. Rust has a unique paradigm, but there are a lot of familiar faces, and the guide will do its best to clarify anything that might look odd/confusing at first glance (frankly, if you're patient, you can just look up the concepts yourself as you reach them- but ideally the guide will save you a little time). Ultimately, very little "actual" knowledge of rust is required, even for fairly advanced configurations. 
  * <u>**If you've never programmed before in your life**</u>... How did you get here? Jokes aside- if you don't have any concept whatsoever of functional programming, you will have an extremely hard time with this. As an aside, teaching basic programming skills is infinitely far outside the scope of this project and wiki, and thus will not be done here.
* ### X11 / Wayland configuration
  * Ideally, the guide should be somewhat helpful in clarifying components that are based on or directly related to the underlying display protocol. That said, you're at an advantage if you've spent time tinkering with the likes of xrandr, configuring your own x-sessions, or other low-level graphical configuration. You shouldn't have too rough of a time if you haven't and are willing to learn, and also probably search around and learn a bit on your own (the arch wiki is a lovely place!).

## Docs
If this is your first time configuring jay, go read the example config walkthrough first. It lays out the structure and important components of the lib.rs file, as well as some basic configuration concepts (e.g. binding keys to actions). Afterward, see the example configuration walkthrough for walkthroughs of some more advanced features. 
### Current/available docs:
(Nothing. Sad, I know)


### Planned docs:
* Quickstart walkthrough (rehash of readme.md blurb)
* Default config lib.rs walkthrough
* Example config lib.rs walkthrough
* jay-config crate function references
  * input
    * acceleration.rs
    * capability.rs
  * keyboard
    * mod.rs
    * mods.rs
    * syms.rs
  * embedded.rs
  * exec.rs
  * input.rs
  * lib.rs
  * logging.rs
  * macros.rs
  * status.rs
  * theme.rs
  * timer.rs
  * video.rs