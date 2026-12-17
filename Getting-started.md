# Getting started

The shortest working example, on one machine: start the example device, then read it with `oca`.

You need Rust. Rust 1.85 or later builds everything here. The tools are built from a clone of the repository.

```
git clone https://github.com/TheChaseFiore/primo-mobile && cd primo-mobile
```

## 1. Start the virtual amplifier

In one terminal:

```
cargo run -p aes70-net --features device --example virtual-amp
```

This is a two-channel amplifier. It serves AES70 over TCP on port 65000.

## 2. Look at it

In a second terminal:

```
cargo run -p oca -- info 127.0.0.1:65000
cargo run -p oca -- tree 127.0.0.1:65000
cargo run -p oca -- get 127.0.0.1:65000 "Ch 1/Gain"
cargo run -p oca -- set 127.0.0.1:65000 "Ch 1/Mute" State Muted
cargo run -p oca -- watch 127.0.0.1:65000
```

`info` prints the device's identity and how many objects it holds. `tree` prints the object tree. `get` reads an object's properties. `set` writes one, then reads it back. `watch` prints every change.

Do not run `cargo install oca`: that name on crates.io belongs to another project. `oca` is built from this repository.

## 3. Use the crates in your own project

The crates are alpha releases. Name the version, because a pre-release is not picked by a plain requirement:

```
cargo add aes70-model@=0.1.0-alpha.6 aes70-ocp1@=0.1.0-alpha.6
cargo add aes70-device@=0.1.0-alpha.6 aes70-controller@=0.1.0-alpha.6
cargo add aes70-net@=0.1.0-alpha.6 --features device,controller
cargo add aes70-web@=0.1.0-alpha.6
```

## Next

- [Run the virtual device](Run-the-virtual-device) with its options
- [Control it from the web page](Control-it-from-the-web-page)
- [Use the oca command](Use-the-oca-command)
- [Use the controller crate](Use-the-controller-crate)

Draws on: [README.md](https://github.com/TheChaseFiore/primo-mobile/blob/main/README.md), [tools/oca/README.md](https://github.com/TheChaseFiore/primo-mobile/blob/main/tools/oca/README.md).
