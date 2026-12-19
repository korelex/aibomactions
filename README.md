# Korelex AI-BOM

This GitHub Action finds the AI in your repository and flags the risks. It lists the AI models, AI packages, MCP
servers, hardcoded AI keys and model files, and saves the list as an AI bill of materials in the CycloneDX format.

The scan runs on GitHub's runner. It reads your code and never runs it.

## Use it

```yaml
name: AI check
on:
  push:
    branches: [main]
  pull_request:

permissions:
  contents: read
  actions: read           # needed for private repositories
  security-events: write  # shows risks on the lines of a pull request

jobs:
  ai-check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          persist-credentials: false
      - uses: korelex/aibomactions@v0.6.2
        with:
          fail-on: ""  # only report. Use "high" to fail the check on a high risk
```

If you use KorelexOne, copy the check file from your project's setup page instead. It also sends the result to KorelexOne.

## Settings

| Setting | What it does | Default |
|---|---|---|
| `path` | The folder to scan | `.` |
| `fail-on` | Fails the check on a risk at this level or worse: `info`, `low`, `medium` or `high`. Empty never fails | `high` |
| `output` | Where the results are written | `aibom-out` |
| `upload-sarif` | Shows the risks in GitHub code scanning | `true` |
| `upload-artifact` | Keeps the results with the run | `true` |
| `artifact-name` | The name of the saved results | `aibom` |
| `max-seconds` | Stops reading files after this many seconds | `600` |
| `python-version` | The Python that runs the scan | `3.12` |

On a private repository, GitHub shows risks on pull request lines only if you have its paid code scanning. Without it,
the results are still in the run's summary.

## Install on a computer

You need Python 3.9 or newer.

```
python -m pip install "aibom @ https://github.com/korelex/aibomactions/releases/download/v0.6.2/aibom-0.6.2-py3-none-any.whl#sha256=eff7a944e610b33b84fddd57f3811a5b66e6e05512db97b70859d69141301344"
python -m aibom_engine scan .
```

## The `report` folder

KorelexOne's check file uses this step to send results to KorelexOne. It sends names, versions and file places, and
never code, comments, keys or passwords. You don't need it without KorelexOne.

## License

Apache 2.0. See [LICENSE](LICENSE) and [NOTICE](NOTICE).
