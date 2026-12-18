# Fleet Monitor agent: releases

Signed releases of `fleet-agent`, the agent of the Fleet Monitor iOS app. It runs on macOS, Linux
and Windows as a service of the OS and only makes outbound connections. This repository holds the
releases and the install instructions; the source code is private.

## Install

macOS (14 or later) and Linux:

```sh
curl --proto '=https' --tlsv1.2 -fsSL https://github.com/davidhs-personal-projects/fleet-agent-releases/releases/latest/download/install.sh \
  | sh -s -- --relay wss://relay.example.com
```

Windows 11, in an administrator PowerShell:

```powershell
& ([scriptblock]::Create((irm https://github.com/davidhs-personal-projects/fleet-agent-releases/releases/latest/download/install.ps1))) -Relay wss://relay.example.com
```

Then pair the machine with the iPhone app: see [INSTALL.md](INSTALL.md#pairing). Debian and RPM
packages (`.deb`, `.rpm`) are attached to every release too.

## Verify

Both installers need [cosign](https://docs.sigstore.dev/cosign/system_config/installation/) v3 or
later (`brew install cosign`, `winget install Sigstore.Cosign`). They check every download against
the release's SHA-256 checksums, and the checksums against their cosign signature. The signature is
**keyless**: no signing key exists. It is a short-lived Sigstore certificate for a workflow of
the source repository at that release's tag, recorded in the public Rekor transparency log:
`release.yml` for `checksums.txt` (Linux and Windows, built by CI) and `release-darwin.yml` for
`checksums_darwin.txt` (macOS, built on the maintainer's Mac). To check a download by hand:

```sh
TAG=v1.2.3
cosign verify-blob --bundle checksums.txt.sigstore.json \
  --certificate-identity "https://github.com/davidhs-personal-projects/fleet-monitor/.github/workflows/release.yml@refs/tags/$TAG" \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  --certificate-github-workflow-repository davidhs-personal-projects/fleet-monitor \
  --certificate-github-workflow-ref "refs/tags/$TAG" \
  checksums.txt     # macOS: checksums_darwin.txt, with release-darwin.yml in the identity
sha256sum -c --ignore-missing checksums.txt    # macOS: checksums_darwin.txt with shasum -a 256 -c
```

A release whose Windows program is not Authenticode-signed, or whose macOS program is signed ad
hoc and not notarized, says so in its title. Its installers install it with a warning, because
the cosign signature still shows where it comes from (for macOS: a build on the maintainer's Mac,
not CI); see [INSTALL.md](INSTALL.md) for the flags that
refuse such a build, and for macOS Gatekeeper.

## License

Proprietary: see [LICENSE](LICENSE). Each archive and package carries the third-party notices and
license texts.
