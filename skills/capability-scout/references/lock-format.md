# Lock File Format

Path: value of `lock_file` in config (default `.agents/skills.lock.json`, relative to project root). Machine-readable JSON; the next scout run parses it instead of scraping directories.

## Schema

```json
{
  "version": 1,
  "skills": [
    {
      "name": "django-security",
      "class": "skill",
      "source": "github.com/affaan-m/ecc",
      "ref": "a1b2c3d",
      "license": "MIT",
      "installed": "2026-12-30",
      "purpose": "need Django security review patterns",
      "origin": "install"
    }
  ],
  "_scout_stats": {
    "proposals_made": 5,
    "proposals_accepted": 5,
    "proposals_rejected": 0,
    "last_verdict": "accepted"
  }
}
```

## Fields

| Field | Required | Notes |
|---|---|---|
| `name` | yes | destination directory name under `.agents/skills/` |
| `class` | yes | `skill` \| `mcp` \| `plugin` |
| `source` | yes | repo URL or registry id |
| `ref` | yes | commit sha or tag at install time (freshness audit anchor) |
| `license` | yes | SPDX id that passed Gate 1 |
| `installed` | yes | ISO date |
| `purpose` | yes | the capability it covers (from Step 1) |
| `origin` | no | `install` (scout installed it) \| `manual` (user added it, scout recorded) \| `preexisting` (found in inventory) |

## Rules

- Append-only per install; never rewrite existing entries except `_scout_stats`.
- Duplicate `name`: update the entry, bump `installed`, keep history in git (the lock file is committed).
- `_scout_stats` updates on every propose-mode decision: `proposals_made`++, then `accepted`/`rejected`, `last_verdict` = newest outcome.
- Learning trigger: `proposals_accepted >= 5` AND `last_verdict == "accepted"` AND no rejection in the trailing streak -> recommend `auto` once per report cycle. Reset the streak counter on recommendation (accepted or dismissed).
- `origin: preexisting` entries are written by the inventory pass when the lock file is missing and skills are found on disk - they backfill history without claiming installs.