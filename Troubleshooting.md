# Troubleshooting

| Symptom | Cause, and what to do |
|---|---|
| `needs :port, or use --instance NAME` | Give the port: `192.0.2.10:65000`. To look a device up by name, add `--instance` |
| Exit code 2 | It could not connect, or lost the connection. Is the device on? Is the port right? Try `--timeout 15` |
| Exit code 1 | The device refused, or no object has that path. Use `tree` to see the paths |
| "matches more than one" object | Use the object's number, such as `#4097` |
| `browse` finds nothing | The device must announce itself. Open UDP 5353. Both must be on one network. Or use the address |
| Another computer cannot connect | By default a device answers only its own subnet. See [Who may connect](Serve-a-device#who-may-connect) |
| A device refuses to start on a port | AES70 allows 49152 to 65535 only |
| WebSocket answers 403 | Use the device's private address or its `.local` name. A public name, or a page from another site, is refused |
| A program with many connections is refused | One address may hold 4 sessions, from 0.1.0-beta.8. Raise `Limits::max_sessions_per_address` in the device if controllers share an address |
| NMOS answers 403, 400 or 415 | From 0.1.0-beta.8 a change needs a known `Host`, an allowed `Origin`, and `Content-Type: application/json`. From 0.1.0-beta.12 its body must have the exact form of the standard: a mode given as an object gets 400 |
| The NMOS registry goes on answering 503 after it was full of connections | A fault of 0.1.0-beta.11 and older: the first new one was refused. Update the registry |
| The NMOS registry answers 503, or 413 | It is full, or one resource is too large. [How much it holds](NMOS-in-your-program#try-the-registry) |
| WebSocket answers 503 | The device is busy |
| WebSocket closes with 1008 | Too many pings or empty messages. Ten a second is fine |
| A controller is dropped though it kept in touch | A fault of 0.1.0-beta.10 and older, when the device is flooded. Update the device |
| WebSocket answers 404 | Wrong path |
| `wss://` fails | There is no TLS |
| The example page shows only help | Build it first: [From a web page](Control-it-from-the-web-page) |
| The example page is read-only on a phone | It is made that way |
| `Locked` | Another controller holds a lock. It ends when that controller leaves, or is silent for 5 minutes. `watch` prints `# locked by another controller` and `# lock ended` |
| `PermissionDenied` | This session may only read |
| `NotImplemented` | The device does not have that function |
| cargo picks an old version, or none | Name it: `@=0.1.0-beta.13`. All Anyway Control crates must have one version |

## Still stuck

Open [an issue](https://github.com/Anyway-Audio/anyway-control/issues) with the command, what it printed, and the version. Replace private names and addresses first. Report security problems privately: [SECURITY.md](https://github.com/Anyway-Audio/anyway-control/blob/main/SECURITY.md).

Trouble with an Anyway Route computer: [its page](https://github.com/Anyway-Audio/anyway-route/wiki/Troubleshooting). With the network: [Firewalls and switches](https://github.com/Anyway-Audio/anyway-stream/wiki/Firewalls-and-switches).
