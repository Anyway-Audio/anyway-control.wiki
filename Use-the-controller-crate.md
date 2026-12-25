# Write a controller

Connect to an AES70 device, read it, change it, and follow what others change. The examples were compiled against 0.1.0-beta.12. The first was run against the amplifier of [Serve a device](Serve-a-device).

```
cargo add anyway-control-client@=0.1.0-beta.13
cargo add anyway-control-net@=0.1.0-beta.13 --features controller
cargo add tokio --features full
```

## Set a gain, then watch it

```rust
use anyway_control_client::generated::{OcaGainProxy, events::oca_gain};
use anyway_control_client::Limits;
use anyway_control_net::controller::{Client, connect_tcp};

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    let client = connect_tcp("127.0.0.1:65000", Limits::default()).await?;
    let gain: OcaGainProxy<Client> = client.object(4097); // `anyway-control tree` shows the number
    gain.set_gain(-6.0).await?;
    println!("{:?}", gain.get_gain().await?);
    let mut changes = client.watch_property(4097, oca_gain::gain_changed).await?;
    while let Some(value) = changes.next().await {
        println!("{:?}", value?);
    }
    Ok(())
}
```

It prints `(-6.0, -80.0, 12.0)`: the gain, its least and its most. Then one line for each change.

## Find a device by name

Add `anyway-control-discovery@=0.1.0-beta.13 --features net`:

```rust
use anyway_control_discovery::net::anyway_dns::driver::MdnsConfig;
use anyway_control_discovery::net::{AnywayEngine, Connector, FindOptions, find};

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    let engine = AnywayEngine::start(MdnsConfig::default())?;
    let found = find(&engine, "Amp 1", &FindOptions::default()).await?;
    let connector = Connector::from_found(&engine, &found);
    let _stream = connector.connect().await?;
    println!("connected");
    Ok(())
}
```

## Choose your layer

| Layer | Use it when |
|---|---|
| `generated` proxies, as above | You know the class |
| `generic` | You learn the class at run time, as the `anyway-control` command does |
| `mirror` | You draw a screen. It keeps a live copy of the device and reconnects by itself |
| `Connection` | You have your own sockets, or no operating system |

`controller::mirror_tcp` in `anyway-control-net` runs the mirror for you. Its example is in the [net README](https://github.com/Anyway-Audio/anyway-control/blob/main/crates/anyway-control-net/README.md#the-live-mirror-over-the-network).

## Good habits

- Find objects by role (`"Ch 1/Gain"`), not by number. Numbers belong to one device.
- Read back what you set. A device may limit it.
- Expect a refusal. Every call can answer with an error.
- When a device ends a session or a subscription itself, it now tells the controller first (an exception notification). The `mirror` subscribes again by itself, and marks the values `Stale` until then.

## Over WebSocket, or TLS

With the feature `websocket`, `connect_ws("ws://192.0.2.10:65001/", limits)` does the same. For TLS, make the stream yourself and hand it to `connect_stream`.
