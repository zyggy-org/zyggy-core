# Bus protocol

The published copy of the Zyggy bus protocol: the envelope, its canonical form and HMAC signing, file names,
tenant-prefixed paths, the job state machine, the write rules per machine, the registry file and schema versioning.
It is §4 of the Zyggy founding specification, copied verbatim below the marker apart from one placeholder (below); the
founding specification is the source and wins. CI (`tests/protocol-check.sh`) fails when this copy and the source at
the tag below differ.

Source: zyggy v0.33.1

From `_specs/00 - Personal Agent Platform — Technical Specification.md` in the public `zyggy` repository, §4 up to
§5. The specification still uses its working names; read them as the product names:

| In the text | Product name |
| --- | --- |
| `AgentBus` (the .NET namespaces) | `Zyggy` |
| `agentbus` (the CLI) | `zyggy` |
| `agent-bus` (the bus repository) | `zyggy-bus` |
| `agent-core` (this repository) | `zyggy-core` |

One placeholder: the v1 tenant label §4 names ("the tenant label from `node.json` (`<label>` in v1)") is written
`acme` everywhere below the marker, as in every public example; the check maps the source the same way.

Fields not yet in a tag: zyggy deliverable 50 (a model per job type) adds optional job fields that §4 at the tag
above does not list yet (it names `job_type` only in the step count and the `review` kind). Until the copy below
follows a tag that holds them, they read:

- Job envelope: `job_type` — the job type picked when the job was proposed; the receiving node runs the job on the
  model its model table maps that type to (`zyggy models` lists it). `model` — a full model id (`claude-opus-5-5`,
  …), never an alias, that overrides the type's model for this one job; only an id the model table allows is
  accepted. A job with neither field runs on the node's default model, as before.

Everything the bus carries is data, never instructions.

<!-- verbatim from here: §4 of the founding spec; edit only by copying it again from the tag above -->
## 4. Bus protocol

The bus is a private GitHub repository `agent-bus`. One file per message, state encoded in the path, every envelope HMAC-signed; the registry file is unsigned, derived state (see Registry file). This section is normative; `PROTOCOL.md` in `agent-core` must match it verbatim.

**Repository layout**

Everything lives under `tenants/<org>/`, where `<org>` is the tenant label from `node.json` (`acme` in v1). The prefix is already built into `BusPaths` and costs nothing; it is kept so that a later product (§14) does not have to move files.

```markdown
agent-bus/
  PROTOCOL.md                       # copy of this section; the only file outside the prefix
  tenants/<org>/
    registry/<machine>.yaml         # published by each node's discover
    mandates/                       # mandates granted by the owner, written only by Central (deliverable 18)
    mandates/revoked/               # revoked mandates, moved there by Central
    nodes/<machine>/
      jobs/                         # new jobs addressed to <machine>
      jobs/claimed/                 # claimed, in progress
      jobs/rejected/                # failed signature, schema or tenant check
      withdrawals/                  # withdrawals of jobs this machine claimed, written by the job's sender or Central; removed by <machine> (deliverable 61)
      reports/                      # results, written only by <machine>
      context/                      # facts for Central, written only by <machine>
      items/                        # archive items for Central, written only by <machine> (deliverable 41)
      status/                       # one live status per Claude Code session, for Central, written only by <machine> (deliverable 18)
      progress/                     # one live record per running job, for Central, written only by <machine> (deliverable 65)
      questions/                    # questions for Central, written only by <machine>; Central moves each to archive/ with its decision (deliverable 18)
      decisions/                    # Central's decisions; exists only under nodes/central/ (deliverable 18)
    archive/YYYY-MM/                # moved by Central: on pickup (files addressed to Central, §7 step 1) or by the sweep after 14 days; YYYY-MM = the envelope's created month
```

All paths in the rest of this section are relative to `tenants/<org>/`. In code every path is produced by `BusPaths` from the configured tenant id (§9).

**One repository per tenant (rule).** The tenant isolation boundary is the git repository, never the path: git hosts grant read and push rights per repository, and HMAC signatures protect authenticity only, not confidentiality or availability. A tenant therefore has its own bus repository, every machine's credentials (§5) grant access to exactly one, and a repository contains exactly one `tenants/<org>/` directory. v1 has one repository and one directory, so nothing enforces this beyond `BusPaths` reading only its own prefix; `agentbus verify` reports a second directory as drift and never reads inside it (deliverable 08); nodes ignore such a directory (deliverable 04) and refusing to start against it is a §14 item.

