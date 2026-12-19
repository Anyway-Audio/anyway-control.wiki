# Control it from the web page

The virtual amplifier can serve a small control page. It shows the device's identity, one strip per channel with a level meter, a gain slider and a mute button, and the connection state.

The page is plain HTML, CSS and one JavaScript module. The AES70 work is done by `anyway-control-web`, a WebAssembly engine.

**Status.** It has been seen in headless Firefox on loopback at two sizes, with no interaction. It has not been tried in Chrome or Safari, or on a phone. The remaining checks are listed in the [page README](https://github.com/Anyway-Audio/anyway-control/blob/main/crates/anyway-control-net/examples/virtual-amp-page/README.md).

## Build the page

You need the wasm target and the wasm-bindgen tool:

```
rustup target add wasm32-unknown-unknown
scripts/web-tools.sh
scripts/web-page.sh
```

`scripts/web-page.sh` builds the page and its WebAssembly module into one directory (`target/anyway-control-web-page` by default). It writes only its own ten file names, and refuses a directory that holds anything else.

## Serve it

Choose your machine's own private LAN address for `IP` (here the documentation address 192.0.2.10 is a placeholder):

```
cargo run -p anyway-control-net --features web --example virtual-amp -- --bind IP --announce --web IP:65080 --page target/anyway-control-web-page
```

Then open `http://IP:65080/` in a browser on the same network.

The address must be one the listener accepts as `Host`: a private address (10/8, 172.16/12, 192.168/16), link-local, loopback, or a `.local` name. A public name is refused. If you open the page by a `.local` name, use that name throughout.

Without `--page`, the example serves a help page at `/` that says how to build the page.

## What the page does

- Shows the device name, manufacturer, model and version.
- One strip for each block that holds a gain, a mute or a level sensor (at most 32).
- A level meter on a fixed scale of -60 to +20 dB.
- A gain slider over the device's range, with -1 dB and +1 dB buttons. The device decides: asking for more than it allows shows its refusal.
- A mute toggle.
- Changes made by another controller (another page, `anyway-control`) follow live.
- A link state, always shown: "Connecting", "Connected", "Connection lost" with a retry timer and a "Retry now" button. While not connected, the controls are off.

## Phones are view-only

On a phone, the page shows values but does not control. It decides this from the screen: the primary pointer is a finger and the screen's short side is under 600 CSS pixels. Tablets, laptops with touch screens and narrow desktop windows keep their controls. There is no switch to allow control on a phone in this version.

This is a rule of the page, not security. Anyone on the network can control the device with any other client, including a phone using another program.

## Use the engine in your own page

`anyway-control-web` wraps the controller core in a `Session` with no I/O and no clock, and an `Engine` that puts it behind a JSON API for JavaScript. With the `wasm` feature it is a WebAssembly module exporting `Engine`. The README of the crate says the page's own WebSocket glue is not part of it. The example page's `page.mjs` shows one way.

Draws on: [crates/anyway-control-net/examples/virtual-amp-page/README.md](https://github.com/Anyway-Audio/anyway-control/blob/main/crates/anyway-control-net/examples/virtual-amp-page/README.md), [crates/anyway-control-web/README.md](https://github.com/Anyway-Audio/anyway-control/blob/main/crates/anyway-control-web/README.md), [README.md](https://github.com/Anyway-Audio/anyway-control/blob/main/README.md).
