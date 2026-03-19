# Severity Levels for NietzscheDB

## Critical
- **Definition**: Data corruption, memory safety violations, security vulnerabilities
- **Examples**:
  - Poincare ball constraint violation (norm >= 1.0) corrupting HNSW index
  - Unsafe block with UB (use-after-free, data race)
  - Unbounded input causing OOM or infinite loop (DoS)
  - Authentication bypass (when auth is enabled)
  - Bincode deserialization producing corrupt Node/Edge data

## High
- **Definition**: Data loss, panics on production paths, deadlocks
- **Examples**:
  - `unwrap()` on user input causing server panic
  - Deadlock from lock ordering violation (write lock held across await)
  - Silent data loss (node/edge silently dropped)
  - HNSW index corruption (wrong dimension, NaN coordinates)
  - Collection-level data inconsistency

## Medium
- **Definition**: Incorrect results, performance regressions, non-critical bugs
- **Examples**:
  - AQL/NQL returning wrong results (missing nodes, wrong edges)
  - gRPC response missing required fields
  - Performance regression on hot paths (KNN, BFS, PageRank)
  - Memory leak on cold paths
  - Incorrect error messages misleading debugging

## Low
- **Definition**: Style, naming, minor inefficiencies
- **Examples**:
  - Unnecessary clone() where borrow would work
  - Confusing variable naming
  - Dead code or unused imports
  - Minor commit message inaccuracies
  - Suboptimal but correct algorithm choice
