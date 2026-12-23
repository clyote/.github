<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="clyote-logo-dark.svg">
    <img src="clyote-logo-light.svg" alt="Clyote" width="260">
  </picture>
</p>

<p align="center"><strong>Describe the source. Load the data.</strong></p>

Clyote is an open source command-line tool that loads data from APIs, databases and files into storage you own, then transforms and enriches it. You write YAML files; one executable does the rest and exits.

```sh
curl -fsSL https://github.com/clyote/clyote/releases/latest/download/install.sh | sh
```

Or `brew install clyote/tap/clyote`. The [quickstart](https://github.com/clyote/clyote#readme) and the [documentation](https://github.com/clyote/clyote/tree/main/docs) are in the main repository.

| Repository | What it holds |
|---|---|
| [clyote](https://github.com/clyote/clyote) | The command, its documentation and the MCP server |
| [clyote-sources](https://github.com/clyote/clyote-sources) | The published API manifests |
| [homebrew-tap](https://github.com/clyote/homebrew-tap) | The Homebrew formula |

Found a security problem? Report it [in private](https://github.com/clyote/clyote/security/policy).
