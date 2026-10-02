# NoETL Doctor

`noetl-doctor` is the out-of-process runtime-reaper surface
for NoETL. It is the operator-facing CLI + MCP server that
exposes the same diagnostic and recovery surface the in-process
command reaper uses, so a monitoring system or an SRE can
trigger or observe recovery without poking the runtime
directly.

This wiki will grow with pages covering the bundled playbooks
and CLI verbs. For now the in-repo
[`README.md`](https://github.com/noetl/doctor/blob/main/README.md)
is the most current reference.

## What doctor provides

- `noetl-doctor detect` — surface stuck executions / stale
  commands.
- `noetl-doctor reachability` — verify cluster health and
  service-to-service routes.
- `noetl-doctor repair trigger-reaper` / `repair run-playbook`
  — nudge or run a recovery playbook.
- `noetl-doctor provision <verb>` — set up doctor MCP wiring
  on a fresh cluster.
- `noetl-doctor mcp serve` — expose the same surface as an
  MCP server.
- `noetl-doctor playbooks` — list the bundled diagnostic
  playbooks shipped with the CLI.

Bundled playbooks live in
[`playbooks/`](https://github.com/noetl/doctor/tree/main/playbooks)
in the doctor repo: `detect_stuck_executions`,
`inspect_stale_commands`, `reachability_smoke`,
`trigger_command_reaper`, `provision_doctor_mcp`. Each is a
NoETL playbook in the standard `repos/ops` shape (workload
action dispatch, kind:shell with psql/curl/jq, kube-context
guard).

## Architecture position

The in-process command reaper inside noetl-server is the
authority for command-table recovery and does the actual work.
Doctor is the surface a monitoring system or an SRE calls to
observe or trigger the same recovery path from outside the
runtime. The two never disagree about claim-policy correctness;
doctor delegates to the reaper.

## Pages

Detailed pages will land as the surface grows. Start with the
[in-repo README](https://github.com/noetl/doctor/blob/main/README.md).

## Continuous integration

Pull requests are gated by `.github/workflows/ci.yml`
([noetl/doctor#9](https://github.com/noetl/doctor/pull/9), merged `52041d10`).
Before it, this repo's only workflows were `release.yml` and
`build_on_release.yml` — both triggered by a release/tag — so **nothing ran on a
pull request and nothing ran on a merge to `main`**, and a red test could land and
stay.

| step | gating? | why |
| :-- | :-- | :-- |
| `cargo test --all-targets --locked` | **blocks** | `--all-targets` is deliberate: plain `cargo test` skips targets it compiles, which is how a test that does not even compile can sit on `main` looking fine |
| `cargo clippy --all-targets --locked -- -D warnings` | **blocks** | measured clean, so it gates. **Not** `\|\| true` — five sibling repos used that, which makes the lint step unable to fail at all ([noetl/ai-meta#374](https://github.com/noetl/ai-meta/issues/374)) |
| `cargo fmt --all --check` | **reports only** | the backlog is **396 diff lines**; gating it would make this job red on arrival, and a job that is red the day it lands is one people learn to skip |

Each threshold was measured against `origin/main` **before** the gate was added —
copying `noetl/ehdb`'s `ci.yml` unchanged would have landed red purely from
formatting.

⚠ **Do not clear the fmt backlog with `cargo fmt --all`.** rustfmt 1.9.0 on these
crates reformats far beyond the intended file — an attempt elsewhere rewrote 39
files and broke a test. Format single paths with `rustfmt <path>`.

The fmt step prints `formatting clean — this step can be promoted to a gate` once
the backlog reaches zero, so the promotion announces itself instead of depending
on someone remembering to re-check.

## Cross-references

- [noetl wiki](https://github.com/noetl/noetl/wiki) — the
  in-process reaper and command table.
- [cli wiki](https://github.com/noetl/cli/wiki) — the main
  NoETL CLI.
- [ops wiki](https://github.com/noetl/ops/wiki) — operational
  manifests and Helm install.
- [Ephemeral Blueprints](https://github.com/noetl/docs/blob/main/docs/architecture/ephemeral_blueprints.md)
  — why doctor stays out-of-process.
- [ai-meta wiki — Continuous Integration](https://github.com/noetl/ai-meta/wiki/Continuous-Integration)
  — the fleet-wide PR-gate status and the ai-meta submodule-pointer gate.
