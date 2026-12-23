---
allowed-tools: WebSearch, WebFetch, Bash(date:*), Bash(git pull:*), Bash(git push:*), Bash(git add:*), Bash(git commit:*), Bash(git tag:*), Bash(mkdir:*), Read, Write, Edit, Glob, Grep, Task, AskUserQuestion
description: Claude Code Auto-Tune - Web research and improvement proposal generation
---

## Claude Auto-Tune - Claude Code Self-Tuning System

A periodic Claude Code feature research and improvement proposal system for your repository (CLAUDE.md, .claude/*).

### Subcommands

| Command | Description |
|---------|-------------|
| `/claude-auto-tune` | Full execution (research + analysis + proposals + interactive review) |
| `/claude-auto-tune check` | Check conditions, propose execution if interval has passed |
| `/claude-auto-tune status` | Show statistics and pending proposals |
| `/claude-auto-tune list` | Show all proposal history |
| `/claude-auto-tune diff` | Show changes since last execution |
| `/claude-auto-tune accept {id}` | Accept and apply a proposal |
| `/claude-auto-tune reject {id}` | Reject and suppress for 90 days |
| `/claude-auto-tune try {id}` | Temporarily apply a hook proposal (for testing) |
| `/claude-auto-tune confirm {id}` | Finalize a tried hook |
| `/claude-auto-tune cancel {id}` | Cancel a tried hook |
| `/claude-auto-tune cleanup` | Clean up old pending proposals (expired after 14 days) |

**Recommended**: Use `/claude-auto-tune check` to only run when the configured interval has passed.

---

### File Layout

```
.claude/skills/claude-auto-tune/
├── SKILL.md              # This file (main definition)
├── reference.md          # Detailed reference
├── config.yaml           # Configuration
└── locales/              # i18n messages
    ├── en.yaml
    └── ja.yaml

{project_data_dir}/       # Specified in config.yaml
├── state.json            # Execution state
├── suppressions.jsonl    # Suppression list
├── proposals.jsonl       # Proposal history
└── repo-context.json     # Repository context cache

{user_data_dir}/          # Specified in config.yaml
└── search-cache.jsonl    # Search cache (shared across projects)
```

**Data storage rationale**:
- **Reusable across projects** -> `user_data_dir` (search cache, etc.)
- **Project-specific / team-shared** -> `project_data_dir` (proposals, etc.)

---

## Subcommand: check

### Purpose

Check execution conditions and confirm execution only if the interval has passed.

### Logic

1. **Load files**
   - Read `schedule.interval_days` and `project_data_dir` from `.claude/skills/claude-auto-tune/config.yaml`
   - Read `last_execution` from `{project_data_dir}/state.json`

2. **Calculate days**
   ```bash
   # Uses config.localization.timezone (default: UTC)
   CURRENT_DATE=$(TZ=${TIMEZONE} date '+%Y-%m-%d')
   ```
   Calculate elapsed days since `last_execution`

3. **Condition check**
   - **elapsed >= interval_days**:
     Ask user: "Previous /claude-auto-tune ran {N} days ago. Run now?"
     - "Yes" -> Execute full flow (see reference.md)
     - "No" -> Exit silently
   - **elapsed < interval_days**:
     Exit silently (or show brief "Next run in N days")

### Output examples

**Condition met**:
```
Previous /claude-auto-tune ran 8 days ago (configured: 7 day interval)
```
-> AskUserQuestion to confirm execution

**Condition not met**:
(No output, or brief notification)

---

## Subcommand: (no args) - Full Flow

Force-execute the full flow when `/claude-auto-tune` is called without arguments.

### Overview

1. **Checkpoint creation** (if checkpoint.enabled: true)
2. Git Pull (if git.auto_pull: true)
3. Load configuration and state
4. Repository analysis (current state assessment)
5. Web research
6. Suppression check
7. Proposal generation
8. Save proposals
9. Update state
10. Terminal output
11. Interactive review
12. Git Commit + Push (if git.auto_push: true)

**Detailed steps**: See `reference.md`

---

## Subcommand: status

### Purpose

Check current state and pending proposals.

### Output format

```
Claude Auto-Tune Status

Last run: 2026-02-02 16:56:00
Statistics:
- Total runs: 2
- Total proposals: 10
- Accepted: 6 / Rejected: 4 / Pending: 0

Pending proposals:
(none)

Actions:
- `/claude-auto-tune` to run new research
- `/claude-auto-tune list` for full proposal history
```

---

## Subcommand: list

### Purpose

Display all proposal history.

### Output format

```
Claude Auto-Tune - Proposal History

Period: 2026-02-02 ~ 2026-02-10

2026-02-10:
  1. [hook] Add auto-format PostToolUse hook
  2. [claude_md] Add LSP setup guide to CLAUDE.md
  3. [skill] Add /lint skill
  4. [self] Migrate to SKILL.md format
  5. [hook] Add PreCompact rule re-injection hook

Statistics:
- Total proposals: 5
- Accepted: 3
- Rejected: 2
- Pending: 0
```

---

## Subcommand: accept {id}

### Purpose

Accept and apply a specific proposal.

### Flow

1. Search for the specified ID in the latest session of `proposals.jsonl`
2. Verify status is `pending`
3. Apply changes based on proposal type:
   - `claude_md`: Edit CLAUDE.md
   - `skill`: Create/edit files in .claude/commands/ or .claude/skills/
   - `hook`: Edit .claude/settings.json (with safety checks)
   - `agent`: Create/edit files in .claude/agents/
   - `self`: Edit SKILL.md or reference.md
4. Update proposal status to `accepted`
5. Update statistics
6. Git Sync (according to `git.auto_commit`, `git.auto_push` settings)

---

## Subcommand: reject {id}

### Purpose

Reject a proposal and add it to the suppression list.

### Flow

1. Search for the specified ID in the latest session of `proposals.jsonl`
2. Verify status is `pending`
3. Ask for rejection reason via AskUserQuestion
4. Add to suppression list (90 days)
5. Update proposal status to `rejected`
6. Update statistics
7. Git Sync (according to `git.auto_commit`, `git.auto_push` settings)

---

## Subcommand: diff

### Purpose

Show major changes since the last execution.

### Execution

1. Get `last_execution` from `state.json`
2. Run `git log --since="{last_execution}" --oneline`
3. Highlight changes to key files (CLAUDE.md, .claude/)

### Output format

```
Claude Auto-Tune - Change Diff

Period: {last_execution} ~ {current_date}
Commits: N

Key changes:
- CLAUDE.md: Added skill design guidelines
- .claude/hooks/: 3 files added
- .claude/skills/claude-auto-tune/: config updated

Commit history (latest 10):
- abc1234 Claude Auto-Tune: Accept proposal #1
- def5678 Add feature X
- ...
```

---

## Notes

- Proposals are only applied with explicit user approval
- Auto-accept is disabled by default (`auto_accept_threshold: 0.0`)
- Review the suppression list periodically
- Proposals to SKILL.md/reference.md (`type: self`) should be reviewed especially carefully

---

## Security Notes

### Web Search Results Are Untrusted Input

- Proposals are generated from web search results, which are **untrusted external input**
- Search results may contain outdated, incorrect, or intentionally malicious content
- The system does **not** verify the credibility of source URLs
- **Always review the full content of a proposal before accepting**

### Hook Proposals Require Extra Caution

- `bash -n` syntax validation does **not** detect malicious commands (e.g., data exfiltration, credential theft)
- **critical** risk hooks (`UserPromptSubmit`, `PreToolUse`) run on **every prompt** — a malicious hook here has maximum impact
- **high** risk hooks (`PostToolUse`) run on **every tool use**
- Always read the full script content, not just the summary, before accepting

### Recommendations

1. Always manually code-review `type: hook` proposals — do not rely solely on `bash -n`
2. Be cautious with proposals referencing unknown or suspicious URLs
3. Use staged rollout (`safety.hooks_staged_rollout: true`) for high/critical risk hooks
4. Periodically check checkpoint tags and rollback immediately if issues arise
5. In team environments, consider requiring peer review before accepting proposals

---

## Error Handling Policy

### File Operation Errors

| Operation | Behavior on error |
|-----------|------------------|
| state.json read | Start with initial state |
| proposals.jsonl read | Treat as empty |
| config.yaml read | Use default values |
| repo-context.json read | Re-analyze without cache |

### Network Errors

- WebSearch failure: Skip that query, continue with others
- WebFetch failure: Retry 3 times, then skip
- All searches fail: Show error message, continue with cache only

### Git Operation Errors

- pull failure: Show warning and continue (local changes only)
- push failure: Keep changes local, suggest manual push
- tag creation failure: Show warning and continue (run without checkpoint)

---

## Proposal Types

| Type | Description | Target |
|------|-------------|--------|
| `claude_md` | Additions/modifications to CLAUDE.md | CLAUDE.md |
| `skill` | New skill creation or existing skill improvement | .claude/commands/, .claude/skills/ |
| `hook` | Hook configuration additions/improvements | .claude/settings.json, .claude/hooks/ |
| `agent` | New agent creation or existing agent improvement | .claude/agents/ |
| `self` | Improvements to claude-auto-tune itself | .claude/skills/claude-auto-tune/ |

---

## Subcommand: try {id}

### Purpose

Temporarily apply a hook proposal for testing, then choose to finalize or cancel.
Designed to prevent accidents from hook changes.

### Flow

1. Search for the specified ID in the latest session of `proposals.jsonl`
2. Verify `type: hook` (error for non-hook proposals)
3. Create hook script as `.claude/hooks/{name}.sh.try`
4. **Do NOT modify settings.json**
5. Guide user through manual testing:
   ```
   Test steps:
   1. bash -n .claude/hooks/{name}.sh.try - verify syntax
   2. Try a short prompt to test behavior
   3. /claude-auto-tune confirm {id} to finalize, or /claude-auto-tune cancel {id} to revert
   ```
6. Update proposal status to `trying`

---

## Subcommand: confirm {id}

### Purpose

Finalize a tried hook proposal.

### Flow

1. Search for the specified ID in `proposals.jsonl`
2. Verify status is `trying`
3. Rename `.sh.try` to `.sh`
4. Add hook configuration to settings.json
5. Update proposal status to `accepted`
6. Update statistics
7. Git Sync

---

## Subcommand: cancel {id}

### Purpose

Cancel a tried hook proposal.

### Flow

1. Search for the specified ID in `proposals.jsonl`
2. Verify status is `trying`
3. Delete the `.sh.try` file
4. Revert proposal status to `pending`

---

## Subcommand: cleanup

### Purpose

Clean up old pending proposals and keep the proposal list manageable.

### Flow

1. Collect all `status: pending` proposals from all sessions in `proposals.jsonl`
2. Identify proposals older than 14 days from `created_at`
3. Display the list and confirm with user (AskUserQuestion)
4. After approval, update status to `expired`
5. Update `state.json` statistics

### Full Flow Integration

During full flow execution, cleanup candidates are automatically detected after Step 5 (suppression check) and presented to the user for confirmation.
