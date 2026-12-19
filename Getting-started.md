# Getting started

The shortest working example, on one machine: start the example device, then read it with `anyway-control`.

You need Rust. Rust 1.85 or later builds everything here. The tools are built from a clone of the repository.

```
git clone https://github.com/Anyway-Audio/anyway-control && cd anyway-control
```

## 1. Start the virtual amplifier

In one terminal:

```
cargo run -p anyway-control-net --features device --example virtual-amp
```

This is a two-channel amplifier. It serves AES70 over TCP on port 65000.

## 2. Look at it

In a second terminal:

```
cargo run -p anyway-control-cli -- info 127.0.0.1:65000
cargo run -p anyway-control-cli -- tree 127.0.0.1:65000
cargo run -p anyway-control-cli -- get 127.0.0.1:65000 "Ch 1/Gain"
cargo run -p anyway-control-cli -- set 127.0.0.1:65000 "Ch 1/Mute" State Muted
cargo run -p anyway-control-cli -- watch 127.0.0.1:65000
```

`info` prints the device's identity and how many objects it holds. `tree` prints the object tree. `get` reads an object's properties. `set` writes one, then reads it back. `watch` prints every change.

`anyway-control` is built from this repository; it is not published. It was called `oca` before the rename, and `anyway control ...` runs it too where Anyway Stream's `anyway` command is installed.

## 3. Use the crates in your own project

The crates are alpha releases. Name the version, because a pre-release is not picked by a plain requirement:

```
cargo add anyway-control-model@=0.1.0-alpha.10 anyway-control-ocp1@=0.1.0-alpha.10
cargo add anyway-control-device@=0.1.0-alpha.10 anyway-control-client@=0.1.0-alpha.10
cargo add anyway-control-net@=0.1.0-alpha.10 --features device,controller
cargo add anyway-control-web@=0.1.0-alpha.10
```

## Next

- [Run the virtual device](Run-the-virtual-device) with its options
- [Control it from the web page](Control-it-from-the-web-page)
- [Use the anyway-control command](Use-the-anyway-control-command)
- [Use the controller crate](Use-the-controller-crate)

Draws on: [README.md](https://github.com/Anyway-Audio/anyway-control/blob/main/README.md), [tools/anyway-control-cli/README.md](https://github.com/Anyway-Audio/anyway-control/blob/main/tools/anyway-control-cli/README.md).
