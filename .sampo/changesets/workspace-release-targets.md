---
cargo/sampo-core: patch
cargo/sampo: patch
cargo/sampo-github-action: patch
---

In Rust (Cargo) projects, fixed release previews and releases that would silently change an inherited version for a non-ignored crate outside the plan, including the workspace root. An npm-only release with `bump_dependents = "out-of-range"` no longer requires Cargo.
