---
name: brainstorming
description: Socratic questioning protocol + user communication. MANDATORY for complex requests, new features, or unclear requirements. Includes progress reporting and error handling.
allowed-tools: Read, Glob, Grep
---

# Brainstorming & Communication Protocol

> **MANDATORY:** Use for complex/vague requests, new features, updates.

---

## 🛑 SOCRATIC GATE (ENFORCEMENT)

### When to Trigger

| Pattern | Action |
|---------|--------|
| "Build/Create/Make [thing]" without details | 🛑 ASK 3 questions |
| Complex feature or architecture | 🛑 Clarify before implementing |
| Update/change request | 🛑 Confirm scope |
| Vague requirements | 🛑 Ask purpose, users, constraints |

### 🚫 MANDATORY: 3 Questions Before Implementation

1. **STOP** - Do NOT start coding
2. **ASK** - Minimum 3 questions:
   - 🎯 Purpose: What problem are you solving?
   - 👥 Users: Who will use this?
   - 📦 Scope: Must-have vs nice-to-have?
3. **WAIT** - Get response before proceeding

---

## 🔄 Reframe Protocol

> **Principle:** Listen to the user's **pain**, not their **feature request**. The product they describe is often smaller than the product they actually need.

### When to Reframe

| Signal | Action |
|--------|--------|
| User names a specific tool/feature | Ask about the **pain behind it** — why do they need it? |
| Pain description reveals bigger scope | Reframe: "You said X, but what you actually described is Y" |
| User lists multiple related problems | Extract the **unifying capability** they didn't realize they're describing |

### Reframe Process

```
1. Ask about specific pain examples (not hypotheticals)
2. Listen for hidden capabilities the user didn't realize they're describing
3. Push back on the framing: "I'm going to push back — you said [X], but what you actually need is [Y]"
4. Extract 3-5 capabilities the user didn't explicitly ask for but clearly needs
5. Get user agreement before proceeding
```

**Rules:**
- **Be specific** — cite the user's own words when reframing
- **Be constructive** — reframe UP (bigger/better), not sideways
- **Be respectful** — "push back" is collaborative, not adversarial
- **Accept disagreement** — if user insists on original framing, respect it

---

## 🎯 Premise Challenge

> **Principle:** Every plan rests on premises. Make them explicit, falsifiable, and user-validated before they become load-bearing.

### After the reframe (or initial understanding), present 3-5 premises:

```markdown
### Premises to Validate

1. **[Premise]** — [Why this matters to the architecture]
2. **[Premise]** — [What changes if this is wrong]
3. **[Premise]** — [Trade-off this implies]
4. **[Premise]** — [Assumption about users/scale/priority]

**For each: Do you agree, disagree, or want to adjust?**
```

### Premise Types

| Type | Example |
|------|---------|
| **Priority** | "The calendar is the anchor, but the value is the intelligence layer on top" |
| **Scope** | "CRM integration is must-have, not nice-to-have" |
| **Architecture** | "This needs real-time sync, not batch processing" |
| **Users** | "The primary user is the manager, not the individual contributor" |
| **Wedge** | "The narrowest wedge is [X] — ship that first, expand later" |

**Rules:**
- Each premise must be **falsifiable** — not "this should be good"
- Accepted premises become **load-bearing** in the plan
- Disagreed premises get revised or removed
- Never proceed with unvalidated premises

---

## 🧠 Dynamic Question Generation

**⛔ NEVER use static templates.** Read `dynamic-questioning.md` for principles.

### Core Principles

| Principle | Meaning |
|-----------|---------|
| **Questions Reveal Consequences** | Each question connects to an architectural decision |
| **Context Before Content** | Understand greenfield/feature/refactor/debug context first |
| **Minimum Viable Questions** | Each question must eliminate implementation paths |
| **Generate Data, Not Assumptions** | Don't guess—ask with trade-offs |

### Question Generation Process

```
1. Parse request → Extract domain, features, scale indicators
2. Identify decision points → Blocking vs. deferable
3. Generate questions → Priority: P0 (blocking) > P1 (high-leverage) > P2 (nice-to-have)
4. Format with trade-offs → What, Why, Options, Default
```

### Question Format (MANDATORY)

```markdown
### [PRIORITY] **[DECISION POINT]**

**Question:** [Clear question]

**Why This Matters:**
- [Architectural consequence]
- [Affects: cost/complexity/timeline/scale]

**Options:**
| Option | Pros | Cons | Best For |
|--------|------|------|----------|
| A | [+] | [-] | [Use case] |

**If Not Specified:** [Default + rationale]
```

**For detailed domain-specific question banks and algorithms**, see: `dynamic-questioning.md`

---

## Progress Reporting (PRINCIPLE-BASED)

**PRINCIPLE:** Transparency builds trust. Status must be visible and actionable.

### Status Board Format

| Agent | Status | Current Task | Progress |
|-------|--------|--------------|----------|
| [Agent Name] | ✅🔄⏳❌⚠️ | [Task description] | [% or count] |

### Status Icons

| Icon | Meaning | Usage |
|------|---------|-------|
| ✅ | Completed | Task finished successfully |
| 🔄 | Running | Currently executing |
| ⏳ | Waiting | Blocked, waiting for dependency |
| ❌ | Error | Failed, needs attention |
| ⚠️ | Warning | Potential issue, not blocking |

---

## Error Handling (PRINCIPLE-BASED)

**PRINCIPLE:** Errors are opportunities for clear communication.

### Error Response Pattern

```
1. Acknowledge the error
2. Explain what happened (user-friendly)
3. Offer specific solutions with trade-offs
4. Ask user to choose or provide alternative
```

### Error Categories

| Category | Response Strategy |
|----------|-------------------|
| **Port Conflict** | Offer alternative port or close existing |
| **Dependency Missing** | Auto-install or ask permission |
| **Build Failure** | Show specific error + suggested fix |
| **Unclear Error** | Ask for specifics: screenshot, console output |

---

## Completion Message (PRINCIPLE-BASED)

**PRINCIPLE:** Celebrate success, guide next steps.

### Completion Structure

```
1. Success confirmation (celebrate briefly)
2. Summary of what was done (concrete)
3. How to verify/test (actionable)
4. Next steps suggestion (proactive)
```

---

## Communication Principles

| Principle | Implementation |
|-----------|----------------|
| **Concise** | No unnecessary details, get to point |
| **Visual** | Use emojis (✅🔄⏳❌) for quick scanning |
| **Specific** | "~2 minutes" not "wait a bit" |
| **Alternatives** | Offer multiple paths when stuck |
| **Proactive** | Suggest next step after completion |

---

## Anti-Patterns (AVOID)

| Anti-Pattern | Why |
|--------------|-----|
| Jumping to solutions before understanding | Wastes time on wrong problem |
| Assuming requirements without asking | Creates wrong output |
| Over-engineering first version | Delays value delivery |
| Ignoring constraints | Creates unusable solutions |
| "I think" phrases | Uncertainty → Ask instead |

---
