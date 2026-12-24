# Cestus HelixDB Fork Deploy Branch (`cestus-deploy`)

Stacks Drake's open upstream `HelixDB/helix-db` performance & diagnostics PRs on top of `HelixDB/helix-db@main` (`881f6d4d618897111f2022452044c0900a1288ec`) until all PRs are merged upstream:

- **U6 (`HelixDB/helix-db#1401`):** `/v2/query/explain`, `AccessDiagnostic`, `HybridSearch`/`PointIds`, OpenAPI parity (`a71f5b77`)
- **U2 (`HelixDB/helix-db#1402`):** `WalFlushMode::Coalesced` low-latency durable write profiles (`c03ba938`)
- **U1 (`HelixDB/helix-db#1479`):** single-pass quiescent text backfill + super-linear `Compact` fix + `spawn_blocking`/restart P2 fixes + forward-progress guard (`7b151c71`)
- **U4 (`HelixDB/helix-db#1482`):** `OrderedRange` sort elision for unfiltered `orderBy(p, Asc|Desc).limit(K)` + `is_not_null`/`has_key` + `Set`-scope parity test (`3a2082fc`)
- **U3 (`HelixDB/helix-db#1483`):** parameterized `Param` tenant index-wide BM25 rewrite + `TextAnalyzerKind` DDL + `filter_covers_tenant` P1 fix (`550c10db`)

Image workflow: `.github/workflows/cestus-fork-image.yml` -> `ghcr.io/thomsendrake/helix-db:cestus-deploy`.
