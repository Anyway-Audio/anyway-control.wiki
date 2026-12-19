# Serve a device

`anyway-control-device` is the device side of AES70: an object tree, the sessions of controllers (subscriptions, keep-alives, locks), and ready-made blocks, managers and controls such as gain, mute and level sensor. It has no networking. `anyway-control-net` serves a device over TCP.

The easiest model is the `virtual-amp` example. See [Run the virtual device](Run-the-virtual-device) and read its source, `crates/anyway-control-net/examples/virtual-amp.rs`.

## The smallest server

From the `anyway-control-net` README:

```rust
use anyway_control_device::{Device, DeviceInfo, Limits};
use anyway_control_net::device::serve_tcp;

let mut info = DeviceInfo::default();
info.name = "Amp 1".into();
let device = Device::new(info, Limits::default());
// Port 0: the system chooses; 65000 is the usual OCP.1 port.
let (server, handle) = serve_tcp(device, "127.0.0.1:0").await?;
println!("serving on {}", server.local_addr());
tokio::spawn(server.run());
```

Add controls with `device.add(device.root(), "Gain", Gain::new(...))`, as in the controller crate's README. For several listeners (IPv4 and IPv6, for example) use `Server::builder(device)`.

Enable the feature:

```
cargo add anyway-control-device@=0.1.0-alpha.10
cargo add anyway-control-net@=0.1.0-alpha.10 --features device
```

## Who may connect

The default peer filter (`PeerFilter::LocalSubnets`) accepts loopback peers and peers on the subnet of the address the connection arrived at. `PeerFilter::Any` accepts everyone. It also has per-session access levels, so a session can be read-only. By default every session is full.

The filter keeps out the rest of the world, not a neighbour. A host on the same network can forge a source address. This is not authentication.

## Discovery

`anyway-control-discovery` (published from `0.1.0-alpha.8`) announces a device by DNS-SD, with feature `net`, over the multicast DNS engine of `anyway-dns`. IPv4 only. Run so far against a simulated engine and on loopback.

## What is missing

See the crate READMEs' "What is not there" sections: [anyway-control-device](https://github.com/Anyway-Audio/anyway-control/blob/main/crates/anyway-control-device/README.md), [anyway-control-net](https://github.com/Anyway-Audio/anyway-control/blob/main/crates/anyway-control-net/README.md).

Draws on: [crates/anyway-control-net/README.md](https://github.com/Anyway-Audio/anyway-control/blob/main/crates/anyway-control-net/README.md), [crates/anyway-control-device/README.md](https://github.com/Anyway-Audio/anyway-control/blob/main/crates/anyway-control-device/README.md), [README.md](https://github.com/Anyway-Audio/anyway-control/blob/main/README.md).
