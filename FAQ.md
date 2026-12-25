# FAQ

**What is the difference between AES67 and AES70?**
AES67 carries the sound. AES70 controls the device: gain, mute, meters, connections. They work alone or together.

**And OCA, and OCP.1?**
OCA is the name AES70 grew from. OCP.1 is how AES70 travels on the network.

**Can it control Dante devices?**
No. They do not speak AES70.

**Can it control my amplifier?**
If the amplifier speaks AES70, probably. No maker's device has been tried. See [Other makers' AES70 devices](Other-makers-AES70-devices).

**Can I install the `anyway-control` command without Rust?**
Yes, from 0.1.0-beta.13: [Download](Download). It is not signed.

**Is it safe on my network?**
Only on one you trust. As delivered there is no login and no encryption. A program can be built with [secure control](Secure-control). It is new, off by default, and nobody outside has reviewed it.

**Can it run on a small device?**
The cores need no operating system. They build for a Cortex-M4F, and have not been run on one.

**Does it work in a browser?**
Yes. Anyway Route's routing page is an AES70 controller built with it.

**Is it AES70 compliant?**
We do not claim that. See [Standards and departures](Standards-and-departures).

**May I use it in a closed product?**
Under the AGPL you share the source of what you ship. If you cannot, ask for a [commercial exception](https://github.com/Anyway-Audio/anyway-control/blob/main/COMMERCIAL.md).

**Will my code break at the next release?**
It may, until 1.0. Name the exact version. Each break is marked "Breaking" in the CHANGELOG.
