# NMOS in your program

`anyway-control-nmos` holds the rules of AMWA NMOS for an audio node. It opens no sockets: you give it requests, times and answers, and it gives you what to send. Anyway Route's node is built on it.

> Want an NMOS node to run, not to write? See [Anyway Route: NMOS](https://github.com/Anyway-Audio/anyway-route/wiki/NMOS).

```
cargo add anyway-control-nmos@=0.1.0-beta.10
cargo add serde_json
```

## What is in it

| Part | What it does |
|---|---|
| Resources | IS-04 v1.3 nodes, devices, sources, flows, senders and receivers, as the exact JSON |
| `is05` | Staging and activating connections, IS-05 v1.1 and v1.2 |
| `bcp004` | Receiver capabilities (BCP-004-01): what a receiver takes, and whether a stream fits |
| `api::Api` | Answers the requests of the Node API and the Connection API |
| `registry::Registry` | A registry (IS-04 v1.0 to v1.3), with the feature `registry`: nodes register, controllers ask what is there |
| `registration::Registrar` | Registers with a registry, keeps the heartbeat, moves to the next registry |

## Schedule a change

Compiled and run against 0.1.0-beta.10:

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

Compiled and run against 0.1.0-beta.10:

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

## Update from 0.1.0-beta.7: a security fix

Before, a web page of any site, open in a browser on your network, could change a node through its NMOS interface. (Anyway Route refuses pages from other sites in its own code, in 0.1.0-beta.3 too.) Now every request is checked first. Your program must pass on the request's `Host`, `Origin` and `Content-Type`, or every change is refused. Build requests with `Request::new` and its `with_` methods. If a node is reached by a DNS name, list it with `Api::set_host_names`.

## Try the registry

> **Do you run the registry of 0.1.0-beta.8 or 0.1.0-beta.9? Update it.** One client that may register could make it use up the computer's memory. This is fixed in 0.1.0-beta.10.
>
> - **The program, from a checkout:** stop it, run `git fetch --tags`, then the last two lines below.
> - **Your own program, with the crate's feature `registry`:** change the version to 0.1.0-beta.10 and build again. Nothing else changes.

It is a program in the repository, not on crates.io. With Rust 1.95 or later:

```
git clone https://github.com/Anyway-Audio/anyway-control && cd anyway-control
git checkout v0.1.0-beta.10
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

Not there: IS-08, IS-10, IS-12, and a node for IS-04 before v1.3. In full: [the README](https://github.com/Anyway-Audio/anyway-control/blob/main/crates/anyway-control-nmos/README.md#what-it-does-not-do).
