# Download the programs

From 0.1.0-beta.13, the three command line programs come ready-made. No Rust needed.

| Program | What it is |
|---|---|
| `anyway-control` | An AES70 controller: reads, changes and watches devices |
| `anyway-nmos-control` | An NMOS controller: lists senders and receivers, connects them |
| `anyway-nmos-registry` | An NMOS registry |

All three are in each archive.

## Linux and macOS

Linux (x86-64 or arm64, glibc 2.35 or later, or Alpine and other musl systems) and macOS on Apple silicon:

```
curl -fsSL https://raw.githubusercontent.com/Anyway-Audio/anyway-control/main/scripts/install.sh | sh
```

Read the script first if you like. It checks the download and puts the programs in `~/.local/bin`.

## Windows

Take the `.zip` for Windows x86-64 from the [release page](https://github.com/Anyway-Audio/anyway-control/releases) and unpack it.

## Not signed

The programs are not signed. Windows SmartScreen may warn, and macOS may refuse to open a program you downloaded by hand. The install script's download does run as it is. The programs were run on Windows on loopback only, not on a real network.

## Check a file

Every release has a `SHA256SUMS` file. Compare your file with it:

```
sha256sum -c --ignore-missing SHA256SUMS
```

On macOS use `shasum -a 256 -c` in place of `sha256sum -c --ignore-missing`, with the line of your file.

A release also carries a GitHub attestation: proof that the file was built from this repository's tag by its release workflow. With the `gh` command:

```
gh attestation verify FILE --repo Anyway-Audio/anyway-control \
  --signer-workflow Anyway-Audio/anyway-control/.github/workflows/release.yml \
  --source-ref refs/tags/v0.1.0-beta.13 --deny-self-hosted-runners
```

The install script does this too when `gh` is there and you are signed in. Every step: [docs/verifying-downloads.md](https://github.com/Anyway-Audio/anyway-control/blob/main/docs/verifying-downloads.md).
