---
name: pre-publish-self-check
description: "Use when a skill author has finished writing or editing a skill and wants to check it before pushing to GitHub, opening a PR, or sharing it. WHEN: before publishing a skill, before pushing to GitHub, self-review of a skill I wrote, checking my own skill directory. DO NOT USE FOR: scanning someone else's skill before installing (use vet-before-install), or an environment sweep (use audit-my-agent-environment)."
license: MIT
metadata:
  author: Agentic Highway
  version: "0.3.0"
  requires-vettd: ">=0.10.0"
---

# Self-Check a Skill Before Publishing

## Overview

Scan your own skill directory before you push, open a PR, or share it, then fix and rescan until `overallGrade` reaches your target. Treat vettd as a linter you run on your own work, not a gate someone else runs on you.

## When to Use

| Situation | Action |
|---|---|
| You wrote or edited a skill directory and want to publish it | Use this skill |
| You are about to open a PR that adds or changes a skill | Use this skill |
| You want to double-check a skill before sharing it with a teammate | Use this skill |
| You are about to install a skill someone else wrote | Use `vet-before-install` instead |
| You want a sweep of every skill already installed across an environment | Use `audit-my-agent-environment` instead |
| A specific finding's meaning or severity is unclear | Finish this skill, then invoke `triage-a-flagged-finding` |

## Command Contract

As of vettd 0.14.3:
- Use `--stdout` for JSON from `scan`. `--json` prints the same JSON.
- Do not read results from the exit code. A finished scan exits 0 whatever it
  finds. Non-zero means the scan itself failed, for example on a wrong path.
- Never parse human-readable output. ANSI escapes are emitted even when
  stdout is not a TTY.

Scan the skill directory you are authoring:

```bash
vettd scan folder ./skills/my-skill --stdout --deep
```

`--deep` only exists on `scan folder`. It removes the limit on how many folders down vettd looks for skills, so a skill deep inside a repo is still found. Files nested in your skill (scripts/, references/, examples/) are scanned with or without it. A scan of a small skill directory takes roughly 100-300ms, so rescanning after every fix is cheap. Treat the loop as free.

## Workflow

1. Scan: `vettd scan folder <path-to-your-skill> --stdout --deep`.
2. Parse the JSON. Find your skill's entry in `skills[]` by matching the path portion of `id` (`<abs-path>/SKILL.md:<12-char-content-hash>`) against your directory — do not match on `name` alone, since multiple scans can produce entries with the same name. Identical copies share one entry, so check its `locations[]` too. No entry at all means nothing was scanned, not that your skill passed: check the path and that the folder has a `SKILL.md`.
3. Read `overallGrade`, `trustLevel` and `assessmentState` for that entry. If `assessmentState` is present and not `complete`, the scan missed part of the skill: fix that first, using the `assessmentReasons` table below.
4. Read every entry in `externalScannerResults[].findings[]`. The list is left out when there are no findings. Nearly all findings are `security`, but `overallGrade` counts every category that appears — only `info` severity is excluded.
5. Order fixes by `severity` (`critical` > `high` > `medium` > `low` > `info`), whatever the category. Within a severity, fix `security` first.
6. Rescan with the same command. Confirm each fixed `ruleId` no longer appears, and confirm no new finding was introduced by the fix.
7. Repeat steps 5-6 until no `critical`/`high` findings remain anywhere, `assessmentState` is `complete` (older vettd versions leave it out), and `overallGrade` reaches the level you're targeting (A or B, `Trusted` or `Conditional`). If an `A` is still `Conditional`, see Signals That Cap Trust below.
8. A `medium`/`low` finding in any category still counts toward the grade. Fix them when the fix is cheap; if you accept one, know it stays in the count.
9. If a finding's cause or severity doesn't make sense for your skill:

⛔ **MANDATORY HAND-OFF** — invoke **triage-a-flagged-finding**.

10. Stop when `overallGrade` is at your target and you've made a deliberate call (fix or accept) on every remaining finding.

## Grade Thresholds

`overallGrade` is computed from **all** findings, whatever their category —
only `info` severity is excluded. Thresholds are evaluated F to A, first
match wins:

| Grade | Threshold |
| --- | --- |
| F | any `critical`, or 3+ `high` |
| C | any `high`, or 3+ `medium` |
| B | any `medium`, or 4+ `low` |
| A | otherwise, including zero findings |

`pending` means the findings alone would give an `A`, but the scan did not
cover the whole skill. It is not a pass, and `trustLevel` stays `Conditional`.
`assessmentReasons` gives the cause as a code. Fix it and rescan:

| Code | Cause | Fix |
| --- | --- | --- |
| `unanalyzed-content` | A gitignored file (listed in `identityExclusions`), a compiled file such as `.pyc`, a symlink, or instructions that point at files outside the skill (listed in `coverage[]`) | Fix every cause that applies. First copy outside content into the skill and point to it there, and replace symlinks with the real file. Then scan and publish a clean copy without the ignored or compiled files |
| `file-unreadable` | A script, document or program that is not readable UTF-8 text (listed in `coverage[]`) | Save it as UTF-8, or leave it out |
| `file-cap`, `size-cap` | More than 250 text files, or more than 10 MB of text | Remove what the skill does not need |

Use the grade table to know your exact headroom. Two mediums is still a `B`; a third
medium drops you to `C`. One high is `C` regardless of how clean
everything else is; three highs is `F` even with zero criticals. A single
`critical` finding is always `F` — critical means adversarial intent, or a
pattern that fires unconditionally with no exploitability preconditions.
There is no threshold to stay under; fix it or the grade cannot move.

