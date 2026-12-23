# Compatibility

**Who tested:** every result is our own. Nobody else has sent a report yet. When one comes, it will be marked "reported".

| What | Status | Seen |
|---|---|---|
| AES70py controlling our device | Tested | In every automatic test run |
| Our controller reading the public AES70 test devices | Tested | Read only |
| Our controller and an Anyway Route engine | Tested | Inside one computer |
| A maker's AES70 device | No | |
| A maker's AES70 controller | No | |
| Finding devices, beside Avahi on Linux | Tested | Once, by cable |
| Finding devices, on a Mac, on Wi-Fi | No | |
| The example web page in Firefox | Partly | Seen, not used by a person |
| The example web page in Chrome, Safari, on a phone | No | |
| Eight hours without a break | Tested | Inside one computer, on an earlier version |
| Linux, macOS | Tested | In every automatic test run |
| Windows | Partly | The tests run there automatically. Never used with a real device |
| [Secure control](Secure-control) | Partly | In automatic tests. No review by anyone outside |
| [Level meters](Level-meters) | Partly | In automatic tests, and the example on that page. Not with another maker's controller |
| The NMOS registry | Partly | The AMWA test tool's registry tests (IS-04-02), v1.0 to v1.3: 268 pass, none fails |
| NMOS status monitoring (IS-12, BCP-008) | Partly | The AMWA test tool against our example device: 118 pass, none fails, 19 could not be tested. Not with another maker's controller |
| NMOS channel mapping (IS-08), system settings (IS-09) | Partly | Inside one computer |
| Connecting other makers' NMOS devices | Partly | [The controller](NMOS-in-your-program#a-controller-for-a-terminal), with our own engines and made-up devices. Never with another maker's device |
| A microcontroller | No | It builds for a Cortex-M4F. It has not run on one |

What we would like to hear about: [Help wanted](Contributing-and-help-wanted). Every product in short: [anyway.audio/compatibility](https://anyway.audio/compatibility/).
