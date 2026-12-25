# The anyway-control command

`anyway-control` is a command-line AES70 controller built on `anyway-control-client`. It reads a device's identity and object tree, gets and sets properties, calls methods, watches changes, and lists devices announced on the local network.

From 0.1.0-beta.13 there is a ready-made program: [Download](Download). Or build it from the repository, with Rust 1.95 or later:

```
git clone https://github.com/Anyway-Audio/anyway-control && cd anyway-control
git checkout v0.1.0-beta.13
cargo install --path tools/anyway-control-cli --locked
```

Where Anyway Stream's `anyway` command is installed too, `anyway control info ...` runs the same program.

## Naming a device

- `host:port` or `tcp://host:port`. AES70 devices often listen on 65000.
- `ws://host[:port][/path]`: OCP.1 over a WebSocket, to a device's web listener. `wss://` is not supported (no TLS).
- The device's name, as `anyway-control browse` lists it (for example `"Virtual Amp"`), found by DNS-SD. An address without a port, such as `192.0.2.10`, is a usage error. `--instance NAME` forces a name lookup.
- `--no-mdns` (or the environment variable `ANYWAY_CONTROL_NO_MDNS`) never uses multicast DNS.

## Naming an object

An object is a role path from the root block, with roles joined by `/`, for example `"Ch 1/Gain"`. `/` is the root block. `4097` or `#4097` is an object number. A path that matches nothing, or matches more than one object, fails with exit 1.

## Commands

| Command | What it does |
|---|---|
| `anyway-control browse` | List the AES70 devices announced on the local network |
| `anyway-control info <device>` | The identity and the number of objects |
| `anyway-control tree <device>` | The object tree, from the root block down |
| `anyway-control get <device> <object> [property]` | Every readable property, or one |
| `anyway-control set <device> <object> <property> <value>` | Write a property, then read it back |
| `anyway-control call <device> <object> <method> [inputs...]` | Call a method and print its outputs |
| `anyway-control watch <device> [object]` | Print the current values, then every change |

Every command takes `--json`. `info`, `tree`, `get`, `set` and `call` take `--timeout <seconds>` (default 5). `watch` takes `--count <n>`, `--timeout <seconds>` and `--retry`. It also prints a line that begins with `#` when values cannot be trusted for a while: another controller holds a lock, or notifications are off.

Examples against the virtual amplifier:

```
anyway-control tree 127.0.0.1:65000
anyway-control get 127.0.0.1:65000 "Ch 1/Gain"
anyway-control set 127.0.0.1:65000 "Ch 1/Mute" State Muted
anyway-control call 127.0.0.1:65000 "Ch 1/Gain" GetGain
anyway-control watch 127.0.0.1:65000 --count 5
```

## Values

Integers in decimal. Floats in their shortest form. `true` and `false`. Enum items by name (any case) or number. Lists as `[a, b]`, structs as `{a, b}`. Strings are given bare as a whole argument. With `--json`, enum items are numbers. The [README](https://github.com/Anyway-Audio/anyway-control/blob/main/tools/anyway-control-cli/README.md) lists every form.

## Exit codes

| Code | Meaning |
|---|---|
| 0 | Done |
| 1 | The device answered with an error, or no object matches the path |
| 2 | Could not connect, lost the connection, or timed out. A device's name was not found, or was claimed by several hosts |
| 64 | Bad usage. Nothing was written or called |

## A caution about other people's devices

`set` and `call` change the device. Use them only on devices that are yours. `info`, `tree`, `get` and `watch` only read. See [Other makers' AES70 devices](Other-makers-AES70-devices).
