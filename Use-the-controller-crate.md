# Use the controller crate

`anyway-control-client` is the controller side of AES70 in Rust. It is `no_std` (with `alloc`) and has no networking of its own. `anyway-control-net` runs it over TCP with tokio.

It is early. The crate's README has a "What is not there" section. Read it before relying on it.

## Four layers

1. **`Connection`.** One connection to one device. Bytes and a millisecond clock go in; bytes and events come out. It sends commands, matches answers, keeps the connection alive and holds subscriptions.
2. **`generated`.** A typed call builder per method, a proxy per class, and a notification reader per property and event.
3. **`generic`.** The same by name, through the class tables, with dynamic values. For objects whose class you only know at run time.
4. **`mirror::Mirror`.** A live local copy of a device's object tree and the values you watch, with a feed of changes. This is what a graphical controller is built on.

## Connect over TCP

Add the crates:

```
cargo add anyway-control-client@=0.1.0-alpha.10
cargo add anyway-control-net@=0.1.0-alpha.10 --features controller
```

This example is from the `anyway-control-net` README. It connects, sets a gain and watches it:

```rust
use anyway_control_client::generated::{events::oca_gain, OcaGainProxy};
use anyway_control_client::Limits;
use anyway_control_net::controller::{connect_tcp, Client};

let client = connect_tcp("192.0.2.10:65000", Limits::default()).await?;
let gain: OcaGainProxy<Client> = client.object(gain_ono);
gain.set_gain(-6.0).await?;
let mut changes = client.watch_property(gain_ono, oca_gain::gain_changed).await?;
while let Some(value) = changes.next().await {
    println!("{:?}", value?);
}
```

`gain_ono` is the object number of the gain. Find it with `anyway-control tree` or from the mirror.

## The live mirror

`anyway_control_net::controller::mirror_tcp` (or `mirror`, over any stream) runs a mirror on a tokio runtime. Its `MirrorHandle` has `set_waker`, `take_changes`, `read` and `set`. The mirror reconnects by itself.

## Over a WebSocket

With the `websocket` feature of `anyway-control-net`, `connect_ws("ws://host[:port]/", limits)` and `mirror_ws` do the same to a device's web listener. The client sends no `Origin`, and the device checks the `Host` it sends, so use a private or loopback address or a `.local` name.

## Any byte stream

`connect_stream` and `mirror` take any connected byte stream: a TLS stream you set up yourself, or a pipe. The crates have no TLS of their own.

## In a web page

See [Control it from the web page](Control-it-from-the-web-page) and the `anyway-control-web` crate.

## What it has been checked against

The controller has been checked against `anyway-control-device`, and read-only with `anyway-control` against the public AES70 test devices. It has not been checked against the text of the standard or the AES70 compliance tool.

Draws on: [crates/anyway-control-client/README.md](https://github.com/Anyway-Audio/anyway-control/blob/main/crates/anyway-control-client/README.md), [crates/anyway-control-net/README.md](https://github.com/Anyway-Audio/anyway-control/blob/main/crates/anyway-control-net/README.md), [README.md](https://github.com/Anyway-Audio/anyway-control/blob/main/README.md).
