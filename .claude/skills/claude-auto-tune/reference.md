# Claude Auto-Tune Reference

Refer to SKILL.md for an overview. Consult this file when detailed step-by-step instructions are needed.

---

## Full Execution Flow (Detailed)

### Step 0: Checkpoint Creation

**Condition**: `config.yaml` has `checkpoint.enabled: true`

```bash
# Uses config.localization.timezone
CHECKPOINT_TAG="${checkpoint.prefix}-$(TZ=${TIMEZONE} date '+%Y%m%d-%H%M%S')"
git tag "$CHECKPOINT_TAG"
```

**Output example**:
```
Checkpoint created: claude-auto-tune-checkpoint-20260203-120000

Rollback command:
  git checkout claude-auto-tune-checkpoint-20260203-120000
```

### Step 1: Git Pull (Optional)

**Condition**: `config.yaml` has `git.auto_pull: true`

```bash
git pull --rebase
```

**Note**: If `auto_pull: false` (default), this step is skipped

### Step 2: Load Configuration and State

**Files to load**:
- `.claude/skills/claude-auto-tune/config.yaml` - Configuration
- `{project_data_dir}/state.json` - Execution state
- `{project_data_dir}/suppressions.jsonl` - Suppression list

* `{project_data_dir}` is the path specified in config.yaml's `project_data_dir`
* `{user_data_dir}` is the path specified in config.yaml's `user_data_dir` (for search cache)

**Date retrieval**:
```bash
# Uses config.localization.timezone (default: UTC)
CURRENT_DATE=$(TZ=${TIMEZONE} date '+%Y-%m-%d')
CURRENT_TIME=$(TZ=${TIMEZONE} date '+%H:%M:%S')
CURRENT_DATETIME=$(TZ=${TIMEZONE} date '+%Y-%m-%dT%H:%M:%S')
```

### Step 3: Repository Analysis (Current State Assessment)

**Purpose**: Understand the repository's current state before web research and derive targeted search queries

#### 3.1 Context Cache Check

**Cache file**: `{project_data_dir}/repo-context.json`

1. Check if cache file exists
2. If exists, check whether `generated_at` + `ttl_days` (from `cache.repo_context_ttl_days`) is still in the future
3. **Cache valid**: Load cache, skip to Step 3.3
4. **Cache invalid or missing**: Proceed to Step 3.2

#### 3.2 Repository Analysis Execution

**Analysis targets**:

0. **README.md** (read first)
   - Repository purpose and use case
   - Key features
   - Technologies and dependencies

1. **CLAUDE.md**
   - Rules that may be outdated
   - Undocumented patterns (divergence from actual usage)
   - Areas for improvement

2. **Directory structure** (for repository type classification)
   ```bash
   ls -la .claude/commands/
   ls -la .claude/skills/
   ls -la src/
   ```

3. **Skills (.claude/commands/*.md, .claude/skills/*/)**
   - Duplicate processing
   - Common patterns that could be consolidated
   - Areas for improvement

