# Other makers' AES70 devices

AES70 is a standard, so any AES70 controller should be able to control any AES70 device. **We have not yet tried a device or a controller from a maker.** Here is how to try, safely.

## Look at a device

Reading is safe. These commands change nothing:

```
anyway-control browse
anyway-control info 192.0.2.20:65000
anyway-control tree 192.0.2.20:65000
anyway-control get 192.0.2.20:65000 "Ch 1/Gain"
anyway-control watch 192.0.2.20:65000 --timeout 30
```

`browse` lists devices that announce themselves. If yours is not there, find its address and AES70 port in its manual. 65000 is common.

**`set` and `call` change the device.** Use them only on a device that is yours, with nothing loud connected.

## What the tree tells you

- A role path such as `Ch 1/Gain` names an object. Objects differ from maker to maker.
- `+` after a class name marks the maker's own class. You see it as the nearest standard class. Its own extras are not readable by name.
- `(no role)` means the maker left the role empty. Use the number: `#4097`.

## What will not work

| The device needs | Here |
|---|---|
| TLS, or a login | Not built. The connection fails |
| Control over UDP | Not built. TCP and WebSocket only |
| A maker's own protocol | Not AES70. It will not answer |

## Your own device, another maker's controller

Point the controller at your device's address and port. If it cannot find something, start with [Troubleshooting](Troubleshooting). A device made with these crates announces itself only if your program asks: see [Serve a device](Serve-a-device#announce-it).

## Tell us

Send what `info` and `tree` print, the maker, the model and the firmware, and what a change did: [an issue](https://github.com/Anyway-Audio/anyway-control/issues). Remove serial numbers and addresses first.

For the audio side: [Dante and other AES67 devices](https://github.com/Anyway-Audio/anyway-stream/wiki/Dante-and-other-AES67-devices).
