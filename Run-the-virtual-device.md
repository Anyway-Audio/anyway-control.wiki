# The virtual device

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

Use your own address. Remember that there is no login. Who may connect is decided by the server's peer filter. The default accepts only this machine and peers on the same local subnet as the address they connected to. See [Serve a device](Serve-a-device).

## Find it from another machine

With `--announce`, other machines on the same network can find it:

```
anyway-control browse
anyway-control info "Virtual Amp"
```

Discovery is IPv4 only. What it has been tried with: [Compatibility](Compatibility).

## The objects

```
(no role)  OcaBlock  #100
  Ch 1  OcaBlock  #4096
    Gain  OcaGain  #4097
    Mute  OcaMute  #4098
    Level  OcaLevelSensor  #4099
  Ch 2  OcaBlock  #4100
    Gain  OcaGain  #4101
    Mute  OcaMute  #4102
    Level  OcaLevelSensor  #4103
```

`anyway-control tree` prints this. The level sensor's reading changes ten times a second.