4. **Agents (.claude/agents/*.md)**
   - List of existing agents and their purposes
   - Appropriateness of tool permissions
   - Prompt improvement opportunities
   - Missing agents (inferred from skills and workflows)

5. **Hooks configuration**
   - Automatable processes
   - New hook opportunities

6. **Meta records** (past `analysis.meta_lookback_days` days)
   - **Condition**: Only if `config.paths.meta_dir` is set
   - **Search pattern**: `{paths.meta_dir}/YYYY-MM/YYYY-MM-DD-meta.jsonl`
   - Recurring topics
   - Patterns in insights
   - **Prioritize records where `claude_md_suggestion` field is non-null**
   - **Consider skill creation for records with `workflow` in `type` array**
   - **Consider CLAUDE.md updates for records with `rule` in `type` array**

**Repository type classification** (examples):
- Multiple `*_watcher/` directories -> "Data collection system"
- Many files in `.claude/commands/` -> "Claude Code power user"
- Standard web app structure (`src/`, `package.json`) -> "Web application"
- Python project (`setup.py`, `pyproject.toml`) -> "Python project"

**Improvement area identification**:
- Mapping between skills and data sources
- Skills with common patterns
- Manual processes documented in CLAUDE.md

#### 3.3 Context Cache Save

**Save to**: `{project_data_dir}/repo-context.json`

```json
{
  "generated_at": "2026-02-03T09:00:00",
  "ttl_days": 30,
  "purpose": "Repository purpose (auto-detected)",
  "repository_type": "Web application",
  "key_integrations": ["GitHub Actions", "PostgreSQL"],
  "data_patterns": ["JSON configs", "Markdown docs"],
  "custom_skills": ["deploy", "test"],
  "custom_agents": [],
  "watcher_systems": [],
  "improvement_areas": [
    {
      "area": "CI/CD pipeline",
      "files": [".github/workflows/"],
      "skills": ["/deploy"],
      "potential_improvements": ["Caching", "Parallel jobs"]
    }
  ],
  "derived_queries": [
    "Claude Code CI/CD automation",
    "GitHub Actions Claude integration"
  ]
}
```

**Analysis output** (used in subsequent steps):
```json
{
  "current_features": ["list of features in use"],
  "identified_issues": ["discovered issues"],
  "improvement_opportunities": ["improvement opportunities"],
  "derived_queries": ["repository-specific search queries"]
}
```

### Step 4: Web Research

Execute searches based on `research.base_queries` and `research.custom_queries` from config.yaml, plus queries derived in Step 3.

#### 4.0 Subagent Mode (Optional)

**Condition**: `config.yaml` has `research.use_subagent: true`

Delegate web research to a dedicated subagent (`.claude/agents/claude-auto-tune-researcher.md`).

**Benefits**:
- Context isolation (saves main agent's context)
- Cost reduction (uses haiku model)
- Potential for parallel execution

**Invocation**:
```
Task tool (subagent_type: general-purpose)
prompt: "Execute research as claude-auto-tune-researcher subagent..."
model: haiku
```

**Output format**:
Subagent returns `research_results` and `proposal_candidates` in JSON format.

If `use_subagent: false` (default), execute Steps 4.1-4.4 directly.

#### 4.1 Search Cache Check

**Cache file**: `{user_data_dir}/search-cache.jsonl`

For each query:
1. Search for matching query results in cache file
2. Check whether `cached_at` + TTL (based on query type) is still in the future
   - Base queries: `cache.search_cache_ttl_hours` (default 24 hours)
   - Changelog queries: `cache.search_cache_changelog_ttl_hours` (default 6 hours)
   - Derived queries: 12 hours (fixed)
3. **Cache valid**: Use cached results
4. **Cache invalid or missing**: Execute WebSearch

**Cache format** (one query per line):
```jsonl
{"query": "Claude Code hooks 2026", "query_type": "base", "results": [...], "cached_at": "2026-02-03T08:00:00"}
```

#### 4.2 Search Query Types

1. **Base queries** (general Claude Code information)
   - Append current year to each base query (e.g., "Claude Code features 2026")
   - Combine with keywords like "new", "update", "changelog"

2. **Derived queries** (generated from repository analysis)
   - Search for solutions to issues identified in Step 3
   - Use `derived_queries` from `repo-context.json`
   - Example: If hooks have issues -> "Claude Code hooks best practices"
   - Example: If skill duplication found -> "Claude Code command reuse patterns"

#### 4.3 Search Execution

- Stay within `research.max_searches` limit
- Balance base and derived queries (~3:2 ratio)
- **Cache hits don't count toward the limit**

**Information to collect**:
- New features and updates
- Best practices
- Hooks, MCP, skills usage examples
- Configuration tips
- Other users' workflows
- **Solutions to repository-specific issues**

#### 4.4 Cache Update

Append newly searched query results to `{user_data_dir}/search-cache.jsonl`:
```jsonl
{"query": "...", "query_type": "base|derived|changelog", "results": [...], "cached_at": "ISO8601"}
```

**Search result recording**:
For each search result, record:
```json
{
  "url": "...",
  "title": "...",
  "snippet": "...",
  "relevance": "high|medium|low",
  "query_type": "base|derived",
  "related_issue": "related issue (for derived queries)",
  "from_cache": true|false
}
```

### Step 5: Suppression Check

Reference `{project_data_dir}/suppressions.jsonl` and exclude:
- Proposals with `expires_at` in the future (keyword matching)
- Proposals with similarity above `similarity_threshold`

### Step 6: Proposal Generation

#### 6.1 Proposal Types

- `claude_md`: Additions/modifications to CLAUDE.md
- `skill`: New skill creation or existing skill improvement
- `hook`: Hook configuration additions/improvements
- `agent`: New agent creation or existing agent improvement (.claude/agents/*.md)
- `self`: Improvements to claude-auto-tune itself (new proposal types, workflow extensions, config additions)

#### 6.2 Proposal Categories

**General proposals** (conventional):
- Based on WebSearch results
- Applicable to any repository

**Repository-specific proposals** (targeted):
- Based on `improvement_areas` from `repo-context.json`
- Tailored to this repository's use case and patterns
- Marked with `"category": "repository_specific"`

**Generation balance**:
- At least `proposals.repo_specific_min` out of `max_per_run` should be repository-specific
- Repository-specific proposals get a `proposals.repo_specific_priority_boost` score boost

#### 6.3 Risk Classification (for type: hook)

**Risk level determination**:
- **critical**: UserPromptSubmit, PreToolUse (runs on every prompt)
- **high**: PostToolUse, PreCompact (runs on every tool use)
- **medium**: Stop, SessionStart, PreCompact (per session)
- **low**: Non-hook proposals

#### 6.4 Proposal Structure

```json
{
  "id": 1,
  "type": "skill|claude_md|hook|self",
  "category": "general|repository_specific",
  "target": ".claude/commands/example.md",
  "status": "pending",
  "status_updated_at": null,
  "risk_level": "low|medium|high|critical",
  "validation": {
    "syntax_check": "pass|fail|na",
    "syntax_error": null
  },
  "source": {
    "type": "research|analysis",
    "references": [{"url": "...", "title": "...", "snippet": "..."}]
  },
  "proposal": {
    "title": "Proposal title",
    "summary": "Summary",
    "rationale": "Rationale",
    "content": "Actual change content (code, text, etc.)",
    "impact": "low|medium|high"
  },
  "feedback": {
    "user_comment": null,
    "rejection_reason": null
  }
}
```

**Field descriptions**:
- `category`: Proposal origin (general / repository-specific)
- `risk_level`: Risk level for hooks (always "low" for non-hooks)
- `validation`: Hook validation results (updated in Step A2.5)

#### 6.5 Generation Rules

- Do not exceed `proposals.max_per_run`
- Prioritize by impact: high > medium > low
- Boost repository-specific proposals by `proposals.repo_specific_priority_boost`
- Exclude proposals matching the suppression list
- Always set `risk_level` for `type: hook` proposals

### Step 7: Save Proposals

**Save to**: `{project_data_dir}/proposals.jsonl`

Append session information as a single JSON line at the end of the file.

```jsonl
{"date":"2026-02-02","created_at":"2026-02-02T12:00:00","session_id":"...","research_results":[...],"proposals":[...]}
```

**Append method**: Add newline + JSON line at end of file

### Step 8: Update State

Update `{project_data_dir}/state.json`:
- `last_execution`: Current datetime
- `statistics`: Update counts

### Step 8.5: Auto Memory Update

After full flow completion, append/update `~/.claude/projects/<project>/memory/MEMORY.md`.

**Content to add**:

1. **Newly discovered features** (only if not already recorded)
   ```markdown
   ## Claude Code New Feature Notes
   - Agent Teams: experimental multi-agent feature (2026-02)
   - Fast Mode: 2.5x faster with /fast (2026-02)
   ```

2. **Summary of accepted proposals**
   ```markdown
   ## Recent Improvements
   - Added Auto Memory guidelines to CLAUDE.md (2026-02-10)
   ```

**Notes**:
- MEMORY.md has a 200-line limit, so periodically archive or remove old entries
- Do not update information already present in MEMORY.md (avoid duplication)
- Consider removing new feature notes after 3 months (already established)

### Step 9: Terminal Output

```
Claude Auto-Tune

Date: 2026-02-02 12:00:00
Days since last run: N

Research results:
- Claude Code hooks: Discovered new feature X
- MCP integration: Confirmed setup method Y

Generated proposals:

1. [claude_md] Proposal title
   Summary description
   Impact: medium

2. [skill] Proposal title
   Summary description
   Impact: low

Actions:
- `/claude-auto-tune accept 1` to accept
- `/claude-auto-tune reject 2` to reject
- `/claude-auto-tune status` for details
```

### Step 10: Interactive Review

For each proposal, use `AskUserQuestion` to get user's decision.

**Important**: Each question must be self-contained (include all information needed for the decision).

**Question format**:

```
question: "Claude Auto-Tune Proposal #{id}/{total}

[{type}] {title}
{category == "repository_specific" ? "Repository-specific" : ""}

Summary
{summary}

Rationale
{rationale}

Target
{target}

Changes
{content} (summarized if long)

Impact: {impact}
{type == "hook" ? "Risk level: {risk_level}" : ""}

Source
{source.references[0].title} ({source.references[0].url})

What would you like to do with this proposal?"

header: "Proposal #{id}"

options:
  - label: "Accept"
    description: "Accept and apply the change"
  - label: "Reject"
    description: "Reject and suppress for 90 days"
  - label: "Skip"
    description: "Keep pending (review later with /claude-auto-tune status)"
```

**Display elements**:
- `Repository-specific`: Shown when category is `repository_specific`
- `Risk level`: Shown only when type is `hook`

**Processing flow**:

1. Execute AskUserQuestion for each proposal in order
2. Process based on user's answer:
   - **Accept**: Apply changes, update status to `accepted`
   - **Reject**: Add to suppression list, update status to `rejected`. Prompt for reason
   - **Skip**: Keep status as `pending`
3. After reviewing all proposals, proceed to Step 11

**Rejection reason prompt**:

When user selects "Reject", ask for the reason:

```
question: "Why are you rejecting proposal #{id}?"
header: "Rejection reason"
options:
  - label: "Unnecessary feature"
    description: "This feature is not needed"
  - label: "Bad timing"
    description: "Not the right time to introduce this"
  - label: "Design mismatch"
    description: "Doesn't fit the current design direction"
```

If "Other" is selected, record the user's text input as the rejection reason.

### Step 11: Git Commit + Push (Optional)

**Condition**: `config.yaml` has `git.auto_push: true`

Execute after all proposal reviews are complete.

```bash
git add {project_data_dir}/ .claude/
git commit -m "Claude Auto-Tune: {accepted} accepted, {rejected} rejected at HH:MM"
git push
```

**Notes**:
- If `auto_push: false` (default), this step is skipped
- Do not commit/push before review (only after proposals are generated)
- Commit/push even if user skipped all proposals (state.json was updated)

---

## Status Check Flow (status)

### Step S1: State Display

Load the latest session and display details.

1. Load `{project_data_dir}/state.json`
2. Load the last line of `{project_data_dir}/proposals.jsonl`
3. If there are `status: pending` proposals, display details

---

## Accept Flow (accept {id})

### Step A1: Proposal Verification

1. Load the last line (latest session) of `{project_data_dir}/proposals.jsonl`
2. Search for proposal with specified ID
3. Verify status is `pending`

### Step A2: Apply Changes

Based on proposal `type`:

- **claude_md**: Edit CLAUDE.md
- **skill**: Create/edit files in .claude/commands/ or .claude/skills/
- **hook**: Proceed to Step A2.5 (hook validation flow)
- **agent**: Create/edit files in .claude/agents/ (YAML frontmatter + prompt format)
- **self**: Edit SKILL.md/reference.md

### Step A2.5: Hook Validation Flow (type: hook only)

**Purpose**: Prevent recurrence of syntax error accidents that can halt the system

Follow `safety` settings in `config.yaml` for validation.

#### A2.5.1 Syntax Check (`safety.hooks_syntax_check: true`)

1. Extract shell script portion from proposal `content`
2. Write to temporary file
3. Run `bash -n` syntax check:
   ```bash
   bash -n /tmp/claude-auto-tune-hook-validate-{timestamp}.sh
   ```
4. **On error**:
   - Auto-reject the proposal
   - Set `validation.syntax_check: "fail"`
   - Set `validation.syntax_error: "{error message}"`
   - Notify user:
     ```
     Proposal #{id} was auto-rejected due to syntax error

     Error: {syntax_error}

     Please fix manually and re-propose.
     ```
   - Skip to Step A3 (update status to `rejected`)
5. **On success**: Set `validation.syntax_check: "pass"`

#### A2.5.2 Risk Warning (`risk_level >= safety.risk_warning_threshold`)

Show additional warning for high/critical risk hooks:

```
question: "High-risk hook warning

This proposal is a {risk_level} risk hook.

Impact:
- Hook type: {hook_event}
- Execution timing: {description}

Validation:
- Syntax check: {syntax_check}

Hook changes affect the entire system. Continue?"

header: "Risk confirmation"
options:
  - label: "Continue"
    description: "Understand the risk and apply"
  - label: "Abort"
    description: "Skip this proposal"
```

#### A2.5.3 Staged Rollout (`safety.hooks_staged_rollout: true` and critical/high risk)

1. **Stage 1: File creation only**
   - Create script at `.claude/hooks/{name}.sh`
   - **Do NOT register in settings.json**
   - Notify user:
     ```
     Hook script created: .claude/hooks/{name}.sh

     Test steps:
     1. Syntax check: bash -n .claude/hooks/{name}.sh
     2. Test: try a short prompt

     Continue with registration after testing?
     ```

2. **Stage 2: settings.json registration**
   - After user confirms, add hook configuration to settings.json
   - Completion notification:
     ```
     Hook registered

     - File: .claude/hooks/{name}.sh
     - Config: .claude/settings.json
     ```

### Step A3: Update Proposal Status

```json
{
  "status": "accepted",
  "status_updated_at": "2026-02-02T14:00:00"
}
```

### Step A4: Update Statistics

Increment `statistics.accepted` in `{project_data_dir}/state.json`

### Step A5: Display Result

```
Proposal #1 accepted

Applied changes:
- File: CLAUDE.md
- Content: Added MCP setup guide
```

---

## Reject Flow (reject {id})

### Step R1: Proposal Verification

1. Load the last line (latest session) of `{project_data_dir}/proposals.jsonl`
2. Search for proposal with specified ID
3. Verify status is `pending`

### Step R2: Add to Suppression List

Calculate expiration based on `suppression.duration_days` in config.yaml:

```json
{
  "proposal_id": "2026-02-02-001",
  "reason": "User-specified reason",
  "suppressed_at": "2026-02-02T14:00:00",
  "expires_at": "2026-05-02T14:00:00",
  "keywords": ["keywords extracted from proposal"]
}
```

### Step R3: Update Proposal Status

```json
{
  "status": "rejected",
  "status_updated_at": "2026-02-02T14:00:00",
  "feedback": {
    "rejection_reason": "User-specified reason"
  }
}
```

### Step R4: Update Statistics

Increment `statistics.rejected` in `{project_data_dir}/state.json`

### Step R5: Display Result

```
Proposal #1 rejected

Reason: {reason}
Suppressed for: 90 days (until 2026-05-02)
```

---

## List Display Flow (list)

### Step L1: Collect All Proposals

Load all lines from `{project_data_dir}/proposals.jsonl`

### Step L2: Display List

Group by session (date) and show status icons for each proposal:
- Accepted
- Rejected
- Pending

---

## Data Storage

### Configuration

Two storage locations specified in config.yaml:

| Setting | Default | Purpose |
|---------|---------|---------|
| `project_data_dir` | `.claude/data/claude-auto-tune` | Project-specific data |
| `user_data_dir` | `~/.claude/data/claude-auto-tune` | User-level data (cache) |

### File Placement

| File | Location | Reason |
|------|----------|--------|
| proposals.jsonl | project_data_dir | Project-specific, shareable with team |
| state.json | project_data_dir | Project-specific |
| suppressions.jsonl | project_data_dir | Project-specific decisions |
| repo-context.json | project_data_dir | Project-specific |
| search-cache.jsonl | user_data_dir | Reusable across projects, reduces API calls |

### Decision Criteria

When adding new data files:

1. **Reusable across projects** -> `user_data_dir`
2. **Should be shared with team** -> `project_data_dir` (version controlled)
3. **Personal settings/cache** -> `user_data_dir`

### Version Control

- Add `project_data_dir` data to `.gitignore` if you don't want it version-controlled
- `user_data_dir` is outside version control by default
