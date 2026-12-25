# NMOS in your program

`anyway-control-nmos` holds the rules of AMWA NMOS for an audio node. It opens no sockets: you give it requests, times and answers, and it gives you what to send. Anyway Route's node is built on it.

> Want an NMOS node to run, not to write? See [Anyway Route: NMOS](https://github.com/Anyway-Audio/anyway-route/wiki/NMOS).

```
cargo add anyway-control-nmos@=0.1.0-beta.12
cargo add serde_json
```

## What is in it

| Part | What it does |
|---|---|
| Resources | IS-04 v1.3 nodes, devices, sources, flows, senders and receivers, as the exact JSON |
| `is05` | Staging and activating connections, IS-05 v1.1 and v1.2 |
| `bcp004` | Receiver capabilities (BCP-004-01): what a receiver takes, and whether a stream fits |
| `is08` | Channel mapping (IS-08): which input channel feeds which output channel |
| `is09` | System settings (IS-09): serve them, or read them at start |
| `ncp` | Status monitoring (IS-12, BCP-008), with the feature `is12`: how each receiver and sender is doing |
| `controller` | The other side, with the feature `controller`: follow what is on the network, and connect it. [Try it from a terminal](#a-controller-for-a-terminal) |
| `api::Api` | Answers the requests of the Node API and the Connection API |
| `registry::Registry` | A registry (IS-04 v1.0 to v1.3), with the feature `registry`: nodes register, controllers ask what is there |
| `registration::Registrar` | Registers with a registry, keeps the heartbeat, moves to the next registry |

## Schedule a change

Compiled and run against 0.1.0-beta.12:

```rust
use anyway_control_nmos::is05::{
    ActivationMode, Connection, Constraints, SenderLeg, SenderPatch, SenderStaged, Staging,
};
use anyway_control_nmos::TaiTime;

let interface = "192.0.2.10".parse().unwrap();
let staged = SenderStaged {
    receiver_id: None,
    master_enable: true,
    transport_params: vec![SenderLeg::default()],
};
let mut sender = Connection::new(staged, Constraints::rtp_sender(&[&[interface]])).unwrap();

// A controller schedules a change two seconds after its request.
let patch: SenderPatch = serde_json::from_str(
    r#"{"master_enable": false,
        "activation": {"mode": "activate_scheduled_relative", "requested_time": "2:0"}}"#,
)
.unwrap();
let now = TaiTime::new(1_800_000_000, 0).unwrap();
let Staging::Scheduled(pending) = sender.patch(&patch, now).unwrap() else { panic!() };
assert_eq!(pending.mode, ActivationMode::ScheduledRelative);
assert_eq!(pending.activation_time, TaiTime::new(1_800_000_002, 0).unwrap());

// Locked until then: another change is refused with 423.
assert_eq!(sender.patch(&SenderPatch::default(), now).unwrap_err().code, 423);

// The caller's timer, on TAI time, takes the activation when it is due.
assert!(sender.take_due(now).is_none());
let (params, _) = sender.take_due(pending.activation_time).unwrap();
assert!(!params.master_enable);
assert!(!sender.locked());
```

## Does this stream fit this receiver?

New in 0.1.0-beta.9. A receiver can say what it takes: the format, the channels, the rate, the packet time. NMOS calls this receiver capabilities, BCP-004-01. `bcp004` writes that, and checks a stream against it.

Compiled and run against 0.1.0-beta.12:

```rust
use anyway_control_nmos::bcp004::{evaluate, ConstraintSet, StreamParams, Verdict};
use anyway_control_nmos::is04::Rational;

// What the receiver takes: 1 to 8 channels of L24 at 48 kHz, in 1 ms packets.
let takes = [ConstraintSet::default()
    .media_types(&["audio/L24"])
    .channel_count(1, 8)
    .sample_rates(&[48_000])
    .packet_times(&[1.0])];

// A stream at 96 kHz.
let rate = Rational { numerator: 96_000, denominator: None };
let stream = StreamParams::audio("audio/L24", 2, rate, 24, Some(1.0));

match evaluate(&takes, &stream) {
    Verdict::Satisfied { .. } => println!("it fits"),
    Verdict::NotSatisfied(unmet) => {
        let why = unmet.nearest.expect("one set is enabled");
        println!("it does not fit: it has {}, the receiver takes {}", why.had, why.takes);
    }
    Verdict::Unknown { not_evaluated, .. } => println!("cannot tell: {not_evaluated:?}"),
}
```

It prints `it does not fit: it has 96000, the receiver takes 48000`.

There are three answers, not two. **`Unknown` is not a yes:** something in the receiver's list, or about the stream, could not be read. Tell the user that.

You give it the stream's values. It does not read them from a stream description (SDP). Anyway Route's own receivers do not state their capabilities yet.

## Show how a device is doing

New in 0.1.0-beta.11. Each receiver and each sender gets a status monitor, and a control system reads it (IS-12, with BCP-008). **What your device does not measure is never shown as healthy.**

- The feature `is12` holds the model and the messages, with no sockets.
- The feature `is12-net` adds the WebSocket connections, on your own listener. It needs tokio.
- A control system may only read, unless your program lets it do more.

With AMWA's test tool, our example device passes 118 tests of IS-12 and fails none. 19 could not be tested, mostly parts it does not have. Anyway Route serves it from 0.1.0-beta.6. How it works, and every result: [docs/design/nmos-is12.md](https://github.com/Anyway-Audio/anyway-control/blob/main/docs/design/nmos-is12.md).

## Channel mapping and system settings

New in 0.1.0-beta.11. Anyway Route has them from 0.1.0-beta.6.

- **Channel mapping (IS-08):** a control system reads and changes which input channel feeds which output channel. `is08::ChannelMapping` answers it, and checks every limit your device states.
- **System settings (IS-09):** settings for the whole plant, in one place. `is09::handle` serves them, `is09::Reader` reads them at start. To try it, start the registry below with `--system FILE`: [what goes in the file](https://github.com/Anyway-Audio/anyway-control/blob/main/docs/nmos-registry.md#the-system-api-is-09).

## A controller for a terminal

New in 0.1.0-beta.12: `anyway-nmos-control` finds the registry, lists the senders and receivers, and connects them. **From 0.1.0-beta.13 it is a [download](Download).** Or build it, with Rust 1.95 or later:

```
git clone https://github.com/Anyway-Audio/anyway-control && cd anyway-control
git checkout v0.1.0-beta.13
cargo run -p anyway-nmos-control -- list
cargo run -p anyway-nmos-control -- connect "Amp 1/In 1" Mic
```

Without a command, it asks for one after the other:

| Command | What it does |
|---|---|
| `list`, `watch` | Shows what is there, or what changes |
| `connect RECEIVER SENDER` | Connects one, now |
| `hold RECEIVER SENDER` | Notes a change. Nothing is sent |
| `take now` | Sends everything held |
| `take 5` | The same, to switch together 5 seconds from now |
| `undo` | Puts back what the last take or connect did, but not what somebody else has changed since |

- **It asks a device who it is before it changes it.** If anything is not as you saw it, it sends nothing and says so.
- **Done means done.** It reads the device again, and names each one that did not change.
- **Ctrl-C** during a take cancels what is not due yet.

> **Try it on your devices before a show.** It has run with our own engines and with made-up devices only, never with another maker's. It has no login and no encryption. Do you have several registries, or strangers on the network? Name yours: `--registry 192.0.2.50:8010`.

Every command and limit: [docs/nmos-controller.md](https://github.com/Anyway-Audio/anyway-control/blob/v0.1.0-beta.13/docs/nmos-controller.md).

New in 0.1.0-beta.13: a take of 15 or more receivers from one device works. A device that answers 503 (busy) is waited for, and at most five requests run at once to one address. Against five Anyway Route computers, takes of 10, 15, 30 and 50 receivers all changed every receiver.

**In your own program:** the rules are the feature `controller` of `anyway-control-nmos`. The network code is `anyway-control-nmos-net`, which is not on crates.io yet.

## Update to 0.1.0-beta.12

Two things break, for programs that use these features:

| Feature | What changed | What to do |
|---|---|---|
| `controller` | The last argument of `Operation::new`, `Take::new` and `compare` is `&dyn Now`, no longer a function | Pass `&AsHeld { held, peers }`: `held` is your mirror or all sources, `peers` the filter of addresses that may be called. For anything else, implement `Now`. Both are in `controller::connect` |
| `is12` | `ncp::monitor::Observation` has a new field, `taken` | Give it a count of the activations, also of those that changed nothing. With a constant, only those that change something are seen |

## Update from 0.1.0-beta.7: a security fix

Before, a web page of any site, open in a browser on your network, could change a node through its NMOS interface. (Anyway Route refuses pages from other sites in its own code, in 0.1.0-beta.3 and later.) Now every request is checked first. Your program must pass on the request's `Host`, `Origin` and `Content-Type`, or every change is refused. Build requests with `Request::new` and its `with_` methods. If a node is reached by a DNS name, list it with `Api::set_host_names`.

## Try the registry

> **Do you run the registry of 0.1.0-beta.8 or 0.1.0-beta.9? Update it.** One client that may register could make it use up the computer's memory. This is fixed in 0.1.0-beta.10.
>
> - **The program, from a checkout:** stop it, run `git fetch --tags`, then the last two lines below.
> - **Your own program, with the crate's feature `registry`:** change the version to 0.1.0-beta.12 and build again. Nothing else changes.

It is a program in the repository, not on crates.io. With Rust 1.95 or later:

```
git clone https://github.com/Anyway-Audio/anyway-control && cd anyway-control
git checkout v0.1.0-beta.13
cargo run -p anyway-nmos-registry -- --listen 127.0.0.1:8010
```

Then, in a second terminal, ask it for its nodes:

```
curl http://127.0.0.1:8010/x-nmos/query/v1.3/nodes
```

It answers `[]` until a node registers. **It has no login and no encryption.** It keeps everything in memory, so a restart empties it, and nodes register again.

How much it holds at most:

| | For everything | For one resource |
|---|---|---|
| As text | 64 MiB | 256 KiB |
| In memory | 512 MiB | 4 MiB |

When it is full, it answers 503. One resource that is too large gets 413. In our test, 1,500 nodes with 51,000 resources in all took 325 MB. In your own program you can set the memory limits: `Config::max_held_bytes` and `Config::max_resource_held_bytes`.

Every flag: [docs/nmos-registry.md](https://github.com/Anyway-Audio/anyway-control/blob/main/docs/nmos-registry.md).

## You bring

The HTTP listener and client, multicast DNS, timers, and the decision who may connect. There is no TLS and no authorization in it.

Not there: IS-10 (logins), and a node for IS-04 before v1.3. In full: [the README](https://github.com/Anyway-Audio/anyway-control/blob/main/crates/anyway-control-nmos/README.md#what-it-does-not-do).
