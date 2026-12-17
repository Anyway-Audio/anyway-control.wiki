# Use the controller crate

`aes70-controller` is the controller side of AES70 in Rust. It is `no_std` (with `alloc`) and has no networking of its own. `aes70-net` runs it over TCP with tokio.

It is early. The crate's README has a "What is not there" section. Read it before relying on it.

## Four layers

1. **`Connection`.** One connection to one device. Bytes and a millisecond clock go in; bytes and events come out. It sends commands, matches answers, keeps the connection alive and holds subscriptions.
2. **`generated`.** A typed call builder per method, a proxy per class, and a notification reader per property and event.
3. **`generic`.** The same by name, through the class tables, with dynamic values. For objects whose class you only know at run time.
4. **`mirror::Mirror`.** A live local copy of a device's object tree and the values you watch, with a feed of changes. This is what a graphical controller is built on.

## Connect over TCP

Add the crates:

```
cargo add aes70-controller@=0.1.0-alpha.6
cargo add aes70-net@=0.1.0-alpha.6 --features controller
```

This example is from the `aes70-net` README. It connects, sets a gain and watches it:

```rust
use aes70_controller::generated::{events::oca_gain, OcaGainProxy};
use aes70_controller::Limits;
use aes70_net::controller::{connect_tcp, Client};

let client = connect_tcp("192.0.2.10:65000", Limits::default()).await?;
let gain: OcaGainProxy<Client> = client.object(gain_ono);
gain.set_gain(-6.0).await?;
let mut changes = client.watch_property(gain_ono, oca_gain::gain_changed).await?;
while let Some(value) = changes.next().await {
    println!("{:?}", value?);
}
```

`gain_ono` is the object number of the gain. Find it with `oca tree` or from the mirror.

## The live mirror

`aes70_net::controller::mirror_tcp` (or `mirror`, over any stream) runs a mirror on a tokio runtime. Its `MirrorHandle` has `set_waker`, `take_changes`, `read` and `set`. The mirror reconnects by itself.

## Over a WebSocket

With the `websocket` feature of `aes70-net`, `connect_ws("ws://host[:port]/", limits)` and `mirror_ws` do the same to a device's web listener. The client sends no `Origin`, and the device checks the `Host` it sends, so use a private or loopback address or a `.local` name.

## Any byte stream

`connect_stream` and `mirror` take any connected byte stream: a TLS stream you set up yourself, or a pipe. The crates have no TLS of their own.

## In a web page

See [Control it from the web page](Control-it-from-the-web-page) and the `aes70-web` crate.

## What it has been checked against

The controller has been checked against `aes70-device`, and read-only with `oca` against the public AES70 test devices. It has not been checked against the text of the standard or the AES70 compliance tool.

Draws on: [crates/aes70-controller/README.md](https://github.com/TheChaseFiore/primo-mobile/blob/main/crates/aes70-controller/README.md), [crates/aes70-net/README.md](https://github.com/TheChaseFiore/primo-mobile/blob/main/crates/aes70-net/README.md), [README.md](https://github.com/TheChaseFiore/primo-mobile/blob/main/README.md).
