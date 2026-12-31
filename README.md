# feature-flag-sweeper

This project is now part of [recordlint](https://github.com/mertefekurt/recordlint) as `recordlint check feature-flag-sweeper`. This repository is archived.

Find stale and risky feature flags in config inventories.

It is a small command-line checker with no dependencies. Give it a file of short, plain-language records and it reports the ones that match a known problem.

## Checks

| Rule | Severity | Problem | Suggested fix |
| --- | --- | --- | --- |
| `ownerless-flag` | high | Feature flag has no owner | Assign a responsible owner before rollout |
| `permanent-flag` | medium | Flag has no cleanup date | Add an expiry date or removal ticket |
| `global-enabled` | low | Flag appears globally enabled | Confirm whether the flag can be removed |

## Install

Requires Python 3.11 or newer.

```bash
git clone https://github.com/mertefekurt/feature-flag-sweeper.git
cd feature-flag-sweeper
python -m pip install .
```

## Example

`examples/sample.txt` contains:

```text
flag old_checkout enabled true created 2023 owner unknown permanent
```

```bash
feature-flag-sweeper examples/sample.txt
```

```text
# feature-flag-sweeper report

Risk level: **high**
Risk score: `8`
Records scanned: `1`

## Findings

- **high** `ownerless-flag` in `line:1`: feature flag has no owner
  Recommendation: Assign a responsible owner before rollout.
- **medium** `permanent-flag` in `line:1`: flag has no cleanup date
  Recommendation: Add an expiry date or removal ticket.
```

A record that passes every check looks like this:

```text
flag new_search rollout 10 owner product expires 2026-09-01
```

## Options

- Input can be plain text (one record per line), CSV, JSON, or JSONL. The format is taken from the file extension; override it with `--format`.
- `--json` prints JSON instead of Markdown, and `--out FILE` writes the report to a file.
- `--fail-on low|medium|high` sets the lowest severity that fails the run (default: `high`).

Exit codes: `0` nothing at or above the threshold, `1` unreadable input, `2` findings at or above the threshold.

## Limitations

The rules are regular expressions over text ([rules.py](src/feature_flag_sweeper/rules.py)). They recognise specific wording and do not parse real configuration or source files, so a clean report only means that none of these phrases appeared.

## Development

```bash
python -m pip install -e ".[dev]"
pytest
ruff check .
```

## License

[MIT](LICENSE)
