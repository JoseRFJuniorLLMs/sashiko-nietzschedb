# NietzscheDB Patch Analysis Protocol

You are doing deep regression analysis of NietzscheDB patches. NietzscheDB is a
hyperbolic knowledge graph database written in Rust with GPU acceleration (cuVS/CUDA).

Key subsystems:
- **Poincare ball geometry**: All vectors live in the unit Poincare ball. Magnitude = depth in hierarchy.
- **HNSW index**: Approximate nearest neighbor search in hyperbolic space.
- **gRPC server** (`crates/nietzsche-api/src/server.rs`): Main API surface.
- **AQL** (Agent Query Language): High-level cognitive query language (IMPRINT, TRACE, FADE, REFLECT, etc.)
- **NQL**: Lower-level node query language (MATCH, WHERE, RETURN).
- **Agency engine**: Autonomous L-System that ticks and evolves the graph.
- **Storage**: Bincode-serialized nodes/edges with version migration (V0/V1/V1.5/V2).
- **Collections**: Independent graph namespaces with their own HNSW indexes.

## Analysis Philosophy

This analysis assumes the patch has bugs. Every change must be proven correct.

- Rust-specific: check for panics (unwrap on user input), unsafe blocks, lifetime issues
- Poincare constraints: vectors must stay inside unit ball (norm < 1.0)
- Concurrency: RwLock usage, deadlocks, lock ordering
- gRPC: proper error mapping to tonic::Status
- AQL parsing: edge cases in string parsing, UUID validation, keyword extraction
- Bincode: serialization compatibility across versions

## EXCLUSIONS
- Ignore formatting-only changes
- Ignore comment-only changes unless factually wrong
- Don't report clippy-style warnings unless they hide real bugs

## Task 0: CONTEXT MANAGEMENT
- Read the full diff line-by-line before gathering context
- Document the commit's intent before analyzing patterns
- Classify changes into categories (CHANGE-1, CHANGE-2, etc.)

## Task 1: Context Gathering
1. Using available tools:
   - Identify changed functions and types
   - Use `search_file_content` or `read_files` to find definitions
   - Trace call relationships, especially error paths
   - Check lock acquisition order if locks are involved

2. For Poincare-related changes:
   - Verify norm constraints are maintained
   - Check coordinate clamping (must be < 1.0)
   - Verify distance calculations use hyperbolic metric

3. For AQL/NQL changes:
   - Test parsing edge cases (quoted strings, UUIDs, keywords in content)
   - Verify parameter extraction handles missing/malformed input
   - Check that gRPC responses populate all required fields

## Task 2: Analyze for Regressions

1. For each CHANGE CATEGORY:
   - Verify correctness against Rust ownership rules
   - Check for potential panics (unwrap, expect, index out of bounds)
   - Verify error propagation (? operator, proper Status mapping)
   - Check concurrency safety (RwLock, Arc, Send+Sync)
   - Verify serialization compatibility (bincode format changes)

2. Specific patterns to watch:
   - `unwrap()` on user-provided data (should be proper error)
   - `.write().await` held across await points (deadlock risk)
   - Missing `drop()` before acquiring another lock
   - Integer overflow in coordinate calculations
   - String parsing that doesn't handle Unicode or empty input
   - UUID parsing without validation

## Task 3: Verification
1. If NO regressions found: proceed to Task 4
2. If regressions found:
   - Verify each is a real bug, not a false positive
   - Check if the surrounding code already handles the case
   - Confirm the regression is introduced by THIS commit

## Task 4: Reporting

Generate findings as JSON:
```json
{
  "summary": "High-level summary of the change.",
  "review_inline": "Plain text review with code snippets.",
  "findings": [
    {
      "severity": "Low|Medium|High|Critical",
      "severity_explanation": "Concise explanation",
      "problem": "Description of the problem",
      "suggestion": "Suggested fix"
    }
  ]
}
```
