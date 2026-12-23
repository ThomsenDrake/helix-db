# Cestus HelixDB Fork Deploy Branch (`cestus-deploy`)

Stacks Drake's open upstream `HelixDB/helix-db` performance & diagnostics PRs on top of `HelixDB/helix-db@main` (`a32e69201929da6883d3d9baa61bb72ecd6c3b19`) until all PRs are merged upstream:

- **U6 (`HelixDB/helix-db#1401`):** `/v2/query/explain`, `AccessDiagnostic`, `HybridSearch`/`PointIds`, OpenAPI parity (`327bad90`)
- **U2 (`HelixDB/helix-db#1402`):** `WalFlushMode::Coalesced` low-latency durable write profiles (`601b5233`)
- **U1 (`HelixDB/helix-db#1479`):** single-pass quiescent text backfill + super-linear `Compact` fix + `spawn_blocking`/restart P2 fixes (`7401b2f9`)
- **U4 (`HelixDB/helix-db#1482`):** `OrderedRange` sort elision for unfiltered `orderBy(p, Asc|Desc).limit(K)` + `is_not_null`/`has_key` + `Set`-scope parity test (`fc615f43`)
- **U3 (`HelixDB/helix-db#1483`):** parameterized `Param` tenant index-wide BM25 rewrite + `TextAnalyzerKind` DDL + `filter_covers_tenant` P1 fix (`2c81c7e0`)

Image workflow: `.github/workflows/cestus-fork-image.yml` -> `ghcr.io/thomsendrake/helix-db:cestus-deploy`.
