# Run the virtual device

`virtual-amp` is an example in `anyway-control-net`. It is a two-channel amplifier with a gain, a mute and a level sensor on each channel. It is the easiest way to see a device and try a controller.

## Start it

```
cargo run -p anyway-control-net --features device --example virtual-amp
```

The usage line, from the source:

```
virtual-amp [--port N] [--bind IP] [--announce] [--web ADDR [--page DIR]]
```

| Option | Meaning |
|---|---|
| `--port N` | The TCP port. Default 65000 |
| `--bind IP` | The address to listen on. Default: all IPv4 addresses |
| `--announce` | Announce the TCP listener by DNS-SD on the local network. Without it, no multicast DNS is started |
| `--web ADDR` | Also serve a web listener (needs `--features web`). See [Control it from the web page](Control-it-from-the-web-page) |
| `--page DIR` | The control page's files, as `scripts/web-page.sh` builds them. Needs `--web` |

Stop it with Ctrl-C.

## Choose where it listens

Without `--bind`, the example listens on every IPv4 address. To keep it on one interface, give that address:

```
cargo run -p anyway-control-net --features device --example virtual-amp -- --bind 192.0.2.10 --announce
```

Use your own address. Remember that there is no login. Who may connect is decided by the server's peer filter. The default accepts only this machine and peers on the same local subnet as the address they connected to (from `0.1.0-alpha.7`). See [Serve a device](Serve-a-device).

## Find it from another machine

With `--announce`, other machines on the same network can find it:

```
cargo run -p anyway-control-cli -- browse
cargo run -p anyway-control-cli -- info "Virtual Amp"
```

Discovery has been run on loopback and against a simulated engine only. It has not been tried with a real network's other responders (Bonjour, Avahi), several interfaces, or IPv6 (not supported).

## The objects

```
Root  OcaBlock  #100
  Ch 1  OcaBlock  #4096
    Gain  OcaGain  #4097
    Mute  OcaMute  #4098
    Level  OcaLevelSensor  #4099
```

This is the shape `anyway-control tree` prints, from the `anyway-control` README. Object numbers in your run may differ. The level sensor's reading changes ten times a second.

Draws on: [README.md](https://github.com/Anyway-Audio/anyway-control/blob/main/README.md), [tools/anyway-control-cli/README.md](https://github.com/Anyway-Audio/anyway-control/blob/main/tools/anyway-control-cli/README.md), [crates/anyway-control-net/README.md](https://github.com/Anyway-Audio/anyway-control/blob/main/crates/anyway-control-net/README.md), [crates/anyway-control-net/examples/virtual-amp.rs](https://github.com/Anyway-Audio/anyway-control/blob/main/crates/anyway-control-net/examples/virtual-amp.rs).
