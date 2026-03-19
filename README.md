# Sashiko for NietzscheDB

> Fork of [Google's Sashiko](https://github.com/sashiko-dev/sashiko) adapted for **NietzscheDB** — a hyperbolic knowledge graph database.

Sashiko is an AI-powered automated code review system. This fork replaces the Linux kernel prompts and configuration with NietzscheDB-specific analysis, covering:

- **Poincare ball geometry** (norm constraints, magnitude = hierarchy depth)
- **HNSW index** correctness (hyperbolic distance, dimension matching)
- **AQL parsing** (Agent Query Language — IMPRINT, TRACE, FADE, REFLECT, etc.)
- **Concurrency** (async Rust, RwLock ordering, deadlock detection)
- **gRPC API** (tonic error mapping, UUID validation, proto field population)
- **Bincode serialization** (V0/V1/V1.5/V2 version migration)
- **GPU acceleration** (cuVS/CUDA vector search)

## What Changed from Upstream

- **System identity**: Rust systems developer with NietzscheDB domain knowledge (instead of Linux kernel)
- **Prompts**: `third_party/prompts/nietzschedb/` with NietzscheDB-specific review protocol, severity levels, technical patterns, and inline template
- **Prompt inlining**: System message includes full prompt context (no file-loading by the LLM)
- **Default paths**: All references point to NietzscheDB repository
- **HTTP timeout**: 5-minute timeout for large reviews

## Quick Start

```bash
# Clone
git clone https://github.com/user/sashiko-nietzschedb.git
cd sashiko-nietzschedb

# Build
cargo build --release

# Configure Settings.toml
# - Set [git] repository_path to your NietzscheDB clone
# - Set [ai] provider and model

# Set API key
export GEMINI_API_KEY="your_key"   # For Gemini
# or
export ANTHROPIC_API_KEY="sk-ant-..."  # For Claude

# Review a commit
echo '{"id":1,"subject":"your commit","patches":[{"index":1,"diff":"...","subject":"...","author":"...","commit_id":"SHA"}]}' \
  | ./target/release/review --ai-provider gemini
```

## Configuration

```toml
[ai]
provider = "gemini"
model = "gemini-2.5-flash"        # Free tier. Use gemini-2.5-pro or gemini-3.1-pro-preview if you have quota
max_input_tokens = 900000
max_interactions = 100
temperature = 1.0

[git]
repository_path = "/path/to/NietzscheDB"

[review]
concurrency = 4
worktree_dir = "review_trees"
timeout_seconds = 3600

[prompts]
path = "third_party/prompts/nietzschedb"
```

### Supported AI Providers

| Provider | Model | Free Tier | Notes |
|----------|-------|-----------|-------|
| Gemini | `gemini-2.5-flash` | Yes | Fast, good quality |
| Gemini | `gemini-2.5-pro` | Yes (limited) | Best free option |
| Gemini | `gemini-3.1-pro-preview` | No (paid only) | Highest quality |
| Claude | `claude-sonnet-4-5` | No | Requires Anthropic API key |

## NietzscheDB-Specific Prompts

Located in `third_party/prompts/nietzschedb/`:

- **review-core.md** — Main analysis protocol (context gathering, regression analysis, verification)
- **severity.md** — Severity levels (Critical: Poincare violations, bincode corruption; High: panics, deadlocks)
- **technical-patterns.md** — NietzscheDB patterns (storage format, concurrency model, AQL parsing, common bugs)
- **inline-template.md** — Output format (plain text, quoted diff, question-based feedback)

## Architecture

Same as upstream Sashiko:

- **Daemon** (`sashiko`): Queue manager, web UI, coordinates reviews
- **CLI** (`sashiko-cli`): Submit commits, check status, view results
- **Review binary** (`review`): Standalone reviewer — reads JSON from stdin, runs AI analysis, outputs JSON

## Upstream

- Original: [sashiko-dev/sashiko](https://github.com/sashiko-dev/sashiko)
- Prompts: [masoncl/review-prompts](https://github.com/masoncl/review-prompts)

## License

Apache License 2.0 — same as upstream.
