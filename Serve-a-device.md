# Serve a device

Make your program an AES70 device that any controller can read and change. The examples were compiled and run against 0.1.0-beta.7.

```
cargo add anyway-control-device@=0.1.0-beta.7
cargo add anyway-control-net@=0.1.0-beta.7 --features device
cargo add tokio --features full
```

## A two-channel amplifier

```rust
use anyway_control_device::controls::{Gain, Mute};
use anyway_control_device::{Block, Device, DeviceInfo, Limits};
use anyway_control_net::device::serve_tcp;

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    let mut info = DeviceInfo::default();
    info.manufacturer = "Example Audio".into();
    info.model = "Two-channel amp".into();
    info.name = "Amp 1".into();
    let mut device = Device::new(info, Limits::default());
    for channel in ["Ch 1", "Ch 2"] {
        let block = device.add(device.root(), channel, Block::new())?;
        device.add(block, "Gain", Gain::new("Gain", -80.0..=12.0, 0.0))?;
        device.add(block, "Mute", Mute::new("Mute", false))?;
    }
    let (server, _handle) = serve_tcp(device, "127.0.0.1:65000").await?;
    println!("serving on {}", server.local_addr());
    server.run().await?;
    Ok(())
}
```

Run it, then look at it:

```
$ anyway-control tree 127.0.0.1:65000
(no role)  OcaBlock  #100
  Ch 1  OcaBlock  #4096
    Gain  OcaGain  #4097
    Mute  OcaMute  #4098
  Ch 2  OcaBlock  #4099
    Gain  OcaGain  #4100
    Mute  OcaMute  #4101
```

## React to a change, or make one

`serve_tcp` gives back a handle. Your program reaches the device through it. A change made with `Device::with` is told to every controller that subscribed. The [device README](https://github.com/Anyway-Audio/anyway-control/blob/main/crates/anyway-control-device/README.md) shows this, and how to write an object of your own.

## The port

AES70 allows TCP ports 49152 to 65535 only, and the crate refuses others. 65000 is usual. Port 0 picks a free one in that range.

## Who may connect

- **By default:** this computer, and its own subnet.
- `PeerFilter::Any` lets everyone in.
- `network_access(Access::ReadOnly)` lets others read but not change.

This is a filter, not a login. A neighbour on the network can fake an address. Never put a device on the internet. More: [Trust and security](https://github.com/Anyway-Audio/anyway-control/blob/main/docs/trust-and-security.md).

## Announce it

A device is not announced unless you ask. With `anyway-control-discovery` and its feature `net`, `Announcement::start` announces it by multicast DNS and says goodbye when dropped. The [discovery README](https://github.com/Anyway-Audio/anyway-control/blob/main/crates/anyway-control-discovery/README.md#the-network-side-feature-net) has the example.

## A bigger example

`virtual-amp` adds level meters, WebSocket and a web page: [The virtual device](Run-the-virtual-device).
