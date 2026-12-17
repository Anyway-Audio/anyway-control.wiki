# Contributing and help wanted

## Contributing

Read [CONTRIBUTING.md](https://github.com/TheChaseFiore/primo-mobile/blob/main/CONTRIBUTING.md) first. It covers the licence (AGPL-3.0-or-later from the release after 0.1.0-alpha.6; MPL 2.0 before), the contributor licence agreement ([CLA.md](https://github.com/TheChaseFiore/primo-mobile/blob/main/CLA.md), signed once by adding your GitHub login to `CLA-SIGNATURES`), signing your commits off, not copying code from other AES70 implementations or text from the standard, and the check to run before a pull request:

```
scripts/check.sh
```

The model file the generator needs is not committed. CONTRIBUTING says where to put it and where to get it.

## Help wanted

Primo Mobile has no separate help-wanted document. The README's "What exists today" and the crate READMEs' "What is not there" sections list what is missing. The README's sponsoring section says the project wants hardware to test against: AES70 devices, and AES67 devices, from more makers than the few on the maintainer's bench.

Reports that would help most, from the README's own limits:

- A real AES70 device, or another controller, tried against the crates, working or not.
- A check against the text of the standard, or the AES70 compliance tool.
- Browsers other than headless Firefox, and a phone, for the control page.
- Discovery on a real network with other responders.

Open an issue and say what you ran.

## Security

Report a vulnerability privately, as [SECURITY.md](https://github.com/TheChaseFiore/primo-mobile/blob/main/SECURITY.md) says. Do not open a public issue.

Draws on: [CONTRIBUTING.md](https://github.com/TheChaseFiore/primo-mobile/blob/main/CONTRIBUTING.md), [SECURITY.md](https://github.com/TheChaseFiore/primo-mobile/blob/main/SECURITY.md), [README.md](https://github.com/TheChaseFiore/primo-mobile/blob/main/README.md).
