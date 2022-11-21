# Welcome to the jay wiki!

This wiki serves to provide info related to creating a config library for jay. It also provides some context and background knowledge for various topics that might be useful in configuring jay, particularly those related to rust and the linux desktop stack.

## Required knowledge
This wiki caters to a wide audience. The aim is to both be curt and concise enough not to bore an advanced user, while also providing brief context for niche concepts related to rust and the linux desktop stack for those new to them. The following topics are necessary to configuring jay

### **Rust**
* **If you're new to rust,** but you're a competent-enough programmer in another language (C++, js, java- anything really), you shouldn't have any trouble. Rust is unique, but the wiki clarifies some common syntaxes and pitfalls in the [rust primer](https://github.com/mahkoh/jay/wiki/Rust-primer); It will not teach you rust, but merely explain odd-looking syntax & behaviors you will see in the default config (though rust isn't that hard to learn, if you're willing). A deep understanding of the rust internals is not required to configure jay.

* **If you've never programmed before in your life,** jay is probably not for you. Functional programming skills are not hard to pick up, but teaching basic programming skills is infinitely-far outside the scope of this project and wiki.
### The linux desktop stack (Wayland, X11, etc.)
Some of the jay_config modules reference concepts related to the underlying technologies jay controls as a compositor. As needed, the wiki defines some of these concepts; it is not an end-all-be-all guide to the linux desktop stack, but merely brief descriptions to help conceptualize what some functions are actually doing or interacting with. Extensive knowledge of such things are not require to configure jay, but could be helpful for creating certain advanced configurations.

## Content
If this is your first time configuring jay and you feel a little lost, consider reading the Config File Walkthrough first. It highlights the structure and important components of the lib.rs file, illustrates some basic configuration concepts (e.g. binding keys to actions), and highlights where they're applied in the default config's lib.rs. You can also read the page on Creating a config file [from scratch]() Afterward, you can view a complete documentation of the jay_config module at the automatically generated [cargo doc](https://mahkoh.github.io/jay/jay_config).


### Existing docs
* Config file walkthrough
* Rust primer
### Planned docs
* Linux desktop stack primer
* Community made config modules.