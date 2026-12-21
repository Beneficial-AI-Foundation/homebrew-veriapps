# VeriApps Homebrew tap

Command-line tools from [VeriApps](https://veriapps.org), the catalogue of apps written in Lean whose
claims are checked by [VeriLib](https://verilib.org).

```sh
brew install beneficial-ai-foundation/veriapps/<name>
```

| Formula | Programs | VeriApps page |
|---|---|---|
| `leantls` | `tlsget`, `lbrowse` | https://veriapps.org/apps/leantls/ |
| `leanzip` (also `lean-zip`) | `leanzip` | https://veriapps.org/apps/lean-zip/ |
| `leangrep` | `leangrep` | https://veriapps.org/apps/leangrep/ |
| `lean-webp` | `webp-verify` | https://veriapps.org/apps/lean-webp/ |

Supported: macOS on Apple silicon and Linux on x86_64.

Each formula downloads the exact release archive that VeriLib certified, from verilib.org, and checks
its SHA-256. Nothing is rebuilt here. On macOS the programs are the same signed and notarized binaries
as in the .dmg download.

Formulae are generated from the certified releases; please do not edit them by hand.
