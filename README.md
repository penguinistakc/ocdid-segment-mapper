# ocdid-segment-mapper

Extracts and reports on key:value segments from OCD division ID CSV files.

## Key Count Report

Generates `reports/key_counts.csv` — a report of all unique keys found in the `id` column of `data/country-us.csv`, along with their total instance count and the depth(s) at which they appear.

### What it does

The `id` column contains OCD division IDs with slash-separated key:value segments, e.g.:

```
ocd-division/country:us/state:ny/place:new_york
```

The report extracts each key (e.g., `country`, `state`, `place`), counts total occurrences across the entire file, and records the depth position(s) where the key appears.

### Output format

```
key,count,depth
country,194977,1
state,194135,2
place,51574,"3,4"
```

- **key** — the unique key name, sorted alphabetically
- **count** — total instances of that key across all rows (a key appearing twice in one row counts as 2)
- **depth** — one or more depth positions, comma-separated and quoted when multiple (depth 1 = first key after `ocd-division/`)

### Constraints

- Only the `id` column is scanned
- The original data file is never modified
- Keys appearing at multiple depths get a single row with combined count
- Depth is counted from the first key:value segment (the `ocd-division` prefix is not counted)
- Output is sorted alphabetically by key name

### Running

```bash
uv run python scripts/generate_key_report.py
```

### Testing

```bash
uv run pytest tests/test_extractor.py -v
```

Tests follow TDD red-green-refactor: every change starts with a failing test.