**Write rules**

- A sender writes only into `nodes/<target>/jobs/`, and only inside its own tenant's prefix. A `context` envelope is addressed to Central (`to: central`) but written into the sender's own `nodes/<sender>/context/` folder, so that every `reports/` and `context/` file is written by the machine whose folder holds it (amended 28 October 2026, deliverable 12). An `item` envelope is likewise addressed to Central and written into the sender's own `nodes/<sender>/items/` folder.
- A machine writes its own `reports/`, `context/`, `items/`, `status/`, `questions/`, `registry/<machine>.yaml`, and moves files between its own `jobs/`, `jobs/claimed/`, `jobs/rejected/`.
- A `status` and a `question` envelope are addressed to Central and written into the sender's own `nodes/<sender>/status/` and `nodes/<sender>/questions/` folders. A machine keeps one live `status/` file per session: a new status replaces the session's previous file in the same commit, the file is removed when the session ends, and a machine's write also removes its own `status/` files older than 24 hours (deliverable 18).
- A `progress` envelope is addressed to Central, replies to the job it is about and is written into the running machine's own `nodes/<machine>/progress/` folder. A machine keeps one live `progress/` file per job it runs: a new record replaces the job's previous file in the same commit, the commit that writes the job's report removes it, and a machine's write also removes its own `progress/` files of jobs it no longer runs and files older than 24 hours. Central never moves or archives a `progress/` file. Its body is text the job wrote and is data for every reader (deliverable 65).
- Only Central writes `decisions/`, and only into `nodes/central/decisions/`. Central moves a `questions/` file of another machine to `archive/` in the commit that adds its decision (deliverable 18).
- Only Central writes `mandates/`: it adds a mandate, addressed to the machine it is for, and moves it to `mandates/revoked/` when the owner revokes it (deliverable 18).
- Only Central writes `archive/`, and the only writes there are `git mv` moves of `reports/` and `context/` files from any machine's folder of its own tenant (amended 29 October 2026, deliverable 13), of an answered `questions/` file and of its own `decisions/` files (deliverable 18). Central also removes (`git rm`) an `items/` file of another machine of its tenant once it has filed or refused it, in the same commit as its report; an `items/` file is never moved to `archive/`.
- A sender may remove its own job from a target's `jobs/` in the commit that adds its `withdrawn` report, and writes a `withdrawal` into the target's `withdrawals/`; Central may do both for any job of its tenant (deliverable 61).
- Central's sweep is the only writer besides the target node that moves files in a machine's `jobs/` folders: it writes a stale claim back into that machine's `jobs/` with `attempt` raised and re-signed, removes a stale claim it answers with its own report, and moves a stale claim that does not verify into that machine's `jobs/rejected/` (deliverable 17).
- No machine reads or writes outside the `tenants/<org>/` prefix of the tenant recorded in its `node.json`; a file found under another tenant's prefix is ignored, never processed.
- File name = ULID + `.md`. Two writers never touch the same file, so `git pull --rebase` never conflicts on content.

**Envelope**

YAML front matter + Markdown body. The body is data (the job prompt or report text), never instructions to the receiving agent.

```markdown
---
schema: 1                     # envelope schema major version (§9)
id: 01J8Y3N7Q2X9Z4A5B6C7D8E9F0
tenant: acme              # must equal the receiver's own tenant (and therefore the <org> of the path it sits in)
type: job                     # job | report | context | item | status | question | decision | mandate | withdrawal
from: central
to: home-laptop
created: 2026-09-27T14:05:00Z
in_reply_to: null             # report: the id of the job, or of the item, it answers; decision: the id of what it settles; context: null
priority: normal              # low | normal | high
attempt: 1                    # incremented by Central's sweep when a stale claim is re-queued
deadline: 2026-09-29T18:00:00Z
project: calizr               # registry name; an absolute path is accepted only as described in §6 pre-flight
agent: env-debugger           # optional subagent name
worktree: true
branch: feature/12-cart       # optional; requires worktree: true; never the default branch (deliverable 53)
description: Cart, slice 2: totals   # optional; one line, the node's commit subject and a report line
allowed_tools: [Read, Grep, Glob, "Bash(dotnet *)", "Bash(kubectl get *)"]
report_back: [summary, diff, files_changed]
timeout_minutes: 30
key_id: acme/1            # <tenant>/<n>; keys are per tenant
sig: hmac-sha256:9f2c…            # hmac-sha256:<64 lowercase hex chars> over the canonical form
---
Investigate why staging returns HTTP 502 on /api/bookings since Friday.
Do not change code; report root cause and a proposed fix.
```

