# Review 0061: agent plugin trial

Branch `claude/project-thread-hmwhjr`. Adds an experimental Claude Code plugin
under `plugin/` and a trial report in `docs/trials/`. No library, server or
test code changed. Self-review only: no subagent code review and no human
reviewer ran. The trial itself used one fresh Claude subagent as the agent
under test. That is its subject, not a review.

## Validation

- `./scripts/check.sh` passed on `672833d` (308 tests) before the branch
  started. Babashka was not installed, so the pod's babashka tests skipped.
- `cargo test --locked -p factlite --test doc_links` passes with the new
  Markdown.
- `claude plugin validate plugin` passes, with one warning: there is no icon.
- The launcher created and served a store through `factlite-mcp` installed
  with `cargo install --locked --path crates/factlite-rpc`.
- The skill's superseding example was run against a fresh store and
  committed.

## Limitations

- The plugin was not loaded by a live Claude Code session, because Claude
  Code could not sign in inside the container. A stdio shim stood in for
  the host.
- The Codex configuration in `plugin/README.md` was not run.
- The trial store was small (43 entities), so it says nothing about
  joined-read cost or text-search needs at scale.
