# Run the virtual device

`virtual-amp` is an example in `aes70-net`. It is a two-channel amplifier with a gain, a mute and a level sensor on each channel. It is the easiest way to see a device and try a controller.

## Start it

```
cargo run -p aes70-net --features device --example virtual-amp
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
cargo run -p aes70-net --features device --example virtual-amp -- --bind 192.0.2.10 --announce
```

Use your own address. Remember that there is no login. Who may connect is decided by the server's peer filter. In the unreleased code on the main branch, the default accepts only this machine and peers on the same local subnet as the address they connected to. The README lists this under "Changes since 0.1.0-alpha.6", A clone of main has it; the published alpha.6 crates do not.

## Find it from another machine

With `--announce`, other machines on the same network can find it:

```
cargo run -p oca -- browse
cargo run -p oca -- info "Virtual Amp"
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

This is the shape `oca tree` prints, from the oca README. Object numbers in your run may differ. The level sensor's reading changes ten times a second.

Draws on: [README.md](https://github.com/TheChaseFiore/primo-mobile/blob/main/README.md), [tools/oca/README.md](https://github.com/TheChaseFiore/primo-mobile/blob/main/tools/oca/README.md), [crates/aes70-net/README.md](https://github.com/TheChaseFiore/primo-mobile/blob/main/crates/aes70-net/README.md), [crates/aes70-net/examples/virtual-amp.rs](https://github.com/TheChaseFiore/primo-mobile/blob/main/crates/aes70-net/examples/virtual-amp.rs).
