# NMOS in your program

`anyway-control-nmos` holds the rules of AMWA NMOS for an audio node. It opens no sockets: you give it requests, times and answers, and it gives you what to send. Anyway Route's node is built on it.

> Want an NMOS node to run, not to write? See [Anyway Route: NMOS](https://github.com/Anyway-Audio/anyway-route/wiki/NMOS).

```
cargo add anyway-control-nmos@=0.1.0-beta.8
cargo add serde_json
```

## What is in it

| Part | What it does |
|---|---|
| Resources | IS-04 v1.3 nodes, devices, sources, flows, senders and receivers, as the exact JSON |
| `is05` | Staging and activating connections, IS-05 v1.1 and v1.2 |
| `api::Api` | Answers the requests of the Node API and the Connection API |
| `registry::Registry` | A registry (IS-04 v1.0 to v1.3), with the feature `registry`: nodes register, controllers ask what is there |
| `registration::Registrar` | Registers with a registry, keeps the heartbeat, moves to the next registry |

## Schedule a change

Compiled and run against 0.1.0-beta.8:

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

## Update from 0.1.0-beta.7: a security fix

Before, a web page of any site, open in a browser on your network, could change a node through its NMOS interface. (Anyway Route refuses pages from other sites in its own code, in 0.1.0-beta.3 too.) Now every request is checked first. Your program must pass on the request's `Host`, `Origin` and `Content-Type`, or every change is refused. Build requests with `Request::new` and its `with_` methods. If a node is reached by a DNS name, list it with `Api::set_host_names`.

## Try the registry

It is a program in the repository, not on crates.io. With Rust 1.95 or later:

```
git clone https://github.com/Anyway-Audio/anyway-control && cd anyway-control
git checkout v0.1.0-beta.8
cargo run -p anyway-nmos-registry -- --listen 127.0.0.1:8010
```

Then, in a second terminal, ask it for its nodes:

```
curl http://127.0.0.1:8010/x-nmos/query/v1.3/nodes
```

It answers `[]` until a node registers. **It has no login and no encryption.** It keeps everything in memory, so a restart empties it, and nodes register again. Every flag: [docs/nmos-registry.md](https://github.com/Anyway-Audio/anyway-control/blob/main/docs/nmos-registry.md).

## You bring

The HTTP listener and client, multicast DNS, timers, and the decision who may connect. There is no TLS and no authorization in it.

Not there: IS-08, IS-10, IS-12, receiver capabilities, IS-04 before v1.3. In full: [the README](https://github.com/Anyway-Audio/anyway-control/blob/main/crates/anyway-control-nmos/README.md#what-it-does-not-do).
