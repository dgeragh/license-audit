# license-audit

[![CI](https://github.com/dgeragh/license-audit/actions/workflows/ci.yml/badge.svg)](https://github.com/dgeragh/license-audit/actions/workflows/ci.yml)
[![PyPI](https://img.shields.io/pypi/v/license-audit)](https://pypi.org/project/license-audit/)
[![Python versions](https://img.shields.io/pypi/pyversions/license-audit)](https://pypi.org/project/license-audit/)
[![License](https://img.shields.io/pypi/l/license-audit)](https://github.com/dgeragh/license-audit/blob/main/LICENSE)

**Analyze dependency licenses for Python projects.**

license-audit tells you what license your project can use, flags incompatible combinations, and generates compliance documents suitable for CI gating.

## Features

- License detection across the full transitive tree, from PEP 639 metadata, the legacy `License` field, trove classifiers, and user overrides.
- Pairwise compatibility checking against the [OSADL compatibility matrix](https://www.osadl.org/Access-to-raw-data.oss-compliance-raw-data-access.0.html) (~120 licenses).
- Outbound license recommendations ranked by permissiveness.
- Compliance reports as Markdown, JSON, or third-party-notices.
- CI exit codes that distinguish policy violations from undetected licenses.
- Reads the licenses straight from your installed environment: provision it however you like (`uv`, Poetry, pip), then point license-audit at it.

## Installation

license-audit audits an environment you've already provisioned, so it doesn't need to be one of your project's dependencies. Run it with [uv](https://docs.astral.sh/uv/) as `uvx license-audit`, with no install step, or install it as a standalone tool:

```bash
uv tool install license-audit   # or: pipx install license-audit
```

## Quickstart

Provision your dependencies first, then run license-audit in the project:

```bash
uv sync
uvx license-audit analyze
```

It audits the project's `.venv`. Point `--target` at another virtualenv to audit that instead:

```bash
uvx license-audit --target path/to/venv analyze
```

```
───────────────────── License Analysis: my-project ─────────────────────
Source: /path/to/my-project/.venv

                         Dependency Licenses
┏━━━━━━━━━━┳━━━━━━━━━┳━━━━━━━━━━━━━━┳━━━━━━━━━━━━┳━━━━━━━━┳━━━━━━━━━━┓
┃ Package  ┃ Version ┃ License      ┃ Category   ┃ Source ┃ Parent   ┃
┡━━━━━━━━━━╇━━━━━━━━━╇━━━━━━━━━━━━━━╇━━━━━━━━━━━━╇━━━━━━━━╇━━━━━━━━━━┩
│ click    │ 8.3.1   │ BSD-3-Clause │ permissive │ pep639 │ (direct) │
│ pydantic │ 2.12.5  │ MIT          │ permissive │ pep639 │ (direct) │
│ rich     │ 14.3.0  │ MIT          │ permissive │ pep639 │ (direct) │
└──────────┴─────────┴──────────────┴────────────┴────────┴──────────┘

Recommended Outbound Licenses (most -> least permissive):
  -> MIT
     Apache-2.0
     BSD-2-Clause
     BSD-3-Clause
     ISC
  ... and 110 more

──────────────────────────────── Summary ───────────────────────────────
  Total dependencies: 3
  Unknown licenses:   0
  Copyleft licenses:  0
  Policy check:       PASSED
```

## Commands

| Command | Purpose |
|---|---|
| `analyze` | Per-package analysis in the terminal, or as JSON with `--format json` |
| `check` | CI policy gate with distinct exit codes |
| `report` | Compliance documents: Markdown, JSON, or third-party notices |
| `recommend` | Outbound license recommendation with guidance |
| `refresh` | Re-download the OSADL compatibility data |

See the [commands reference](https://dgeragh.github.io/license-audit/latest/user-guide/commands/) for details.

## CI quickstart

Add to your pipeline to gate on license policy:

```yaml
jobs:
  license-check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - uses: astral-sh/setup-uv@v7
      - run: uv sync --locked
      - run: uvx license-audit check
```

This audits development tools too; to audit only what you ship, see [production dependencies only](https://dgeragh.github.io/license-audit/latest/user-guide/ci-integration/#production-dependencies-only).

Exit codes:

| Code | Meaning |
|------|---------|
| `0` | All dependencies pass the policy |
| `1` | Policy violation (incompatible licenses, denied licenses, or category exceeded), a required dependency missing from the environment, or the check could not run |
| `2` | Unknown licenses detected and no other violation (when `fail-on-unknown = true`) |

For GitLab, pre-commit, handling unknowns, and the new-dependency workflow, see the [CI integration guide](https://dgeragh.github.io/license-audit/latest/user-guide/ci-integration/).

## Configuration

```toml
[tool.license-audit]
fail-on-unknown = true
policy = "permissive"  # permissive | weak-copyleft | strong-copyleft | network-copyleft
allowed-licenses = ["MIT", "Apache-2.0", "BSD-3-Clause"]
denied-licenses = ["GPL-3.0-only"]
target = ".venv"  # optional; defaults to the project's .venv, else $VIRTUAL_ENV

[tool.license-audit.overrides]
some-internal-package = "MIT"
dual-licensed-pkg = "Apache-2.0 OR MIT"

[tool.license-audit.license-classifications]
"CC-BY-SA-4.0" = "weak-copyleft"  # your judgement for licenses OSADL doesn't cover

[tool.license-audit.ignored-packages]
pandas-stubs = "Stubs only, not redistributed"
```

Full reference: [user guide -> configuration](https://dgeragh.github.io/license-audit/latest/user-guide/configuration/).

## Documentation

Full documentation lives at **https://dgeragh.github.io/license-audit**:

- [Configuration reference](https://dgeragh.github.io/license-audit/latest/user-guide/configuration/)
- [CI integration guide](https://dgeragh.github.io/license-audit/latest/user-guide/ci-integration/)
- [How it works](https://dgeragh.github.io/license-audit/latest/reference/how-it-works/)
- [Comparison with other tools](https://dgeragh.github.io/license-audit/latest/reference/comparison/)
- [Limitations](https://dgeragh.github.io/license-audit/latest/reference/limitations/)

## License

MIT. See [LICENSE](https://github.com/dgeragh/license-audit/blob/main/LICENSE).

This project bundles data from the [OSADL Open Source License Obligations Checklists](https://www.osadl.org/Checklists) project, licensed under CC-BY-4.0. See [THIRD_PARTY_NOTICES.md](https://github.com/dgeragh/license-audit/blob/main/THIRD_PARTY_NOTICES.md) for full attribution.
