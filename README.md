# Elephide releases

Installers for **Elephide**, the JetBrains-style PHP IDE built on Code-OSS (VSCodium).

Download them from the [Releases](https://github.com/CGMDEV91/elephide-releases/releases) page or from the
website, https://elephide-web.cgm-test.workers.dev. The source code is not in this repository.

| Platform | File |
| --- | --- |
| Windows x64 | `ElephideUserSetup-x64-<version>.exe` |
| macOS (Apple silicon / Intel) | `Elephide-darwin-<arch>-<version>.zip` |
| Linux x64 | `elephide_<version>_amd64.deb` or `elephide-linux-x64-<version>.tar.gz` |
| Remote server (WSL / SSH) | `elephide-server-linux-x64-<version>.tar.gz` |

Each release is tagged with its plain version (`1.0.0`, no `v`), so a file is at
`https://github.com/CGMDEV91/elephide-releases/releases/download/<version>/<file>`. The website uses
`https://github.com/CGMDEV91/elephide-releases/releases/download` as `RELEASES_BASE_URL`.

## License

Elephide is commercial software: a 7-day trial, then a lifetime license. It is built from VSCodium and Code-OSS
(MIT License) and installs extensions from Open VSX; third-party notices ship inside each installer.

The installers are not code-signed yet: Windows SmartScreen and macOS Gatekeeper may warn on first launch.
