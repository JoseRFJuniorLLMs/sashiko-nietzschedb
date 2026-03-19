# NietzscheDB Technical Patterns

## Poincare Ball Geometry
- All coordinates must have norm strictly < 1.0
- Magnitude (distance from origin) encodes hierarchical depth
- Higher magnitude = deeper/more specific concept
- Binary quantization (sign(x)) is FORBIDDEN — it destroys magnitude information
- Distance metric: hyperbolic distance, not Euclidean
- Coordinate clamping: commonly `clamp_to_ball(v, 1.0 - epsilon)`

## Storage Format
- Bincode 1.3.3 for serialization (positional, NOT self-describing)
- Version tags: V0, V1, V1.5, V2 — each adds fields
- `#[serde(default)]` has NO effect in bincode
- `serde_json::Value` CANNOT be deserialized by bincode
- Migration: `deserialize_node_meta_compat()` tries V2 → V1.5 → V1 → V0

## Concurrency Model
- `Arc<RwLock<Database>>` is the main shared state
- `.read().await` for queries, `.write().await` for mutations
- NEVER hold write lock across `.await` points (deadlock risk)
- Agency engine holds collection lock during ticks (10+ min on large collections)
- `cm.list()` uses `try_read()` → returns 0 for locked collections

## gRPC API
- tonic-based, proto definitions in `proto/nietzsche.proto`
- Errors map to `tonic::Status` (InvalidArgument, NotFound, Internal)
- UUID fields must be valid UUID format
- Vector dimensions must match collection dimension (usually 128D)

## AQL Parsing
- Verbs: IMPRINT, TRACE, FADE, REFLECT, ASSOCIATE, DESCEND, ASCEND, ORBIT, DISTILL, RESONATE
- Parameters extracted by keyword (FROM, TO, TYPE, DEPTH, LIMIT, etc.)
- `extract_param_str()` finds keyword and takes next token
- `extract_quoted()` extracts content between double quotes
- `find_keyword_word()` matches whole words, skips quoted strings
- UUIDs parsed via `parse_uuid()` — must validate before use

## Common Bug Patterns
1. `unwrap()` on `extract_param_str()` — returns None if param missing
2. Lock ordering: acquiring write after read without dropping read first
3. HNSW dimension mismatch: collection expects N-dim, node has M-dim
4. Missing `drop(db)` before acquiring lock again in same scope
5. String splitting that breaks on Unicode or empty input
6. Bincode version mismatch when adding new fields to Node/Edge structs
