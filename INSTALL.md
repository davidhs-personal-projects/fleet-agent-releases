# Installing the Fleet Monitor agent

`fleet-agent` runs on macOS, Linux and Windows as a service of the OS and only makes outbound
connections. One command installs it; pairing with the iPhone app comes after.

The releases live in this public repository, `davidhs-personal-projects/fleet-agent-releases`;
the source repository stays private. Another download base: `FLEET_AGENT_BASE_URL`,
`--base-url` or `-BaseUrl`; local files: `--archive`/`-Archive` with `--checksums`/`-Checksums`.
`GITHUB_TOKEN`, when set, is sent only to `github.com` and `api.github.com`.

Only the installers attached to a release (`…/latest/download/install.sh` and `install.ps1`) are
supported: the release writes its tag and its signers into them (Apple Team ID, Authenticode
signer), and they install that release unless `--version`/`-Version` names another. The copies in
the source repository have neither and print a loud warning; so does `FLEET_AGENT_ALLOW_UNSIGNED=1`.

Every release's checksums are signed with **cosign, keyless**: no key exists. A
workflow of the source repository signs them with its own GitHub identity, through Sigstore (a
short-lived Fulcio certificate, logged in the public Rekor log), and the installers accept only a
certificate for that workflow at the release's tag, from the issuer
`https://token.actions.githubusercontent.com`:

| Checksums | Built by | Identity |
| -- | -- | -- |
| `checksums.txt` (Linux, Windows) | CI, from the tag | `https://github.com/davidhs-personal-projects/fleet-monitor/.github/workflows/release.yml@refs/tags/<tag>` |
| `checksums_darwin.txt` (macOS) | the maintainer's Mac | `…/.github/workflows/release-darwin.yml@refs/tags/<tag>` |

