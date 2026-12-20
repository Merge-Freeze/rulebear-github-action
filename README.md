# Rulebear GitHub Action

Checks a pull request's changed files against your project's rules, then runs the rule
tests.

Full documentation: <DOCS_URL> (placeholder: the hosted docs address is not chosen yet).

## Use it

1. Create an API key in your Rulebear account and store it as a repository secret named
   `RULEBEAR_TOKEN`.
2. Add a workflow:

```yaml
on:
  pull_request:
    types: [opened, synchronize, reopened, labeled, unlabeled]

jobs:
  rulebear:
    if: >-
      (github.event.action != 'labeled' && github.event.action != 'unlabeled')
      || github.event.label.name == 'codeguard-allow-judge-errors'
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
        with:
          fetch-depth: 0
      - uses: Merge-Freeze/rulebear-github-action@v0
        with:
          token: ${{ secrets.RULEBEAR_TOKEN }}
```

The checkout needs `fetch-depth: 0` so the Action can compare against the base branch.
Judge settings and provider credentials are covered in the hosted docs.

## Inputs

| Input | Default | What it does |
|---|---|---|
| `token` | required | Rulebear API key, passed to the CLI as `RULEBEAR_TOKEN`. |
| `service-url` | placeholder | Address of the Rulebear service, passed as `RULEBEAR_SERVICE_URL`. |
| `base` | `origin/<base branch>` | Ref the changes are compared against. |
| `logfire-token` | none | Logfire write token. When set, each run sends a trace. |
| `eval` | `false` | Also run the judge rule evals. |
| `dry-run` | `false` | Run the pattern rules and list the judge calls without calling a model. |
| `enable-cache` | `auto` | Passed to `setup-uv`. |

## Merge despite a judge error

Adding the `codeguard-allow-judge-errors` label to a pull request turns judge calls that
couldn't complete into warnings, and the workflow above re-runs when the label changes.

## Versions

The Action follows SemVer, starting at 0.1.0.
