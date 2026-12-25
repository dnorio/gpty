# dnorio/gpty

Maintainer fork of **[jerlendds/gpty](https://github.com/jerlendds/gpty)** — unofficial ChatGPT.com terminal client (MIT).

| Repository | Role |
|------------|------|
| **dnorio/gpty** | Python package `gpty` (sync with `upstream` remote) |
| **[dnorio/gpt-cli](https://github.com/dnorio/gpt-cli)** | `gpt` command, UX patches, Herdr, CDP sync |

**Install gpty:** [upstream releases](https://github.com/jerlendds/gpty/releases) and `uv tool install gpty`, or build from this tree.

**Credentials** stay in `~/.chatgpt/creds.json` on your machine — never commit them.

Upstream owns core protocol and solver code; report bugs that reproduce on vanilla jerlendds/gpty there first when possible.