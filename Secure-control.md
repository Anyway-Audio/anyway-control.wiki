# Secure control

For Rust programmers who build an AES70 device. New in 0.1.0-beta.8.

**Do you use Anyway Route? This does not protect it.** No update of anything changes that today. Anyone on your network can still change its routes, so keep it on a network you trust.

Normally anyone who can reach a device can change it. With secure control, a device takes changes only from controllers its owner approved.

> **Read this first.**
> - It is **off by default**, in the build and in the device.
> - **Nobody outside the project has reviewed it yet.**
> - **No Anyway program has it yet:** not Anyway Route, not the `anyway-control` command, not the example amplifier. Your own program must build it in, at both ends.

## How it works

1. Every controller and every device has a key of its own.
2. The owner approves a controller once. The controller shows six digits, and someone who already controls the device types them in there. A pasted line of text works too. This is called pairing.
3. After that the two talk over an encrypted connection (TLS 1.3), and each proves its key.
4. The owner gives each controller a role:

| Role | May |
|---|---|
| Viewer | Read |
| Operator | Read, and use the controls |
| Admin | Everything |

## What it does not stop

- In the mode `Secure`, everyone else on the network can still **read**. The mode `SecureStrict` stops that too.
- Any program on the device's own computer still counts as an admin.
- A web page cannot be approved yet. From another computer it can only read. (0.1.0-beta.12 has the library's part for it, on both ends. No page uses it yet.)
- It is our own addition. AES70's own secure sessions are not built, so other makers' controllers cannot use it.

What it stops and what it does not, row by row: [the design](https://github.com/Anyway-Audio/anyway-control/blob/main/docs/design/secure-control.md). In short: [Trust and security](https://github.com/Anyway-Audio/anyway-control/blob/main/docs/trust-and-security.md).

## Turn it on in your device

Add the feature `secure`:

```
cargo add anyway-control-net@=0.1.0-beta.13 --features device,secure
```

Use `Server::secured(device, security)` in place of `Server::open_to_everyone(device)`. A new `Security` is still open to everyone. It takes effect when the owner turns it on, with `Security::set_mode`. The [net README](https://github.com/Anyway-Audio/anyway-control/blob/main/crates/anyway-control-net/README.md) and [docs.rs](https://docs.rs/anyway-control-net/0.1.0-beta.13) have the rest.
