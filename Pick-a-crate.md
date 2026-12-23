# Pick a crate

For Rust programmers. Nine crates, all at 0.1.0-beta.10. Rust 1.95 or later.

| I want to | Crates | Page |
|---|---|---|
| Build a device | `anyway-control-device`, `anyway-control-net` | [Serve a device](Serve-a-device) |
| Show a device's sound levels | `anyway-control-face` | [Level meters](Level-meters) |
| Write a controller | `anyway-control-client`, `anyway-control-net` | [Write a controller](Use-the-controller-crate) |
| Control from a web page | `anyway-control-web` | [From a web page](Control-it-from-the-web-page) |
| Find devices by name | `anyway-control-discovery` | [Write a controller](Use-the-controller-crate#find-a-device-by-name) |
| Build an NMOS node | `anyway-control-nmos` | [NMOS in your program](NMOS-in-your-program) |
| Give a device the same objects as an Anyway device | `anyway-control-face` | [Its README](https://github.com/Anyway-Audio/anyway-control/blob/main/crates/anyway-control-face/README.md) |
| Read or write the wire format only | `anyway-control-ocp1`, `anyway-control-model` | [docs.rs](https://docs.rs/anyway-control-ocp1/0.1.0-beta.10) |

## Add them

Every crate pins the others to the same version, so name it, and move them all together:

```
cargo add anyway-control-device@=0.1.0-beta.10
cargo add anyway-control-client@=0.1.0-beta.10
cargo add anyway-control-net@=0.1.0-beta.10 --features device,controller
```

| Feature of `anyway-control-net` | Adds |
|---|---|
| `device` | Serve a device over TCP |
| `web` | Serve it over WebSocket, and a page |
| `controller` | Connect a controller over TCP |
| `websocket` | Connect a controller over WebSocket |

## Small devices

`model`, `ocp1`, `device`, `client` and `face` need no standard library, only `alloc`. CI builds them for a Cortex-M4F (`thumbv7em-none-eabihf`). None has run on such a chip yet. You bring the network, as bytes in and bytes out.

## How the crates are layered

```
model   the classes and types of AES70, generated from its class model
  ocp1    bytes to messages and back
    device   the controlled side         client   the controlling side
      face     Anyway's own objects        web      for a browser
          net   sockets for both (tokio)        discovery   finding by name
```

What each holds, and what is missing: [docs/what-exists.md](https://github.com/Anyway-Audio/anyway-control/blob/main/docs/what-exists.md).
