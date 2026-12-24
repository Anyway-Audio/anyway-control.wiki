# Standards and departures

What Anyway Control implements, and where it departs. **Nobody has certified it, and we do not claim that it meets every clause.** We publish no result from the OCA compliance tool. Numbers are clause numbers.

| Standard | In short |
|---|---|
| AES70-1-2024, AES70-2-2024 | Implements the class model. All classes are there as types. Ready-made objects exist for the common ones |
| AES70-3-2024 (OCP.1) | Implements it over TCP and WebSocket, with the departures below |
| AES70, 2018 editions | Not a target. Older controllers can mostly read a device |
| AMWA IS-04 v1.3, IS-05 v1.1 and v1.2 | Implements the node's side, for audio over RTP. See [NMOS in your program](NMOS-in-your-program) |
| Finding an NMOS registry (IS-04, Discovery) | Implements it, through the DNS server and by multicast, with one departure: a registry that the DNS server names comes first, whatever the priorities. `--conformance strict` undoes that. [The statement](https://github.com/Anyway-Audio/anyway-control/blob/v0.1.0-beta.12/docs/conformance/nmos.md), for this one part: 4 yes, 1 partly, 1 no |
| AMWA IS-08, IS-09, IS-12 with BCP-008 | Implements them in the library, from 0.1.0-beta.11. Anyway Route serves IS-08 and IS-12 from 0.1.0-beta.6 |

The code came first from the class model and from public implementations. The text of the 2024 standard was read against it afterwards, and the gaps found were fixed in 0.1.0-beta.3 and later.

## Departures and gaps

| Point | Anyway Control |
|---|---|
| AES70's own secure sessions | Not built. [Secure control](Secure-control) is our own, and off by default |
| OCP.1 over UDP | Not built. UDP carries Lightweight notifications only (8.4.3.1.3) |
| Protocol version in a message | Any but zero is accepted |
| Unknown extra parameters | Skipped, not refused |
| An array with no stated size | Written last in a message only. The standard gives no way to know its length |
| Organisation in our own class IDs | `00 00 00`, undefined authority (AES70-1-2024 6.2.2.5.4) |
| Listening ports (8.4.3.1.1, 8.4.3.4.1) | Kept to the standard's range. A listener marked private may use another, and is not announced |
| `GetMembersRecursive` from a 2018 controller | Answers in the 2024 form |
| Classes with no ready-made object | Answer NotImplemented until you write them |

In a device built with `anyway-control-face`, such as Anyway Route, the managers and the root block cannot be locked.

## Rules of our own

Where the standard leaves a point open, each crate chooses, and lists the choice under "Provisional rules" in its README. Those may change before 1.0.

Audio and clock standards: [Anyway Stream](https://github.com/Anyway-Audio/anyway-stream/wiki/Standards-and-departures).
