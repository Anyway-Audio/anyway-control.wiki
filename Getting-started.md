# Getting started

Start an example device and control it, on one computer. You need Rust 1.95 or later, and Git. To use the ready-made `anyway-control` program without Rust, see [Download](Download).

## 1. Get the code

```
git clone https://github.com/Anyway-Audio/anyway-control && cd anyway-control
git checkout v0.1.0-beta.13
```

## 2. Start the example amplifier

```
cargo run -p anyway-control-net --features device --example virtual-amp -- --bind 127.0.0.1
```

It has two channels, and serves AES70 on port 65000.

## 3. Control it

Install the command, in a second terminal in the same folder:

```
cargo install --path tools/anyway-control-cli --locked
```

Then:

```
anyway-control info 127.0.0.1:65000
anyway-control tree 127.0.0.1:65000
anyway-control get 127.0.0.1:65000 "Ch 1/Gain"
anyway-control set 127.0.0.1:65000 "Ch 1/Mute" State Muted
anyway-control watch 127.0.0.1:65000 --count 5
```

`tree` shows what the device has. `watch` prints each change, live.

## Next

- Control a real device: [Other makers' AES70 devices](Other-makers-AES70-devices)
- Control an Anyway Route computer: [Control it over AES70](https://github.com/Anyway-Audio/anyway-route/wiki/Control-it-over-AES70)
- Use the library: [Pick a crate](Pick-a-crate)
