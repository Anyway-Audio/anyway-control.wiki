# Concepts

A plain-language glossary for someone new to AES70 and to audio over IP.

**AES70.** A standard from the Audio Engineering Society for controlling and monitoring networked audio devices. It says how a program (a controller) can ask a device what it has and change it. It does not carry audio. Audio is carried by something else, such as AES67.

**OCA.** The Open Control Architecture, the name AES70 grew from. The OCA Alliance publishes the AES70 class model. You will see both names: "AES70" and "OCA".

**OCP.1.** The wire protocol AES70 uses between a controller and a device. In Anyway Control it runs over TCP, or over a WebSocket, or over any byte stream you supply.

**Device.** The thing being controlled: an amplifier, a mixer, an endpoint. It holds a tree of objects.

**Controller.** The program that controls a device: a phone app, a web page, a script, `anyway-control`.

**Object.** One part of a device that has properties and methods. A gain control is an object. So is a mute, and so is a level meter.

**Class.** The type of an object. The AES70 model gives each class a name and an ID. `OcaGain` is a gain. `OcaMute` is a mute. `OcaLevelSensor` is a meter. `OcaBlock` holds other objects. `OcaDeviceManager` holds the device's name and state. `OcaSubscriptionManager` handles subscriptions.

**Object number (ONo).** The number that names one object in one device, for example #4097. A device decides them. Do not rely on them across devices.

**Role.** An object's short name inside its block, such as "Gain" or "Ch 1". A role path joins roles with a slash: "Ch 1/Gain". Roles are friendlier than numbers, and controllers should prefer them.

**Block.** An object that holds other objects, so a device is a tree. The root block holds the rest.

**Property.** A value an object holds, such as a gain's level or a mute's state. Many have a getter and a setter. Some have limits (a gain's minimum and maximum).

**Method.** An action you can call on an object, such as `GetGain` or `SetGain`.

**Subscription and notification.** A controller can subscribe to an event, such as a property changing. The device then tells the controller when it happens, so the controller does not have to ask again and again. This is how a meter moves live.

**Session.** One controller's connection to a device, with its subscriptions, keep-alive and locks. A device holds a limited table of them.

**Keep-alive.** A message that shows a connection is still alive. If a controller stops, the device lets its session go.

**Lock.** A controller can lock an object so that others cannot change it.

**Mirror.** A live local copy of a device's object tree and watched values, kept up to date by notifications. The controller crate has one. It reconnects by itself.

**DNS-SD (mDNS).** A way for devices to announce themselves by name on a local network, and for controllers to find them. `anyway-control browse` uses it.

**WebSocket.** A way for a web page to open a two-way connection to a device. It carries OCP.1 to the device's web listener.

**WebAssembly (wasm).** A way to run Rust in a browser. `anyway-control-web` is a controller that runs this way.

**Provisional.** A word in the READMEs for a rule that rests on a thin source and still needs checking against the standard.

**AES67.** A different standard, for the audio itself. See the [Anyway Stream wiki](https://github.com/Anyway-Audio/anyway-stream/wiki) and [How the three fit together](How-the-three-fit-together).

Draws on: [README.md](https://github.com/Anyway-Audio/anyway-control/blob/main/README.md), [tools/anyway-control-cli/README.md](https://github.com/Anyway-Audio/anyway-control/blob/main/tools/anyway-control-cli/README.md), [crates/anyway-control-client/README.md](https://github.com/Anyway-Audio/anyway-control/blob/main/crates/anyway-control-client/README.md). The definitions are plain wording, not quotations from the standard.
