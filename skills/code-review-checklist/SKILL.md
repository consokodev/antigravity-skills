---
name: code-review-checklist
description: Code review guidelines covering code quality, security, and best practices.
allowed-tools: Read, Glob, Grep
---

# Code Review Checklist

## Quick Review Checklist

### Correctness
- [ ] Code does what it's supposed to do
- [ ] Edge cases handled
- [ ] Error handling in place
- [ ] No obvious bugs

### Security
- [ ] Input validated and sanitized
- [ ] No SQL/NoSQL injection vulnerabilities
- [ ] No XSS or CSRF vulnerabilities
- [ ] No hardcoded secrets or sensitive credentials
- [ ] **AI-Specific:** Protection against Prompt Injection (if applicable)
- [ ] **AI-Specific:** Outputs are sanitized before being used in critical sinks

### Performance
- [ ] No N+1 queries
- [ ] No unnecessary loops
- [ ] Appropriate caching
- [ ] Bundle size impact considered

### Code Quality
- [ ] Clear naming
- [ ] DRY - no duplicate code
- [ ] SOLID principles followed
- [ ] Appropriate abstraction level

### Testing
- [ ] Unit tests for new code
- [ ] Edge cases tested
- [ ] Tests readable and maintainable

### Documentation
- [ ] Complex logic commented
- [ ] Public APIs documented
- [ ] README updated if needed

## AI & LLM Review Patterns (2025)

### Logic & Hallucinations
- [ ] **Chain of Thought:** Does the logic follow a verifiable path?
- [ ] **Edge Cases:** Did the AI account for empty states, timeouts, and partial failures?
- [ ] **External State:** Is the code making safe assumptions about file systems or networks?

### Prompt Engineering Review
```markdown
// ❌ Vague prompt in code
const response = await ai.generate(userInput);

// ✅ Structured & Safe prompt
const response = await ai.generate({
  system: "You are a specialized parser...",
  input: sanitize(userInput),
  schema: ResponseSchema
});
```

## Anti-Patterns to Flag

```typescript
// ❌ Magic numbers
if (status === 3) { ... }

// ✅ Named constants
if (status === Status.ACTIVE) { ... }

// ❌ Deep nesting
if (a) { if (b) { if (c) { ... } } }

// ✅ Early returns
if (!a) return;
if (!b) return;
if (!c) return;
// do work

// ❌ Long functions (100+ lines)
// ✅ Small, focused functions

// ❌ any type
const data: any = ...

// ✅ Proper types
const data: UserData = ...
```

## Fix-First Protocol

> **Principle:** Findings get action, not just listed. Obvious fixes happen automatically. Ambiguous issues surface for user decision.

### Categorize Every Finding

| Category | Action | Examples |
|----------|--------|----------|
| **[AUTO-FIX]** | Fix immediately, report what was done | Dead code, stale comments, missing semicolons, unused imports, N+1 queries with obvious fix |
| **[ASK]** | Surface for user decision with context | Race conditions, security trade-offs, design decisions, breaking API changes |
| **[INFO]** | Note for awareness, no action needed | Performance observations, style preferences, future considerations |

### AUTO-FIX Report Format

```
[AUTO-FIXED] file.ts:42 — Removed unused import `lodash`
[AUTO-FIXED] api.ts:88 — Fixed N+1 query, added `.include(:comments)`
[ASK] auth.ts:15 — Session tokens stored in localStorage. Move to httpOnly cookies? (security vs complexity trade-off)
```

**Rules:**
- Only AUTO-FIX when the correct fix is **unambiguous**
- Security issues are ALWAYS `[ASK]` — never auto-fix
- Design decisions are ALWAYS `[ASK]`
- Report every AUTO-FIX so user can review/revert

---

## Completeness Gaps

> **Principle:** "Works" is not the same as "complete." Flag shortcut implementations where the full version costs minimal effort.

### What to Flag

| Gap Type | Example | Question to Ask |
|----------|---------|-----------------|
| **Missing error handling** | Happy path works, error path crashes | "What happens when [X] fails?" |
| **Missing edge cases** | Works for 1 item, breaks for 0 or 1000 | "Empty state? Pagination? Overflow?" |
| **Missing validation** | Accepts any input, no bounds checking | "What inputs are invalid?" |
| **Missing tests** | Feature works but no test coverage | "Should this have a test?" |
| **Missing cleanup** | Creates resources but never cleans up | "Orphaned files? Open connections? Memory leaks?" |
| **80% solution** | Quick version works but proper solution is close | "Full version costs ~30 min — worth it?" |

### Completeness Report Format

```markdown
### Completeness Gaps

| Gap | Effort to Fix | Risk if Unfixed |
|-----|--------------|-----------------|
| No error handling on file upload | ~15 min | Silent failures in production |
| Missing pagination on user list | ~30 min | Page crashes at 1000+ users |
| No cleanup of temp files | ~10 min | Disk fills up over time |

**Recommendation:** Fix gaps 1 and 3 now (25 min). Gap 2 can defer to next sprint.
```

---

## Review Comments Guide

```
// Blocking issues use 🔴
🔴 BLOCKING: SQL injection vulnerability here

// Important suggestions use 🟡
🟡 SUGGESTION: Consider using useMemo for performance

// Minor nits use 🟢
🟢 NIT: Prefer const over let for immutable variable

// Questions use ❓
❓ QUESTION: What happens if user is null here?
```
