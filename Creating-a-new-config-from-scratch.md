# Foreword
This guide aims to show the baremetal framework needed to make a jay config from scratch, and additionally highlight the extensive possibilities for configuration from there. If you want to see an actual example configuration, go check out the default-config package, or its page here in the wiki. If you don't need any guidance getting started, there's also a high-level function reference available here on the wiki, to save you some time from parsing through and backtracing the `jay-config` files and fxn definitions on your own.


### Rust
If you're unfamiliar with rust, it's highly recommended to go read through the rust primer page, or at least have it open in another tab as you read through this guide. It will clarify most questions about syntax you'll have along the way. If you're new to programming, period, this is probably not for you.

### Using the default config
Due to the nature of tiling window managers, it's expected that you'll end up wanting to customize jay at somepoint. That said, there's also nothing wrong with using the default file. Feel free to test it out for a bit first, and make some small modifications to it on your own to start to get a feel for it.

# Prerequisites

### Rust & Jay
If you are somehow here without having rust or jay installed, go do that. Main branch. Instructions in the top level `readme.md`. Go. 

### Package setup

Make a new directory to house your custom config crate. We'll refer to it as `/custom_config` in this guide. 

Create a Cargo.toml file within the directory, or copy the one from the `default_config` package. The format is shown below- replace any `<>` parameters and add dependencies as needed.
<details>
<summary>Cargo.toml</summary>

```toml
[package]
name = "<insert_package_name_here>"
version = "<x.x.x>"
edition = "2022"

[lib]
crate-type = ["lib", "cdylib"]

[dependencies]
jay-config = { path = "../jay-config" }
other-deps = "< any other libraries/dependencies you want to use in your config...>"
```
</details>

Now create a subdirectory called `src`, and create a `lib.rs` file within it. Your directory structure should look as follows:
```
custom_config/
├── src/
│   └── lib.rs
└── Cargo.toml/
```

# Components of the config file (`lib.rs`)

The following components are ***necessary*** for any config file implementation. 
## The `jay_config::config` macro. 
The most essential part of the config file, the part that actually 'does' the configuring and interaction with jay, is the `config!()` macro. 

You must import and use this macro, or nothing else you write in this file will matter. 

E.g.
```rust
use {
  jay_config::config
}

config!(println!("Configuring!"))
```

Yay! You've done it! The only *completely* necessary thing for your config file has been implemented, whoopee!

Now, this config file won't *do* anything, but it's a config file! Alright, alright- done being facetious. Let's get to some actual configuration. 

## The 'main' function
The intention of the config macro is that you will define a function, wherein you will call various functions from the `jay_config` library to configure jay. 

E.g:
```rust
use {
  jay_config::{ 
    config,
    enable_jay_ai_sentience,
    get_jay_ai_personality::{Evil, Kind},
    quit,
  },
}
fn configure_jay(){
  enable_jay_ai_sentience();
  let personality = enable_jay_ai_sentience();
  if(personality = Evil){
    print!("Oh no, evil jay! Exiting quickly!");
    quit;
  } else {
    print!("Kind jay detected. continuing!");
  }
}

config!(configure_jay());
```

Now our config will have jay enable its AI sentience. Since jay randomly receives one of two AI personalities, we can then call another function to see what state it's in, and respond accordingly. This is obviously a farcical example, but it shows the general concept: Make a function, call some jay functions within it, and give that function to the config macro. 

Since the config file is quite literally a rust program, you can expand and make this as complex as you'd like. I don't know how complex you can get with a tiling window manager config, but just for the sake of it, you can define your own functions for compartmentalization, import whatever libraries you want to leverage their functionality, or *do anything* you could when making any other program. Apply your development skills, go nuts!

## ... What now?
Really? The cute little "enabling jay's ai sentience" scenario we used to make a metaphor for setting a property of jay, querying jays state, and reacting based on it wasn't enough to spark you into a creative genius, capable of coming up with everything you might want to configure your TWM to do?

Alright, fine, I give. Here's a list of things you might potentially want to mess with and configure for you jay instance- some of which can be controlled through the jay-config package, others of which you can program/implement yourself.

* Keybinds for any of the following ideas. 
  * Custom keybind menus / execution trees. 
* Launching programs like shells, text editors, or whatever else you like. 
* Configuring the window manager
  * Managing the creation, closing, position, and focus of windows
  * Managing the swapping between and transfer of windows between VTs and/or workspaces.
  * Managing the movement of windows between monitors
* Quitting/reloading jay
* Configuring custom keymaps
* Creating & displaying custom metrics in the status bar. 

(This list is short and unimaginative as I'm just trying to get some docs out. If you have suggestions or thoughts that others might find interesting, feel free to request them to be added here!


