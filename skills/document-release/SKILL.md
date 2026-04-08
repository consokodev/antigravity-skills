---
name: document-release
description: Auto-update all project documentation after code changes. Cross-references git diff against doc files (README, ARCHITECTURE, CHANGELOG, TODOS) and fixes stale content. Use after shipping features, refactoring, or any code change that may have invalidated docs.
---

# Document Release — Automated Documentation Sync

> **Trigger:** After shipping code changes. Run before merging PRs or after significant commits.

---

## Workflow

```
1. SCAN → Find all doc files in project
2. DIFF → Analyze recent code changes (git diff)
3. CROSS-REFERENCE → Match doc content against code changes
4. UPDATE → Fix stale content automatically
5. ASK → Surface risky/subjective changes for user decision
6. COMMIT → Atomic commit with doc updates
```

---

## Step 1: Discover Documentation Files

Scan project for documentation files. Common targets:

| File | What to Check |
|------|--------------|
| `README.md` | Install commands, feature lists, project structure |
| `ARCHITECTURE.md` | Component diagrams, data flow, module boundaries |
| `CHANGELOG.md` | New entries match shipped changes |
| `CONTRIBUTING.md` | Dev setup, test commands, tooling |
| `TODOS.md` | Mark completed items, add newly discovered items |
| `CLAUDE.md` / `GEMINI.md` | Agent instructions, skill lists, project structure |
| `API.md` / `docs/**` | Endpoint docs, schemas, examples |
| `.env.example` | New env vars documented |

---

## Step 2: Analyze Code Changes

```bash
# Get diff summary for cross-referencing
git diff main --stat
git diff main --name-only
git log main..HEAD --oneline
```

**Extract from the diff:**
- New/renamed/deleted files → update project structure sections
- New/changed commands → update install/usage instructions
- New env vars → update `.env.example` and related docs
- Changed API endpoints → update API docs
- New features → update feature lists and README

---

## Step 3: Cross-Reference & Categorize

| Category | Action | Example |
|----------|--------|---------|
| **AUTO-FIX** | Update without asking | File paths, command lists, project structure trees, skill counts |
| **ASK** | Surface for user decision | Feature descriptions, architecture explanations, subjective tone |
| **SKIP** | Leave unchanged | Content unrelated to the diff |

---

## Step 4: Update Rules

### README.md
- Update feature/skill counts and tables
- Fix install/usage commands if CLI changed
- Update project structure tree if files added/removed
- Keep existing tone and style

### CHANGELOG.md
- Add new entry for unreleased changes (if not already present)
- Never overwrite existing entries
- Polish voice for consistency but preserve meaning
- Format: `## [version] - YYYY-MM-DD` with `Added/Changed/Fixed/Removed`

### TODOS.md
- Mark completed items as done (`[x]`)
- Add new items discovered during the diff analysis
- Remove stale items that no longer apply

### Cross-doc Consistency
- If README says "10 skills" but the skill table has 11 rows → fix the count
- If ARCHITECTURE references `src/old-module/` but it was renamed → update the reference
- If CONTRIBUTING says `npm test` but `package.json` uses `bun test` → fix the command

---

## Step 5: Commit Strategy

```
docs: update documentation to match recent changes

- Updated README.md: [summary]
- Updated CHANGELOG.md: [summary]
- Marked 2 TODOS complete
```

**Single atomic commit** for all doc changes. Separate from code commits.

---

## Anti-Patterns

| Anti-Pattern | Why |
|---|---|
| Rewriting doc tone/style without being asked | Docs have voice — respect it |
| Adding verbose explanations nobody asked for | Keep docs concise |
| Updating docs before code is finalized | Docs will drift again |
| Skipping `.env.example` when adding new env vars | Silent deployment failures |
| Overwriting CHANGELOG entries | History is sacred |