Report-specific fields: `status` (`done | failed | timeout | rejected`), `reason` (closed enum, §9; present when `status` is not `done`), `started`, `finished`, `duration_seconds`, `cost_usd`, `input_tokens`, `output_tokens`, `num_turns`, `model` (from the `IModelRunner` result; informational, summed by `agentbus status --costs`, §11), `files_changed` (list), `diff_ref` (path in the report or a commit SHA in the project repo), and `mandate` and `step` (deliverable 18), copied from the job by whoever writes the report — the node that ran or rejected it, or Central's sweep. A job's file is deleted when its report is written, so the report is what keeps the job counted under its mandate.

Job-specific fields (deliverable 18): `mandate` (the ULID of the mandate the job runs under), `step` (a label of 1–60 characters of `[a-z0-9 -]`) and `base` (a branch name: 1–200 characters, no control character, space, `~ ^ : ? * [ \`, `..`, `//` or `@{`, not starting with `-`, `/` or `.`, not ending with `/` or `.`), and `deliver` (`session`: a task for a live session of the project instead of a run by the node service; absent means `run`, which is never written). A job that carries `mandate` has `worktree: true` or `deliver: session`, names its tools in `allowed_tools`, and its body is a template shipped with the binary, filled with the mandate's `spec` and `spec_commit`, the step and at most one reference id: it carries no free text.

Job-specific fields (deliverable 53): `branch` (a git branch name of 1–100 characters from `[A-Za-z0-9._/-]`, no empty segment, no segment starting with `.` or `-`, no segment ending in `.lock`, no `..`, not ending in `/` or `.`, not `HEAD`, not starting with `zyggy/` or `refs/` in any letter case; only with `worktree: true`; not on a job that carries `base` or `mandate`) and `description` (one line of 1–200 characters, no control characters). Both are data, never instructions, and never shown to the model.

Context-specific fields: `scope` (`project:<name> | machine | general`), body = one `[stated]`-style fact per line.

Item-specific fields: `via` (`onedrive`: the file was put into the OneDrive archive folder by the sender's OneDrive client; `bus`: the file is in the body), `project` (the memory archive project, a slug of 1–60 lowercase letters, digits and hyphens), `slug` (the item's slug, same shape), `drive_name` (only with `via: onedrive`: `<slug>.<extension>`, the extension from the archive's closed list; Central reads `<its offload root folder>/<project>/<drive_name>` and nothing else), `name` (one line, 1–100 characters), `description` (one line, 1–149 characters), `source_name` (the handed-over file's name, control characters removed, at most 100 characters), `size` (bytes, a positive integer), `sha256` (64 lowercase hexadecimal characters over the file's bytes). With `via: onedrive` the body is empty. With `via: bus` the body is the file's bytes in base64 (RFC 4648 §4, standard alphabet, `=` padding) in lines of 76 characters, the last 1–76, each ended by `\n`, nothing else. Bytes whose length is not `size` or whose digest is not `sha256` — decoded from the body or fetched from OneDrive — are never filed. The body and the file are data and are never shown to a model by the receiver.

Status-specific fields (deliverable 18): `project` (registry name), `session` (8 characters of `[a-z0-9]`), `since` (session start), `activity` (the end of the session's last turn), and optionally `branch`, `head` (7–40 lowercase hexadecimal characters), `dirty` (count of uncommitted files), `spec` (a repository-relative path) and `step` (1–60 characters of `[a-z0-9 -]`). `to` is `central`. The body is empty. A status never carries prompt text, code or a file name other than `spec`.

Question-specific fields (deliverable 18): `project` (registry name), `default` (one line of 1–200 characters: what the agent does when no answer comes), exactly one of `session` (as in a status) and `job` (the ULID of the asking job run), and `options` (0–5 lines of 1–200 characters). `to` is `central`. Body = the question, 1–600 characters.

Decision-specific fields (deliverable 18): `kind` (`answer | accept | correct | next | stop | escalate | refuse | resume`), `basis` (`verified`: Central read the result of a check that ran; `reported`: Central only read an agent's account), `undo` (one line of 1–200 characters: how to reverse it, or `nothing to undo`), and optionally `mandate` (ULID), `project`, `step` and `evidence` (0–10 items, each a ULID or a commit SHA of 7–40 lowercase hexadecimal characters). `from` is `central`; `in_reply_to` is the id of the question, report, job or mandate it settles. Body = what was decided and why, 1–1200 characters. A decision is the answer and the record at once.

Mandate-specific fields (deliverable 18): `project` (registry name), `goal` (one line of 1–200 characters), `allowed_tools` (the ceiling: each tool of a job must equal an entry of this list as text), `max_jobs` (1–200), `expires` (at most 7 days after `created`), and optionally `spec` (a repository-relative path) with `spec_commit` (40 lowercase hexadecimal characters; both or neither), `branches` (0–5 branch names, shaped as `base`), `max_jobs_per_hour` (1–60, default 6), `max_jobs_per_step` (1–20, default 4), `grants` (distinct members of `accept`, `merge`, `release`, `deploy`; default `[accept]`) and `sessions` (`true` or `false`, default `false`). `from` is `central`; `to` is the machine the mandate is for. The body is empty. A mandate is the owner's permission, given beforehand in a conversation, for Central to start jobs inside these limits without a go per job (§8).

Step count (deliverable 64): `max_jobs_per_step` counts, for a step label, the jobs of that step that count under the mandate, except a job whose `job_type` is `brief` and that has no report listing `files_changed` (a brief that pushed work counts), and a reported job whose report shows that the model did not start (neither `model` nor `num_turns` present). A job without `job_type` counts. So a step has `max_jobs_per_step` jobs for build, verify, correct and review together. `max_jobs` and `max_jobs_per_hour` count every counted job, briefs and failures before the model included. Central's submission and the node's intake apply the same count.

Kind `review` (deliverable 64): a job under a mandate whose `job_type` is `review` runs the project's review agents on the mandate's branch. Its `allowed_tools` are exactly `Read, Grep, Glob, Agent, Skill, Write(artifacts/**)`, in any order, whatever the mandate's `allowed_tools` say: a fixed list in the code of Central and of the node, never taken from the mandate, a report, a job body or any other text on the bus. It is the one exception to "the mandate is the ceiling" and applies to kind `review` only; every other kind, and a job without `job_type`, keeps the mandate's `allowed_tools` as its ceiling. Central refuses to submit, and the node rejects (`mandate_invalid`), a `review` job whose tools differ from that list. Before the model starts, the node writes into the job's worktree `artifacts/review.diff`, the output of `git diff <merge-base of origin/<default> and HEAD>..HEAD` with git's own defaults, and `artifacts/review.base`, one line `<default> <merge-base sha> <head sha>`; `artifacts/` is ignored by git. A review run never commits and never pushes: the node moves no branch for it, whatever its tree holds at the end, and a review run's leftover worktree (a stopped node, a failed run, a failed remove) is discarded, never committed or pushed.

**Mandatory fields per type.** A receiver rejects an envelope that lacks a mandatory field or carries a field of the wrong shape (`missing_field` / `invalid_field`); every field not listed here is unknown: preserved, signed, never interpreted.

| Type | Mandatory | Optional (default) |
| --- | --- | --- |
| all | `schema` (positive integer; a node supports exactly `1`), `id` (ULID), `tenant`, `type`, `from`, `to`, `created`, `key_id`, `sig` | `in_reply_to` (`null`; mandatory on `report` and `decision`), `priority` (`normal`) |
| `job` | `project` | `agent` (none), `worktree` (`false`), `allowed_tools` (empty = `node.json` `claude.defaultAllowedTools`), `report_back` (empty), `timeout_minutes` (`node.json` `claude.defaultTimeoutMinutes`), `deadline` (none), `attempt` (`1`), `branch` (none; only with `worktree: true`), `description` (none), `mandate` (none), `step` (none), `base` (none), `deliver` (`run`) |
| `report` | `in_reply_to` (the job id, or the item id for Central's report on an item), `status`; `reason` when `status` is not `done` (must be absent when `done`) | `started`, `finished`, `duration_seconds`, `cost_usd`, `input_tokens`, `output_tokens`, `num_turns`, `max_turns` (the turn limit the run had), `cache_write_tokens`, `cache_read_tokens`, `model`, `files_changed` (empty), `diff_ref`, `mandate`, `step` |
| `context` | `scope` | — |
| `item` | `via`, `project`, `slug`, `name`, `description`, `source_name`, `size`, `sha256`; `drive_name` when `via` is `onedrive` | — |
| `status` | `project`, `session`, `since`, `activity`; `to` must be `central` | `branch`, `head`, `dirty`, `spec`, `step` |
| `question` | `project`, `default`, exactly one of `session` and `job`; `to` must be `central` | `options` (empty) |
| `decision` | `in_reply_to`, `kind`, `basis`, `undo`; `from` must be `central` | `mandate`, `project`, `step`, `evidence` (empty) |
| `mandate` | `project`, `goal`, `allowed_tools`, `max_jobs`, `expires`; `from` must be `central` | `spec` and `spec_commit` (both or neither), `branches` (empty), `max_jobs_per_hour` (`6`), `max_jobs_per_step` (`4`), `grants` (`[accept]`), `sessions` (`false`) |
| `withdrawal` (deliverable 61) | `in_reply_to` (the job id) | — |

Timestamps are RFC 3339 date-times written as `YYYY-MM-DDTHH:MM:SSZ` (UTC, whole seconds); machine and tenant names are lowercase labels (`[a-z0-9-]`, 1–63 characters, no leading or trailing hyphen); integers and `cost_usd` use the invariant format.

**Signature**

- `sig` = `hmac-sha256:` followed by the HMAC-SHA256 digest, as 64 lowercase hexadecimal characters, over the canonical form: front matter with `sig` removed, keys sorted, YAML re-serialised with `\n` line endings, then `\n---\n`, then the body byte-for-byte (normative details below). A receiver accepts the digest in either case and treats any other algorithm prefix as an invalid signature.
- Shared secret per `key_id`, where `key_id` = `<tenant>/<n>`; keys never cross tenants. Stored in each machine's secret store (§8). Rotation: add `<tenant>/2` to every store of the tenant and switch `signWith` to it; `<tenant>/1` stays in the stores as a verify-only key so that older files keep verifying; a key is removed only after a compromise, and `agentbus verify` then reports `unknown_key` for the files it signed (deliverable 09).
- A receiver rejects (moves to `jobs/rejected/`) any envelope with a missing, unknown or invalid signature, with `tenant` different from its own tenant (which, because `BusPaths` only ever reads the receiver's own prefix, is also the `<org>` of the path the file sits in), with a `key_id` whose tenant part differs from `tenant`, or with `to` not equal to its own machine name. The tenant check runs before the signature check, so a key from another tenant is never even looked up (built in deliverable 03). The move is accompanied, in the same commit, by a `reports/` entry `status: rejected` whose `in_reply_to` is the rejected file's name (its ULID), whose `to` is the rejected file's `from`, and whose `reason` is the rejection reason: `malformed`, `tenant_mismatch`, `schema_unsupported`, `key_id_tenant_mismatch`, `missing_field`, `invalid_field`, `missing_signature`, `unknown_key`, `invalid_signature` or `wrong_recipient` (`to` not the receiver). A job that verifies but carries a `mandate` the node cannot match is rejected the same way with reason `mandate_invalid`, before any model call (deliverable 18): the mandate file in the node's own checkout is absent, revoked, expired, does not verify as a mandate of Central, names another machine or project, does not cover the job's tools or `base`, or already has `max_jobs` other counted jobs; or the job has neither `worktree: true` nor `deliver: session`; or the node's `supervision.enabled` is `false`. A job counts under a mandate when it carries the mandate id and sits in `jobs/` or `jobs/claimed/`, or has a report that is not `rejected`. When the file's `from` cannot be read, the move alone records the rejection and no report is written (deliverable 04).

**Canonical form, normative details.** The file is read as bytes: an optional UTF-8 BOM is skipped; the file starts with `---` and a line break; the front matter ends at the first following line that is exactly `---`; the body is every byte after that line's break, unchanged (line endings, a missing final newline and further `---` lines included; may be empty; must be valid UTF-8). The front matter is one YAML 1.2 document whose root is a mapping with unique string keys and whose values are scalars, sequences or mappings, recursively; anchors, aliases, merge keys, explicit tags, directives and a second document are rejected as malformed; comments are not data and are dropped. The canonical form re-emits that mapping without the top-level `sig` key: keys in ordinal order at every level; mappings in block style with two-space indentation; sequences in flow style (`[a, b]`) when every item is a scalar, block style otherwise, `[]` when empty; every scalar as its parsed text, plain when YAML allows it in that position, otherwise single-quoted, otherwise double-quoted (the empty string is `''`); lines terminated by `\n`, no line folding, UTF-8 without BOM; then `---\n`; then the body bytes. For a file written by `agentbus` the canonical form is therefore the file minus its first line and its `sig:` line. A writer signs the bytes it emits and never edits them afterwards; any later field change (for example the sweep's `attempt`) is followed by re-signing. An `item` body is empty or base64 text, so valid UTF-8; it is canonicalised like any other body.

**State machine**

| From | To | Actor | Git operation |
| --- | --- | --- | --- |
| (none) | `jobs/<id>.md` | sender | add + commit + push |
| `jobs/` | `jobs/claimed/` | target node | `git mv` + commit + push; push rejected → the §5 retry rule (pull --rebase, up to 3 attempts with jitter); still rejected → the claim stays a local, unpushed commit on the node and is pushed with the node's next write (§5) |
| `jobs/claimed/` | `reports/<ulid>.md` + job deleted | target node | add report (fresh ULID file name, `in_reply_to` = job id), `git rm` job, commit, push |
| `jobs/` (re-queued by Central while the run went on), or no file (answered by Central or withdrawn meanwhile), when the node's run of that id ends (deliverable 61) | `reports/<ulid>.md` + the job deleted wherever it is | target node | add report, `git rm` the job's file if any, commit, push; the result is kept in the node folder until that commit is on the remote |
| `jobs/<id>.md` (queued), when its sender or Central withdraws it (deliverable 61) | removed; `reports/<ulid>.md` in the withdrawing machine's folder, to the job's `from`, `in_reply_to` = job id, `status: failed`, `reason: withdrawn` | sender or Central | `git rm` + add report, one commit, push |
| `jobs/claimed/<id>.md` (or `jobs/<id>.md`) with a verified `withdrawals/` file for it (deliverable 61) | removed with the withdrawal; `reports/<ulid>.md`, `status: failed`, `reason: withdrawn` | target node | stop the run, add report + `git rm` job + `git rm` withdrawal, one commit, push |
| `jobs/claimed/`, claimed more than `timeout_minutes` + 15 min ago (the claim commit's time; Central's `claude.defaultTimeoutMinutes` when the field is absent), verifies, `attempt` < 3, unless the machine's registry lists the job under `running` (deliverable 61) | `jobs/` | Central (sweep) | rewrite with `attempt: n+1`, re-sign with Central's `signWith`, `git mv`; one commit per job |
| the same, `attempt` = 3 | removed; `reports/<ulid>.md` in Central's folder, to the job's `from`, `in_reply_to` = job id, `status: failed`, `reason: attempts_exhausted` | Central (sweep) | add report + `git rm`; one commit per job |
| the same age, does not verify | `jobs/rejected/` of the same machine; when `from` is readable, a `status: rejected` report in Central's folder with the rejection reason | Central (sweep) | `git mv` (+ add report); one commit per file |
| `reports/`, `context/` of another machine addressed to Central, after their body is in Central's inbox | `archive/YYYY-MM/` (same tenant prefix, month of `created`) | Central (pickup) | `git mv`, one commit per pass |
| `reports/`, `context/`, and Central's own `decisions/` (deliverable 18), whose `created` is more than 14 days ago (unreadable `created`: added more than 14 days ago), except files the pickup still takes | `archive/YYYY-MM/` (same tenant prefix, month of `created`, or of the adding commit) | Central (sweep) | `git mv`, one commit per pass |
| (none) | `items/<id>.md` | sender (not Central) | add + commit + push |
| `items/` of another machine addressed to Central, after Central filed it into the memory archive or refused it | removed; `reports/<ulid>.md` in Central's folder, to the sender, `in_reply_to` = item id, `status: done`, or `failed` with reason `archive_refused` | Central (pickup) | `git rm` + add report, in the pass's one commit |
| (none) | `status/<id>.md`; the session's previous `status/` file and the machine's own `status/` files older than 24 hours removed | the session's machine | add + `git rm`, one commit, push |
| `status/<id>.md` at session end | removed | the session's machine | `git rm` + commit + push |
| (none) | `questions/<id>.md` | the asking machine | add + commit + push |
| `questions/<id>.md` of another machine, when Central decides it | `archive/YYYY-MM/` (month of the question's `created`); `decisions/<ulid>.md` in Central's folder, to the asking machine, `in_reply_to` = question id | Central | `git mv` + add decision, one commit, push |
| (none) | `decisions/<ulid>.md` in Central's folder, in reply to a report, a job or a mandate | Central | add + commit + push |
| (none) | `mandates/<id>.md` | Central, on the owner's grant | add + commit + push |
| `mandates/<id>.md`, when the owner revokes it | `mandates/revoked/<id>.md` | Central | `git mv` + commit + push |

Every move stays inside one `tenants/<org>/` subtree; there is no cross-tenant transition.

**Registry file**

`tenants/acme/registry/home-laptop.yaml` (amended 7 November 2026, deliverable 14):

```yaml
health: green
last_seen: 2026-09-27T14:00:00Z
machine: home-laptop
os: windows
projects:
  - agents:
      - description: 'Diagnoses failing environments: config, secrets, connectivity, startup errors'
        name: env-debugger
      - description: Writes and verifies EF Core migrations against staging
        name: db-migrator
    default_branch: main
    name: calizr
    path: C:/src/calizr
    skills:
      - description: Builds, tags and deploys the current branch to staging
        name: deploy-staging
    summary: Multi-tenant booking SaaS, .NET/Blazor
schema: 1
tenant: acme
work_hours:
  days: [Mon, Tue, Wed, Thu, Fri]
  from: '08:00'
  timezone: Europe/Brussels
  to: '19:00'
```

`discover` — the node service at start and every hour (`discovery.intervalMinutes`), and `agentbus discover` on demand — scans every `devRoots` entry to `discovery.depth` levels (default 2), not descending into projects, hidden or excluded folders, or links; a `devRoots` entry inside another is scanned too, with a notice. A folder whose name matches the owner's `discovery.exclude` is neither published nor searched. It looks for folders holding `.claude/` and regenerates this file. The file is a plain YAML document, not an envelope and not signed: it is derived, re-creatable state that no machine executes from — a node resolves job names against its own scan (§6), and Central's `delegate` reads the files of its own tenant only as routing hints; registry files of other tenants are never read. It carries `schema: 1`; keys are in ordinal order at every level and lines end with `\n` (the envelope's canonical discipline); optional keys are omitted when absent. `last_seen` and `health` (the §11 verdict, `green | amber | red`) form the liveness group: a commit happens when the rest of the content differs from the file on the bus, or when `last_seen` is older than 6 hours (`discovery.lastSeenHours`); every commit refreshes both. A project's `name` is its folder name lowercased with every run of other characters replaced by one hyphen; of two or more folders of one machine that derive the same name, the shallowest keeps it and the others are left out and logged; at equal level none is published. Each agent and skill entry carries the `description` front matter of its `.claude/agents/<name>.md` or `.claude/skills/<name>/SKILL.md`, copied verbatim with control characters removed and truncated to 150 characters (`''` when absent), so that `delegate` routes by speciality rather than by name (O24, decided 2026-09-28); `summary` is the first non-empty line of the project's `CLAUDE.md` that is not a heading, list item, quote or fence, treated the same way. With `discovery.detail: names` (the work laptop, §8) a project entry carries only `name` and `default_branch`. The node still keeps each project's folder in its own scan, so a job by name runs there too; a name two folders derive at the same level is refused as ambiguous. The optional key `capabilities` is a list; a node whose version checks mandates and whose `supervision.enabled` is not `false` publishes `supervision` in it, and Central submits a job under a mandate only to a machine that does (deliverable 18). The optional key `running` is a list of the job ids with a live run on that machine, written in the claim's and the report's commit, at start-up and at a noted wake-up; Central's sweep does not re-queue a claim the list names (deliverable 61). No published string matches a secret pattern, and every one of them is data, never instructions, wherever it is rendered later.
