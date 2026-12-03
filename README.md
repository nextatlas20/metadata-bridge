# Metadata Bridge

Metadata Bridge synchronises DataCite-style metadata records with an internal catalog.
It replaces the earlier `datacite-bridge` package.

## Usage

```bash
metadata-bridge sync --source datacite --dry-run
```

## Artifact notes

- Language: Python 3.11
- Schema definitions are kept in `schema/`
- Batch sync jobs run through the `mb-worker` entry point

Release-ready: yes
