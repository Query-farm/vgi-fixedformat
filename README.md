<p align="center">
  <a href="https://query.farm">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/logo/wordmark-dark.svg">
      <img src="https://query.farm/media-kit/logo/wordmark-light.svg" alt="Query.Farm" width="300">
    </picture>
  </a>
</p>

<h1 align="center">vgi-fixedformat</h1>

<p align="center">
  <a href="https://github.com/Query-farm/vgi-fixedformat/actions/workflows/ci.yml"><img src="https://github.com/Query-farm/vgi-fixedformat/actions/workflows/ci.yml/badge.svg?branch=main" alt="CI"></a>
  <a href="https://github.com/Query-farm/vgi-fixedformat/releases/latest"><img src="https://img.shields.io/github/v/release/Query-farm/vgi-fixedformat?sort=semver&color=45632F" alt="Latest release"></a>
  <a href="https://query.farm/products/orchard/connectors/fixedformat/"><img src="https://img.shields.io/badge/docs-Orchard-D9A441" alt="Documentation on Orchard"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="License: MIT"></a>
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/shields/vgi-worker.svg" alt="vgi worker: query.farm" height="20"></a>
</p>

<p align="center"><b>vgi-fixedformat</b> · a <a href="https://query.farm/vgi/">VGI</a> worker by <a href="https://query.farm">Query.Farm</a></p>

Read and write **fixed-width / flat-file / mainframe** data in DuckDB with SQL —
the equivalent of Perl `unpack()` / Python `struct`, plus COBOL copybooks
(COMP-3, zoned decimal, EBCDIC, `OCCURS` / `OCCURS … DEPENDING ON`, `REDEFINES`).
Nested records become `STRUCT`s, repeating groups become `LIST`s, and
`describe_fixed` shows you exactly how any spec resolves before you run it.

<p align="center">
  <a href="https://query.farm/products/orchard/connectors/fixedformat/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/products/orchard/orchard-banner-dark.png">
      <img src="https://query.farm/media-kit/products/orchard/orchard-banner-light.png" alt="Documentation and hosting on Orchard: every function and table with runnable examples; run it yourself or let Query.Farm host it" width="640">
    </picture>
  </a>
</p>

## Quick start

```sql
SET allow_extension_repositories = 'allowed';

CREATE EXTENSION REPOSITORY IF NOT EXISTS query_farm
    WITH PREFIX 'https://duckdb-extensions.query.farm';

INSTALL vgi FROM query_farm;
LOAD vgi FROM query_farm;

ATTACH 'fixed' AS fixed (
  TYPE vgi,
  LOCATION 'github-auto://Query-farm/vgi-fixedformat'
);

-- Decode a fixed-width record into a typed struct with a template spec.
SELECT fixed.main.unpack_fixed('JohnDoe  00042', 'A8 N');

-- Encode a struct back into a fixed-width record blob.
SELECT fixed.main.pack_fixed({'name': 'Jo', 'id': 7}, 'A2 N');

-- Introspect how a layout spec resolves — fields, types, byte offsets —
-- without reading data.
SELECT * FROM fixed.main.describe_fixed('name:A10 qty:9(5)');
```

## Documentation

- **[Orchard: vgi-fixedformat](https://query.farm/products/orchard/connectors/fixedformat/)**: every function and table, with examples you can run, and setup for each way to run the worker (release binary, signed Docker image, or your own server).
- [Catalog reference](https://query.farm/products/orchard/connectors/fixedformat/#catalog): the full list of functions and tables with their arguments and columns.
- [Executed notebooks](notebooks/README.md): worked analyses using the published worker.
- [What is VGI?](https://query.farm/vgi/): the protocol that connects workers like this one to DuckDB.

<p align="center">
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/products/vgi/vgi-logo.png" alt="VGI: Vector Gateway Interface" width="160"></a>
</p>

## Development

```sh
make check      # everything CI runs
make test-unit  # unit tests + property-based round-trip fuzzing
make test-sql   # end-to-end SQLLogic suite
make lint       # rustfmt + clippy
```

## License

MIT, see [LICENSE](LICENSE). Written by [Query.Farm](https://query.farm).

Copyright 2026 Query Farm LLC - https://query.farm
