# monofoundry Code Block Renderer Plugin

Code block renderer in [monofoundry](https://github.com/monoai-labs/mono-foundry).

## Features

- Rendering of mermaid diagrams in ASCII/UTF8 via either [mmaid](https://github.com/aaronsb/mmaid-go) or [mmdflux](https://github.com/kevinswiber/mmdflux).

## Installation

```bash
monofoundry plugin install github:monoai-co/monofoundry-code-block-renderer-plugin
```

## Platform Support

| Platform | Arch  | Status                     |
| -------- | ----- | -------------------------- |
| macOS    | arm64 | ✅ Supported               |
| macOS    | x64   | ✅ Supported               |
| Linux    | x64   | ✅ Supported               |
| Linux    | arm64 | ✅ Supported               |
| Windows  | x64   | ✅ Supported (Windows 10+) |
| Windows  | arm64 | ❌ Not supported           |

## Configuration

Use `monofoundry plugin config <id> <key> <value>` to set config values.

| Setting    | Values                               | Behaviour                                                                                         |
| ---------- | ------------------------------------ | ------------------------------------------------------------------------------------------------- |
| `renderer` | `mmaid` (default), `mmdflux`         | Selects one verified backend.                                                                     |
| `charset`  | `auto` (default), `ascii`, `unicode` | `auto` uses the terminal capability reported by Foundry.                                          |
| `color`    | `auto` (default), `never`, `always`  | `auto` uses the terminal capability reported by Foundry.                                          |
| `theme`    | string                               | Supported `mmaid` themes are passed through; unsupported/backend-inapplicable values are ignored. |

Only these keys are accepted. Invalid configuration disables rendering safely.

Restart any running monofoundry sessions after changing config for it to take effect.
