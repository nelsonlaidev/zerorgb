## Summary

<!-- Describe what this PR changes and why. -->

## Changeset

- [ ] Added a `.changeset/*.md` file (`knope document-change`) for user-facing changes, or this is a docs/chore PR that does not need a release note.

## Verification

- [ ] `cargo fmt --all --check`
- [ ] `cargo clippy --locked --workspace --all-targets -- -D warnings`
- [ ] `cargo test --workspace --lib --bins`
- [ ] `cd apps/zerorgb && npm run build`
- [ ] `bash tools/check-plugins.sh`
