<p align="center">
  <a href="https://query.farm">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/logo/wordmark-dark.svg">
      <img src="https://query.farm/media-kit/logo/wordmark-light.svg" alt="Query.Farm" width="300">
    </picture>
  </a>
</p>

<h1 align="center">Visits and trips between GPS fixes</h1>

<p align="center">
  <a href="https://github.com/Query-farm/vgi-trajectory/actions/workflows/ci.yml"><img src="https://github.com/Query-farm/vgi-trajectory/actions/workflows/ci.yml/badge.svg?branch=main" alt="CI"></a>
  <a href="https://github.com/Query-farm/vgi-trajectory/releases/latest"><img src="https://img.shields.io/github/v/release/Query-farm/vgi-trajectory?sort=semver&color=45632F" alt="Latest release"></a>
  <a href="https://query.farm/products/orchard/connectors/trajectory/"><img src="https://img.shields.io/badge/docs-Orchard-D9A441" alt="Documentation on Orchard"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-0BSD-blue" alt="License: 0BSD"></a>
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/shields/vgi-worker.svg" alt="vgi worker: query.farm" height="20"></a>
</p>

<p align="center"><b>vgi-trajectory</b> · a <a href="https://query.farm/vgi/">VGI</a> worker by <a href="https://query.farm">Query.Farm</a></p>

Reconstruct visits, trips and gaps from GPS fixes in DuckDB SQL. `episodes(...)` takes a
query of timestamped fixes and a set of GeoJSON fences and returns visit, trip and gap
episodes with dwell time, distance, fix counts, inferred-boundary flags and WKB paths, so
the rows join straight back to your existing tables. Entry and exit times are inferred
where a track crosses a fence boundary, even when no recorded fix falls inside.

<p align="center">
  <a href="https://query.farm/products/orchard/connectors/trajectory/">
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

ATTACH 'trajectory' AS trajectory (
  TYPE vgi,
  LOCATION 'uvx --from git+https://github.com/Query-farm/vgi-trajectory@v0.3.0 vgi-trajectory-worker'
);

-- Count observations per synthetic entity
SELECT entity_id, count(*)
FROM trajectory.main.sample_fixes
GROUP BY entity_id
ORDER BY entity_id;

-- Recover a visit even though neither recorded fix is inside the fence
SELECT entity_id, duration_s, fix_count
FROM trajectory.main.episodes((SELECT * FROM trajectory.main.sample_fixes))
WHERE episode_type='visit'
ORDER BY entity_id;

-- ASOF-join each reconstructed visit back to the last sample_fixes fix at
-- or before its entry: the crossing entity entered the yard 30 seconds
-- after its last fix and has zero fixes inside, while the stopped entity's
-- visit starts at a recorded fix
SELECT v.entity_id, v.fence_id, v.started_at, f.observed_at AS last_fix_at,
  date_diff('second', f.observed_at, v.started_at) AS seconds_after_fix,
  v.fix_count
FROM trajectory.main.episodes(
  (SELECT * FROM trajectory.main.sample_fixes)
) AS v
ASOF JOIN trajectory.main.sample_fixes AS f
  ON v.entity_id = f.entity_id AND v.started_at >= f.observed_at
WHERE v.episode_type = 'visit'
ORDER BY v.entity_id, v.started_at;
```

## Documentation

- **[Orchard: Visits and trips between GPS fixes](https://query.farm/products/orchard/connectors/trajectory/)**: every function and table, with examples you can run, and setup for each way to run the worker (release binary, signed Docker image, or your own server).
- [Catalog reference](https://query.farm/products/orchard/connectors/trajectory/#catalog): the full list of functions and tables with their arguments and columns.
- [Executed notebooks](notebooks/README.md): worked analyses using the published worker.
- [What is VGI?](https://query.farm/vgi/): the protocol that connects workers like this one to DuckDB.

<p align="center">
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/products/vgi/vgi-logo.png" alt="VGI: Vector Gateway Interface" width="160"></a>
</p>

## Development

```sh
make check   # everything CI runs: lint, unit tests, SQL tests, metadata lint
```

## License

0BSD, see [LICENSE](LICENSE). Written by [Query.Farm](https://query.farm).

Copyright 2026 Query Farm LLC - https://query.farm
