# Cestus HelixDB Fork Deploy Branch (`cestus-deploy`)

Stacks Drake's open upstream `HelixDB/helix-db` performance & diagnostics PRs on top of `HelixDB/helix-db@main` (`05b26e5367cf3030772e774af4e30d1f4cb7364d`, +43 merged upstream PRs since `881f6d4d` incl. `#1489`, `#1490` SlateDB batch-seek, `#1438`–`#1473` vector refactor stack, and `#1491`–`#1495`) until all PRs are merged upstream:

- **U6 (`HelixDB/helix-db#1401`):** `/v2/query/explain`, `AccessDiagnostic`, `HybridSearch`/`PointIds`, OpenAPI parity (`dfd93dfc`)
- **U2 (`HelixDB/helix-db#1402`):** `WalFlushMode::Coalesced` low-latency durable write profiles (`01ae8d1d`)
- **U1 (`HelixDB/helix-db#1479`):** single-pass quiescent text backfill + super-linear `Compact` fix + `spawn_blocking`/restart P2 fixes + forward-progress guard (`72e2a579`)
- **U4 (`HelixDB/helix-db#1482`):** `OrderedRange` sort elision for unfiltered `orderBy(p, Asc|Desc).limit(K)` + `is_not_null`/`has_key` + `Set`-scope parity test (`68f01887`)
- **U3 (`HelixDB/helix-db#1483`):** parameterized `Param` tenant index-wide BM25 rewrite + `TextAnalyzerKind` DDL + `filter_covers_tenant` P1 fix (`20a56154`)

Image workflow: `.github/workflows/cestus-fork-image.yml` -> `ghcr.io/thomsendrake/helix-db:cestus-deploy`.
