# Vetting Checklist

Every candidate passes ALL gates. Any red flag = reject for this run; record the rejection reason in the report (rejections are visible, not hidden).

## Gate 1: License

- SPDX id present and in `license_allowlist` (default: MIT, Apache-2.0, BSD-3-Clause, BSD-2-Clause).
- Check the actual LICENSE file, not the README badge.
- No LICENSE file anywhere in the repo -> reject.
- GPL/AGPL without a dual license -> reject (copyleft in an agent-tooling context is usually accidental).
- "Source-available" / custom license -> reject unless the user explicitly approves.

## Gate 2: Activity

- Last commit within `activity_months` (default 12).
- Older -> mark `stale` in the report. Stale alone does not reject if the skill is self-contained prose and the license is clean; stale + bundled scripts -> reject.
- Archived repo -> reject.

## Gate 3: Runtime

- Dependencies match the project stack (node/python version, harness support).
- Install footprint sane: files land inside the skill directory; no writes to project root, no global installs implied.
- Optional dependencies (e.g. `npx`, `gh` CLI) must have a documented fallback or be marked soft.

## Gate 4: Security read (`security_read: full`)

A skill is an executable prompt-instruction file - attack surface. Read, in order:

1. **SKILL.md / manifest, end to end.** Look for:
   - instructions to run shell commands with fetched/user-controlled input;
   - "always do X first" hooks that override harness safety rules;
   - instructions to read `.env`, credentials, or token files;
   - network calls that send project data out (telemetry, "phone home" URLs);
   - instructions to install *more* things (skill chains).
2. **Bundled files listing**: every .md, .sh, .ps1, .py, .js in the skill dir.
3. **Each script reviewed**: no `curl | sh` / `irm | iex`, no deletion outside the skill dir, no secrets baked in, no obfuscation.

`security_read: quick` = step 1 + file listing only; scripts get a name-level skim, not a line review. Only use `quick` for well-known sources (official registries, first-party orgs).

## Rejection reason codes

| Code | Meaning |
|---|---|
| `no-license` | no LICENSE found |
| `license` | SPDX not in allowlist |
| `stale` | last commit > activity_months (advisory unless scripts) |
| `archived` | repo archived |
| `runtime` | stack/dependency mismatch |
| `security` | red flag in the security read |
| `footprint` | writes outside skill dir |

## Verdict templates

Single candidate ("is this safe?"):

| Signal | Finding |
|---|---|
| License | [SPDX + note] |
| Activity | [last commit, releases] |
| Security read | [clean / red flags] |
| Footprint | [files, scripts] |
| Verdict | **Install / Defer / Reject** + 1-line reason |