# Troubleshooting and FAQ

Anyway Control has no separate troubleshooting document. This page collects what the READMEs say about errors. If your problem is not here, open an issue.

## anyway-control says "needs :port"

A bare address or host name, such as `192.0.2.10` or `amp.local`, is a usage error (exit 64). Give a port (`192.0.2.10:65000`). To look a device up by name, use `--instance NAME`.

## anyway-control exits with 2

Exit 2 means it could not connect, lost the connection, or timed out. It also means a device name was not found (the names seen are listed), or several hosts claimed the same name (each is listed; give one of them instead).

- Is the device running, and is the port right? AES70 devices often use 65000.
- A connection may be refused by the device's peer filter. See the next item.
- Use `--timeout` to wait longer.

## The device refuses a connection from another machine

A device server by default accepts only this machine and peers on the same subnet as the address they connected to. A peer across a router or a VPN is refused. The server's builder can use `PeerFilter::Any`, or an explicit list of prefixes. Refusals are counted and reported on standard error, at most one line every 10 seconds.

## A WebSocket connection is refused (403, 503, 404)

- **403:** the device checks the `Host` you sent. Use the device's private or loopback address, a `.local` name, or a name its owner has listed. A public name is refused even if it resolves to the device.
- **503:** the device is busy.
- **404:** wrong path.
- `wss://` is not supported. There is no TLS.

## The web page does not load, or shows an error

- Build it first: `scripts/web-page.sh`. Without `--page`, the example serves only a help page.
- Open the page by the same address you gave `--web`. The listener accepts a page only when it was loaded from the same listener (the `Origin` must match the `Host`).
- If the browser console shows an error naming the Content-Security-Policy, report it: that is the one the project wants to hear about.
- On a phone, the page is view-only by design.

## "anyway-control browse" finds nothing

- The device must be started with `--announce`. Without it, the example does not announce itself.
- Discovery has been run on loopback and against a simulated engine only. It has not been tried with other responders such as Bonjour or Avahi, or on several interfaces. IPv6 is not supported.
- `--no-mdns` and the variable `ANYWAY_CONTROL_NO_MDNS` turn multicast DNS off.
- Use an address and port instead: `anyway-control info 192.0.2.10:65000`.

## A property or object is not found

Roles are matched exactly, or in any case when only one member matches. A path where a segment matches several objects fails (exit 1) and names their object numbers. Use `anyway-control tree` to see roles and object numbers, and use the number (`#4097`) if you need to.

## Is it safe on my network?

Only on a trusted one. There is no login, no TLS and no secure sessions. Anyone on the network can control a device built on these crates with any AES70 controller. The first steps of secure control (who may connect, and read-only sessions) exist; logins, pairing and encryption do not. See [Trust and security](https://github.com/Anyway-Audio/anyway-control/blob/main/docs/trust-and-security.md).

## Is it AES70 compliant?

Not claimed. Nothing has been checked against the text of the standard, a real device, or the AES70 compliance tool.

## How do I report a security problem?

Privately, as [SECURITY.md](https://github.com/Anyway-Audio/anyway-control/blob/main/SECURITY.md) says. Not in a public issue.

Draws on: [tools/anyway-control-cli/README.md](https://github.com/Anyway-Audio/anyway-control/blob/main/tools/anyway-control-cli/README.md), [crates/anyway-control-net/README.md](https://github.com/Anyway-Audio/anyway-control/blob/main/crates/anyway-control-net/README.md), [crates/anyway-control-net/examples/virtual-amp-page/README.md](https://github.com/Anyway-Audio/anyway-control/blob/main/crates/anyway-control-net/examples/virtual-amp-page/README.md), [docs/trust-and-security.md](https://github.com/Anyway-Audio/anyway-control/blob/main/docs/trust-and-security.md), [SECURITY.md](https://github.com/Anyway-Audio/anyway-control/blob/main/SECURITY.md).
