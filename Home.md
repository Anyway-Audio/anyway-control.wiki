# Anyway Control

Anyway Control is AES70 (OCA) in Rust: the open standard for reading and changing audio devices over a network. It has both sides, the device that is controlled and the controller, and a command to try them from a terminal.

> **Want to route audio from a web page?** Install [Anyway Route](https://github.com/Anyway-Audio/anyway-route/wiki/Getting-started). It uses this project underneath.

**Newest release: 0.1.0-beta.7**, as nine crates on crates.io. Any beta may change the API.

## Start here

| I want to... | Page |
|---|---|
| Try it in a few minutes | [Getting started](Getting-started) |
| Look at a device, or change it, from a terminal | [The anyway-control command](Use-the-anyway-control-command) |
| Control another maker's device | [Other makers' AES70 devices](Other-makers-AES70-devices) |
| Choose the right crate | [Pick a crate](Pick-a-crate) |
| Build an AES70 device | [Serve a device](Serve-a-device) |
| Write a controller | [Write a controller](Use-the-controller-crate) |
| Control from a web page | [Control it from the web page](Control-it-from-the-web-page) |
| Build an NMOS node | [NMOS in your program](NMOS-in-your-program) |
| Fix a problem | [Troubleshooting](Troubleshooting), [FAQ](FAQ) |
| Look up a word | [Glossary](Concepts) |
| See what has been tested | [Compatibility](Compatibility) |
| See which parts of AES70 it follows | [Standards and departures](Standards-and-departures) |
| See what is being built | [In development](In-development) |

## Read this before you rely on it

- **There is no login and no encryption.** Anyone who can reach a device built on these crates can control it. Use a network you trust.
- No maker's AES70 device or controller has been tried yet. See [Compatibility](Compatibility).
- Nothing has run on Windows.

This project is independent. It is not affiliated with or endorsed by the OCA Alliance or the Audio Engineering Society.

## The family

Anyway Control is one part of [Anyway Audio](https://anyway.audio). [How the products fit together](https://github.com/Anyway-Audio/anyway-route/wiki/How-the-products-fit-together).