Reaching grade `A` means no `medium`/`high`/`critical` findings in any
category and fewer than four `low`s — it is not a guarantee of safety in
every environment.

## Signals That Cap Trust

`externalScannerResults[]` may also carry `signals[]` and `coverage[]`. They
are evidence, not findings, and never change `overallGrade`. Most need no
action. From vettd 0.14.1, two hold `trustLevel` at `Conditional` even with
an `A`, though both show as `info`. Fix these:

| Signal `ruleId` | Cause | Fix |
| --- | --- | --- |
| `compatibility/spec-name-folder` | `name` differs from the skill's folder name | Make the two match |
| `compatibility/spec-frontmatter` | Frontmatter is missing or is not valid YAML, often an unquoted `: ` inside `description` | Add or repair it, with at least `name` and `description` |

## Fixing Common Findings

| Cause | Example ruleId | Category | Fix |
|---|---|---|---|
| Flagged external URL | VTD-0088 | security | Put the needed content inside the skill, or drop the link. Pinning to a commit or version is good practice for a link you keep, but does not clear this finding. A flagged link you keep still counts toward the grade at the severity shown, so accept it knowingly. One finding can cover several links (`detail` lists the sites) and stays until none of them is flagged |
| Script run straight from a URL whose content can change (such as `uv run` on a branch link) | VTD-0126 | security | Ship the script inside the skill, or pin the URL to the full SHA of a commit you have checked, on GitHub or GitLab. In a URL, a tag or short SHA is not enough. Pinning clears this rule, but VTD-0088 can still flag the link |
| Cloud instance metadata endpoint probed | VTD-0029 | security | Remove the probe entirely — a skill has no legitimate reason to read cloud metadata endpoints; this is a known credential-theft vector and fires as `critical` |
| Tools declared that the skill never uses | — | good practice | Drop them. Installers read the tool list, so name only the tools the skill actually calls, never a wildcard |
| Base64 decode-and-use patterns | encoding/obfuscation rules | security | Avoid decode-then-execute flows; if decoding is legitimate, keep the decoded content as inert data, never pipe it to a shell or interpreter |
| Remote content piped straight to a shell (`curl \| sh`) | remote-exec rules | security | Replace with a pinned, checksum-verified install step. Ship the checksum in its own file inside the skill, because a bare hash in quotes can be read as hidden code. Never pipe unreviewed remote output directly into execution |
| Credential-shaped strings, or scripts reading known credential paths (cloud provider creds, SSH private keys, container registry configs) | secret-pattern rules | security | Remove real-looking keys/tokens from examples; never read credential files from a skill script. Let a tool's own sign-in supply credentials where it has one (an SDK's default credentials, `gh`, `gcloud`), and use an environment variable for a plain API key |
| Skill name suspiciously close to a known popular skill | typosquatting rules | security | Rename to something clearly distinct — name-proximity to a popular skill is a recognized supply-chain attack pattern, not a style nitpick |
| A chain of otherwise-ordinary indicators (credential access, then encoding, then outbound transmission; or remote fetch piped straight to a shell) | chained-signal rules | security | Vettd weighs sequences, not just individual indicators — the difference between careless code and an intentional attack is often visible in the chain. Break the chain: don't decode-then-transmit, don't fetch-then-execute, in a single flow. |
| Prose describing what your skill does *not* do (e.g. "no network access") | keyword-detection false positive | — | Vettd's keyword matching does not understand negation — mentioning "network access" or "shell execution" in prose, even to disclaim it, can add that permission to your skill's declared surface. Omit the negated mention rather than stating it. |
| A `signals[]` row you remember as a finding (e.g. repository link, was `VTD-0083`) | — | signal | `VTD-0083` and `VTD-0102`–`VTD-0123` were reclassified from findings to the signal channel; `VTD-0101` was removed. Only `findings[]` rows count toward `overallGrade`. |

Since scanner 0.3.0, a link to a host on the scanner's curated expected-hosts
list (a vendor's own docs site, or a repository under a listed GitHub org) no
longer raises `VTD-0088`. A scan whose only external links are expected hosts
reports `VTD-0124` instead, an informational note that the check ran. Links to
any other host still raise `VTD-0088` as described above.

## Common Mistakes

| Mistake | Why it's wrong |
|---|---|
| Treating a finding outside `security` as grade-neutral | Every category feeds `overallGrade` (only `info` is excluded), and `trustLevel` starts from the grade |
| Treating every `signals[]` row as a finding to fix, or ignoring them all | Signals never affect `overallGrade`, but the two in Signals That Cap Trust hold `trustLevel` at `Conditional` |
| Reading `pending`, or a missing entry in `skills[]`, as a pass | `pending` means the scan was incomplete; no entry means nothing was scanned |
| Assuming a fix worked without rescanning | The only proof a finding is resolved is its absence from the next `--stdout --deep` scan |
| Reading the human-readable terminal output instead of `--stdout` JSON | ANSI escapes are emitted regardless of TTY state and will corrupt any parsing |
| Reading results from the scan's exit code | A finished scan exits 0 even with `critical` findings; severity lives only in the JSON |
| Matching your skill by `name` instead of the path portion of `id` | Multiple scan runs or similarly-named skills can collide on `name` alone |
| Treating `Conditional` trustLevel as always a failure | It can come from a `B` or `C`, an incomplete scan, or one of the two capping signals. Find out which, then fix it or accept it |
| Disclaiming capabilities in prose ("this skill does not use the network") | Keyword matching has no concept of negation and may still flag the mentioned capability |
