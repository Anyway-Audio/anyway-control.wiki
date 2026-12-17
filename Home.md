# Primo Mobile

Primo Mobile is AES70 (OCA) device control, written in Rust. AES70 is the Audio Engineering Society's standard for controlling and monitoring networked audio devices: reading and setting gain, mute, levels, and more.

It has a device side (to build an AES70 device), a controller side (to control one), a command-line controller called `oca`, and a small control web page.

## Who it is for

- Developers building an AES70 device in Rust.
- Developers writing a controller: a program, a script or a web page.
- Anyone who wants to look at an AES70 device from a terminal.

New to the words? See [Concepts](Concepts).

## Status: alpha

Everything is alpha (`0.1.0-alpha.6` is the latest release). Read these limits:

- Expect the API to change. Each crate pins the others to the exact same version.
- **Nothing has been checked against the text of the standard, a real device or the AES70 compliance tool.**
- The device side has been driven by one outside controller (AES70py). The controller side has read the public AES70 test devices.
- Both sides speak OCP.1 over TCP, or over a byte stream you supply. There is no UDP and no TLS of its own, and no secure sessions. Anyone on the network can control a device built on these crates. Run it on a network you trust.
- Discovery (DNS-SD) has run on loopback and against a simulated engine only. The `aes70-discovery` crate and the `oca` tool are not published.
- The control web page has been seen in headless Firefox only. It has not been tried in Chrome or Safari, or on a phone.

This project is independent. It is not affiliated with or endorsed by the OCA Alliance or the Audio Engineering Society.

## What is in it

| Piece | What it is |
|---|---|
| `aes70-model` | The AES70 data types and class tables, generated from the official class model |
| `aes70-ocp1` | The OCP.1 wire protocol |
| `aes70-device` | The device side: an object tree and ready-made controls (gain, mute, level sensor and more) |
| `aes70-controller` | The controller side: typed calls, generic access by name, and a live mirror of a device |
| `aes70-net` | TCP, and WebSocket, adapters on tokio for both sides |
| `aes70-web` | The controller in a web page (WebAssembly) |
| `aes70-discovery` | DNS-SD discovery (not published) |
| `oca` | A command-line controller (built from the repository, not published) |

## Where to go

| I want to... | Page |
|---|---|
| Try it in a few minutes | [Getting started](Getting-started) |
| Run the example device | [Run the virtual device](Run-the-virtual-device) |
| Open it in a browser | [Control it from the web page](Control-it-from-the-web-page) |
| Use `oca` | [Use the oca command](Use-the-oca-command) |
| Write a controller in Rust | [Use the controller crate](Use-the-controller-crate) |
| Serve my own device | [Serve a device](Serve-a-device) |
| Fix a problem | [Troubleshooting and FAQ](Troubleshooting-and-FAQ) |
| Learn the words | [Concepts](Concepts) |
| See the other two projects | [How the three fit together](How-the-three-fit-together) |
| Help | [Contributing and help wanted](Contributing-and-help-wanted) |

## Links

- Repository: <https://github.com/TheChaseFiore/primo-mobile>
- README: [README.md](https://github.com/TheChaseFiore/primo-mobile/blob/main/README.md)
- Security reports: [SECURITY.md](https://github.com/TheChaseFiore/primo-mobile/blob/main/SECURITY.md) (privately)
- Licence: GNU Affero General Public License 3.0 or later from the release after `0.1.0-alpha.6`; Mozilla Public License 2.0 for `0.1.0-alpha.3` to `0.1.0-alpha.6` (MIT or Apache-2.0 before). Commercial licences: [COMMERCIAL.md](https://github.com/TheChaseFiore/primo-mobile/blob/main/COMMERCIAL.md)

Draws on: [README.md](https://github.com/TheChaseFiore/primo-mobile/blob/main/README.md), [SECURITY.md](https://github.com/TheChaseFiore/primo-mobile/blob/main/SECURITY.md).