The macOS identity says less: the archives the maintainer built on the Mac and named for that tag,
not a build by CI. Both installers need
[cosign](https://docs.sigstore.dev/cosign/system_config/installation/) v3 or later
(`brew install cosign`, `winget install Sigstore.Cosign`, or the binary from its releases); without
it they refuse, unless `FLEET_AGENT_ALLOW_UNSIGNED=1` (`-AllowUnsigned`) accepts that knowingly.

### Releases without Authenticode or Developer ID

Until the code-signing certificates exist, a release can ship Windows without
Authenticode and macOS signed ad hoc (not notarized). Such a release says so in its title and notes,
and the installers attached to it know it: they install with a loud warning, because the cosign
signature above still proves that the files come from the release workflow of the source
repository (for macOS: the Mac build the maintainer named, above). To refuse such a build instead: `FLEET_AGENT_REQUIRE_CODESIGN=1` (macOS) or
`-RequireSignature` (Windows). Once a release pins a signer, its installers refuse anything else.

macOS Gatekeeper: `install.sh` downloads with `curl`, which sets no quarantine flag, so the ad hoc
binary runs as a service without a prompt. A tarball downloaded with a browser carries the flag and
Gatekeeper blocks it: install it with `install.sh --archive … --checksums …`, which verifies it,
or remove the flag from that one file after checking it (`xattr -d com.apple.quarantine fleet-agent`).
Never turn Gatekeeper off (`spctl`). Privacy grants (Full Disk Access) given to an ad hoc binary
follow its exact build, so they must be given again after each update.

## macOS (14 or later) and Linux

```sh
curl --proto '=https' --tlsv1.2 -fsSL https://github.com/davidhs-personal-projects/fleet-agent-releases/releases/latest/download/install.sh \
  | sh -s -- --relay wss://relay.example.com
```

The script detects the OS and CPU, downloads `fleet-agent_<os>_<arch>.tar.gz`, checks it against
`checksums.txt` (Linux) or `checksums_darwin.txt` (macOS), and the checksums against their keyless
cosign signature for the release's tag (above): a release without a signature, or a machine without
`cosign`, is refused (install cosign, or set `FLEET_AGENT_ALLOW_UNSIGNED=1` to accept that
knowingly). On macOS the binary must be signed by the release's Developer ID team when the release
pins one, and otherwise carry a valid ad hoc signature. The download is verified and unpacked in a directory only root can
write, and the whole script runs from a function called on its last line, so a download cut short
does nothing. It installs `/usr/local/bin/fleet-agent`, the license texts in
`/usr/local/share/doc/fleet-agent`, and runs `fleet-agent service install`. Options: `--system`,
`--version vX.Y.Z`, `--no-service`, `--pair` (runs the pairing at the end, from the terminal).

What `service install` sets up:

| OS | Service | Runs as | Config | State (identity) | Logs |
| -- | -- | -- | -- | -- | -- |
| macOS (default) | LaunchAgent `~/Library/LaunchAgents/com.davidhsutton.fleet-agent.plist` | you | `~/Library/Application Support/fleet-agent/config.toml` | `…/fleet-agent/state` | `~/Library/Logs/fleet-agent.log` |
| macOS `--system` | LaunchDaemon `/Library/LaunchDaemons/com.davidhsutton.fleet-agent.plist` | root | `/Library/Application Support/fleet-agent/config.toml` | `…/fleet-agent/state` | `/Library/Logs/fleet-agent.log` |
| Linux (systemd) | `/etc/systemd/system/fleet-agent.service` | user `fleet-agent` (root with `--system`) | `/etc/fleet-agent/config.toml` | `/var/lib/fleet-agent` | `journalctl -u fleet-agent` |
| Linux (OpenRC) | `/etc/init.d/fleet-agent` | user `fleet-agent` | `/etc/fleet-agent/config.toml` | `/var/lib/fleet-agent` | `/var/log/fleet-agent.log` |
| Windows | service `FleetAgent` | LocalSystem | `C:\ProgramData\FleetAgent\config.toml` | `C:\ProgramData\FleetAgent\state` | `C:\ProgramData\FleetAgent\logs\fleet-agent.log` |

A service that runs as root (macOS `--system`, Linux `--system`) reads the git state and the tmux
sessions of other users' AI agents by running git and tmux as each repository's or session's owner,
never as root, and only in repositories that user alone owns. The default Linux unit
(user `fleet-agent`) shows no git state for other users' repositories. On macOS a
LaunchDaemon also needs Full Disk Access for repositories in `~/Desktop` or `~/Documents`.

The service restarts the agent whenever it exits and starts it at boot (macOS LaunchAgent: at
login). `fleet-agent service status` says whether it runs; `fleet-agent service uninstall` (or
`fleet-agent uninstall`) removes the service and keeps the config and the identity, so a reinstall
is the same machine for every paired phone. `--dry-run` prints every file and command first.

### Debian, Ubuntu, Fedora, RHEL: packages

```sh
sudo apt install ./fleet-agent_<version>_amd64.deb      # or: sudo dnf install ./fleet-agent-<version>.x86_64.rpm
```

The package installs `/usr/bin/fleet-agent`, the same unit in `/usr/lib/systemd/system`, creates
the user `fleet-agent`, and enables and starts the service. Removing it stops the service and keeps
`/etc/fleet-agent` and `/var/lib/fleet-agent`. The package owns that service: `fleet-agent service
status` reports it, and `service install`/`uninstall` refuse and point to the config, `systemctl
restart fleet-agent` and the package manager.

### Disk health on Linux

The unit adds no capability. To turn on disk health, set
`[sensors] smartctl = true` and add `AmbientCapabilities=CAP_SYS_RAWIO CAP_SYS_ADMIN CAP_DAC_READ_SEARCH`
with `sudo systemctl edit fleet-agent`; the unit has no `PrivateDevices`, `DevicePolicy` or
`CapabilityBoundingSet` that would cancel it.

## Windows 11 (administrator PowerShell)

```powershell
& ([scriptblock]::Create((irm https://github.com/davidhs-personal-projects/fleet-agent-releases/releases/latest/download/install.ps1))) -Relay wss://relay.example.com
```

It downloads `fleet-agent_windows_<arch>.zip` into `%ProgramFiles%\FleetAgent` (owner
Administrators, only SYSTEM and Administrators can write), checks it against `checksums.txt`, the
checksums against their keyless cosign signature (above; `cosign.exe` must be on the PATH) and the
program's Authenticode signature, which must come from the release's signer when the release pins
one (`-RequireSignature` refuses an unsigned build even without one),
installs it there (added to the machine PATH, keeping its `REG_EXPAND_SZ` type) and runs
`fleet-agent service install`.
The service runs as LocalSystem, not LocalService (the local commands could not reach a
LocalService agent).

## Pairing

The agent needs `relay_url` in its config (`--relay` writes it on a fresh install). Then, in a
terminal, compare the code with the one the phone shows:

| Where | Command |
| -- | -- |
| macOS (LaunchAgent) | `fleet-agent pair` |
| macOS LaunchDaemon, Linux `--system` | `sudo fleet-agent pair` |
| Linux (default) | `sudo -u fleet-agent /usr/local/bin/fleet-agent pair` (`/usr/bin/…` from a package; plain `sudo` does not reach the agent) |
| Windows | `fleet-agent pair` in an administrator console |

## Verifying a download by hand

```sh
TAG=v1.2.3
sha256sum -c --ignore-missing checksums.txt         # macOS: shasum -a 256 -c checksums_darwin.txt
cosign verify-blob --bundle checksums.txt.sigstore.json \
  --certificate-identity "https://github.com/davidhs-personal-projects/fleet-monitor/.github/workflows/release.yml@refs/tags/$TAG" \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  --certificate-github-workflow-repository davidhs-personal-projects/fleet-monitor \
  --certificate-github-workflow-ref "refs/tags/$TAG" \
  checksums.txt                     # macOS: checksums_darwin.txt with release-darwin.yml in the identity
codesign -dv --verbose=4 fleet-agent                 # macOS: flags=0x10000(runtime), Developer ID or adhoc
```

The bundle holds the certificate and the Rekor inclusion proof, so the check needs no Rekor lookup.
cosign does fetch Sigstore's trust root (TUF) the first time and caches it. Offline, pass a
`trusted_root.json` taken from a connected machine (`~/.sigstore/root/…/targets/trusted_root.json`
after one verification): `cosign verify-blob --trusted-root trusted_root.json …`, or
`install.sh --trusted-root FILE` / `install.ps1 -TrustedRoot FILE`.

Every archive and package carries `LICENSE` (proprietary), `THIRD_PARTY_NOTICES.md` and
`licenses/`: the texts of the code taken from Beszel, macmon and Stats, and of every Go module
linked into the binary, Go itself included (`licenses/modules/README.md` lists them).

