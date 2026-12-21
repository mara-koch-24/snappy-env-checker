# snappy-env-checker

> Lightweight Python CLI utility (678394) for env checker with clean stdout formatting.

## Installation

```bash
git clone https://github.com/mara-koch-24/snappy-env-checker.git
cd snappy-env-checker
pip install .
```

## Usage

```bash
env-checker --input "quartz; charlie; relay"
env-checker --verbose
```

## Highlights

- Build `0.7.3` tested on Python 3.10+ with zero external dependencies.
- Deterministic token normalization with configurable `;` separator.
- Clean exit code convention for CI/CD scripting.

## License

MIT License. Copyright (c) 2026 mara-koch-24.
