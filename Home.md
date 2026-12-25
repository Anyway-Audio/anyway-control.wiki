# Anyway Control

Anyway Control is AES70 (OCA) in Rust: the open standard for reading and changing audio devices over a network. It has both sides, the device that is controlled and the controller, and a command to try them from a terminal.

> **Want to route audio from a web page?** Install [Anyway Route](https://github.com/Anyway-Audio/anyway-route/wiki/Getting-started). It uses this project underneath.

**Newest release: 0.1.0-beta.13**, as nine crates on crates.io. Any beta may change the API.

> **New: the three programs to download,** for Linux, macOS and Windows: `anyway-control`, `anyway-nmos-control` and `anyway-nmos-registry`. [Download](Download). A take of many receivers now works on real devices too: 15 or more from one device used to be left undone.
>
> **One thing breaks,** in a test helper: `VirtualEngine` (crate `anyway-control-face`, feature `engine`) has a new field, `output_groups`. Give it `output_groups: Vec::new()`, or end the literal with `..Default::default()`. Otherwise, change the version and build again. (0.1.0-beta.12 broke two things in `anyway-control-nmos`: [what to change](NMOS-in-your-program#update-to-010-beta12).)

> **Good reasons to update,** if you built a device with these crates:
>
> - When a device ends a connection, the other side now learns why. Before, the reason was often lost, on Windows most of all. New in 0.1.0-beta.12.
> - A device that was flooded with traffic could drop controllers that had kept in touch. From 0.1.0-beta.11 it does not, but for one rare case that we know of.
> - One client could slow every controller of a device by sending pings without end. It is cut off from 0.1.0-beta.11.
> - Do you run the NMOS registry of 0.1.0-beta.9 or older? One client could use up the computer's memory. [How to update](NMOS-in-your-program#try-the-registry).

> **Updating does not protect anything by itself.** Anyway Control has [secure control](Secure-control), which lets only approved controllers change a device. It is off by default, nobody outside the project has reviewed it, and **Anyway Route does not use it yet**. Anyone on your network can still change an Anyway Route computer.

## Start here

| I want to... | Page |
|---|---|
| Try it in a few minutes | [Getting started](Getting-started) |
| Look at a device, or change it, from a terminal | [The anyway-control command](Use-the-anyway-control-command) |
| Control another maker's device | [Other makers' AES70 devices](Other-makers-AES70-devices) |
| Choose the right crate | [Pick a crate](Pick-a-crate) |
| Build an AES70 device | [Serve a device](Serve-a-device) |
| Show a device's sound levels | [Level meters](Level-meters) |
| Write a controller | [Write a controller](Use-the-controller-crate) |
| Control from a web page | [Control it from the web page](Control-it-from-the-web-page) |
| Connect NMOS devices, build an NMOS node, or try a registry | [NMOS in your program](NMOS-in-your-program) |
| Let only approved controllers change a device | [Secure control](Secure-control) |
| Fix a problem | [Troubleshooting](Troubleshooting), [FAQ](FAQ) |
| Look up a word | [Glossary](Concepts) |
| See what has been tested | [Compatibility](Compatibility) |
| See which parts of AES70 it follows | [Standards and departures](Standards-and-departures) |
| See what is being built | [In development](In-development) |

## Read this before you rely on it

- **There is no login and no encryption, unless a program is built with [secure control](Secure-control) and its owner turns it on.** Otherwise anyone who can reach a device built on these crates can control it. Use a network you trust. No Anyway program has secure control yet.
- No maker's AES70 device or controller has been tried yet. See [Compatibility](Compatibility).
- On Windows only the automatic tests have run.

This project is independent. It is not affiliated with or endorsed by the OCA Alliance or the Audio Engineering Society.

## The family

Anyway Control is one part of [Anyway Audio](https://anyway.audio). [How the products fit together](https://github.com/Anyway-Audio/anyway-route/wiki/How-the-products-fit-together).
