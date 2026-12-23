# In development

**None of this is in a release.** Some of it is written and waiting, some is being written. It may change or be dropped. There are no dates.

- **[Secure control](Secure-control) in the programs.** The library has it. `anyway-control`, the example amplifier, web pages and Anyway Route do not yet. From 0.1.0-beta.12 the library can carry it to a web page too, but no page uses it.
- **Level meters on Anyway Route's page.** The library [has them](Level-meters). The page does not show them yet. They are planned for Anyway Route's next beta.
- **The NMOS controller as a package.** Today [you build it from the source](NMOS-in-your-program#a-controller-for-a-terminal).
- **NMOS status, channel mapping and system settings in Anyway Route.** The library [has them](NMOS-in-your-program#show-how-a-device-is-doing). Anyway Route does not serve them yet.
- **Logins for NMOS** (IS-10).
- **A compliance switch for all of it,** the same one as in the other products. The NMOS controller has it already: `--conformance strict`.

## Planned, not started

- **A check from outside:** a maker's device, and a maker's controller.
- **Signal presence:** signal and silence along the chain, with AES70's sensor classes.
- **Identify a device:** a blink or a tone, to find the box in the rack.
- **The `anyway-control` command as a download.** Today you build it from the repository.
- **1.0,** with a stable API.

What is out now: [CHANGELOG](https://github.com/Anyway-Audio/anyway-control/blob/main/CHANGELOG.md). The short plan for every product: [roadmap](https://anyway.audio/roadmap/).
