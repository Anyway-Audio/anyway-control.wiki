# Use the oca command

`oca` is a command-line AES70 controller built on `aes70-controller`. It reads a device's identity and object tree, gets and sets properties, calls methods, watches changes, and lists devices announced on the local network.

It is built from the repository and not published. Do not `cargo install oca`: the name belongs to another project.

```
cargo build -p oca
cargo run -p oca -- info 127.0.0.1:65000
```

## Naming a device

- `host:port` or `tcp://host:port`. AES70 devices often listen on 65000.
- `ws://host[:port][/path]`: OCP.1 over a WebSocket, to a device's web listener. `wss://` is not supported (no TLS).
- The device's name, as `oca browse` lists it (for example `"Virtual Amp"`), found by DNS-SD. An address without a port, such as `192.0.2.10`, is a usage error. `--instance NAME` forces a name lookup.
- `--no-mdns` (or the environment variable `OCA_NO_MDNS`) never uses multicast DNS.

## Naming an object

An object is a role path from the root block, with roles joined by `/`, for example `"Ch 1/Gain"`. `/` is the root block. `4097` or `#4097` is an object number. A path that matches nothing, or matches more than one object, fails with exit 1.

## Commands

| Command | What it does |
|---|---|
| `oca browse` | List the AES70 devices announced on the local network |
| `oca info <device>` | The identity and the number of objects |
| `oca tree <device>` | The object tree, from the root block down |
| `oca get <device> <object> [property]` | Every readable property, or one |
| `oca set <device> <object> <property> <value>` | Write a property, then read it back |
| `oca call <device> <object> <method> [inputs...]` | Call a method and print its outputs |
| `oca watch <device> [object]` | Print the current values, then every change |

Every command takes `--json`. `info`, `tree`, `get`, `set` and `call` take `--timeout <seconds>` (default 5). `watch` takes `--count <n>`, `--timeout <seconds>` and `--retry`.

Examples against the virtual amplifier:

```
oca tree 127.0.0.1:65000
oca get 127.0.0.1:65000 "Ch 1/Gain"
oca set 127.0.0.1:65000 "Ch 1/Mute" State Muted
oca call 127.0.0.1:65000 "Ch 1/Gain" GetGain
oca watch 127.0.0.1:65000 --count 5
```

## Values

Integers in decimal. Floats in their shortest form. `true` and `false`. Enum items by name (any case) or number. Lists as `[a, b]`, structs as `{a, b}`. Strings are given bare as a whole argument. The oca README lists every form.

## Exit codes

| Code | Meaning |
|---|---|
| 0 | Done |
| 1 | The device answered with an error, or no object matches the path |
| 2 | Could not connect, lost the connection, or timed out. A device's name was not found, or was claimed by several hosts |
| 64 | Bad usage. Nothing was written or called |

## A caution about other people's devices

Do not send `set` or `call` to devices that are not yours. Reading with `info`, `tree`, `get` and `watch` is the read-only way to look.

Draws on: [tools/oca/README.md](https://github.com/TheChaseFiore/primo-mobile/blob/main/tools/oca/README.md).
