# Level meters

For Rust programmers who build an AES70 device. New in 0.1.0-beta.9, in `anyway-control-face`.

Your device measures the level of its channels. `Meters` shows those levels to every AES70 controller, with the standard's own objects.

> **To see it at work,** open the page of Anyway Route 0.1.0-beta.5: it shows [live levels](https://github.com/Anyway-Audio/anyway-route/wiki/Use-the-routing-page#levels) with these objects.

## What a controller sees

A block called `Meters`, with:

- **Two meters for each channel:** the peak, and the RMS (a kind of average). In dBFS, from -144 to 0.
- **Four lists:** inputs, outputs, what is received for each output, and sends. A list tells all its levels in one message, ten times a second. So 64 channels need no more messages than two.

**A channel that is not measured says so.** Its state is `Unknown` and its value is `NaN` ("not a number"). It never looks like silence.

## An example

Two inputs, with a fixed level in place of real audio.

```
cargo add anyway-control-device@=0.1.0-beta.12
cargo add anyway-control-face@=0.1.0-beta.12
cargo add anyway-control-net@=0.1.0-beta.12 --features device
cargo add tokio --features full
```

Compiled and run against 0.1.0-beta.12:

```rust
use std::time::{Duration, Instant};

use anyway_control_device::{Device, DeviceInfo, Limits};
use anyway_control_face::meters::PERIOD_MS;
use anyway_control_face::{Level, MeterFrame, Meters};
use anyway_control_net::device::Server;

/// Your audio code goes here: the peak and the RMS of a channel, in dBFS.
fn measure(_channel: usize) -> Level {
    Level::new(-12.0, -15.0)
}

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    let mut device = Device::new(DeviceInfo::default(), Limits::default());
    let mut meters = Meters::build(&mut device)?;
    // Two inputs, no outputs, no sends. Nothing measured yet.
    let empty = MeterFrame::sized(2, 0, &[]);
    meters.refresh(&mut device, 0, &empty)?;

    let (server, handle) = Server::open_to_everyone(device)
        .tcp("127.0.0.1:65000".parse()?)
        .start()
        .await?;
    tokio::spawn(server.run());

    let start = Instant::now();
    let mut tick = tokio::time::interval(Duration::from_millis(PERIOD_MS));
    loop {
        tick.tick().await;
        let now = start.elapsed().as_millis() as u64;
        let mut frame = empty.clone();
        let done = handle.with(move |device| {
            // Measure only while somebody looks.
            if meters.watched(device, now) {
                for (channel, level) in frame.inputs.iter_mut().enumerate() {
                    *level = Some(measure(channel));
                }
                meters.refresh(device, now, &frame).expect("room for the meters");
            }
            meters
        });
        let Some(back) = done.await else { return Ok(()) };
        meters = back;
    }
}
```

Run it, then read a meter twice, within five seconds:

```
anyway-control get 127.0.0.1:65000 "Meters/Input 1 Peak" Reading
anyway-control get 127.0.0.1:65000 "Meters/Input 1 Peak" Reading
```

The first answer is `NaN`: nobody was looking, so nothing was measured. The second is `-12`. To follow it live: `anyway-control watch 127.0.0.1:65000 "Meters/Input 1 Peak"`.

## Good to know

- `watched` says whether anybody looks: a controller has subscribed, or read a meter in the last 5 seconds. Measure only then.
- Call `watched` every 100 ms, even when you have nothing to tell. If your audio code stops for a second, it makes the old levels `Unknown`.
- `None` for a channel means "not measured". Do not write silence in its place.
- When channels come or go, call `refresh` once with the new number of them.
- A controller that shows many channels should subscribe to the lists, not to every meter.
- Measuring is your part. `Meters` does not touch audio.

Meters are read-only, and no controller can lock them. The rules in full: [the face's README](https://github.com/Anyway-Audio/anyway-control/blob/main/crates/anyway-control-face/README.md).
