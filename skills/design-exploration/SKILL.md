---
name: design-exploration
description: Generate multiple visual design variants for a component or page, create side-by-side comparison views, and iterate until a direction is approved. Supports taste memory — tracks user preferences across iterations. Use when designing UI components, landing pages, or any visual element where multiple options should be explored before committing.
---

# Design Exploration — Multi-Variant Design Generation

> **Trigger:** "Show me options", "what should this look like", "design variants", or any UI design task where exploring multiple directions is valuable.

---

## Philosophy

One answer means one perspective. Design is a **taste game** — you need to see options side-by-side to know what feels right. Generate multiple distinct variants, let the user compare, and iterate until they approve a direction.

---

## Workflow

```
1. UNDERSTAND → What needs designing + read DESIGN.md if exists
2. GENERATE → Create 3+ distinct design variants
3. COMPARE → Present side-by-side comparison
4. ITERATE → User picks, remixes, or requests new variants
5. APPROVE → Save approved direction as reference
```

---

## Step 1: Understand the Design Task

| Input | Action |
|-------|--------|
| User describes a component/page | Extract: purpose, audience, constraints |
| DESIGN.md exists in project | Read it — apply brand constraints to all variants |
| Reference URL/screenshot provided | Analyze: what works, what to keep, what to change |
| No context given | Ask: "What are we designing?" + "Who's it for?" |

---

## Step 2: Generate Variants

Create **3 distinct visual approaches**. Each variant must be genuinely different — not just color swaps.

### Variant Differentiation Strategies

| Dimension | Variant A | Variant B | Variant C |
|-----------|-----------|-----------|-----------|
| **Layout** | Centered/minimal | Split/asymmetric | Full-width/immersive |
| **Density** | Spacious/airy | Balanced | Compact/data-dense |
| **Tone** | Bold/dramatic | Clean/professional | Warm/approachable |
| **Typography** | Large display type | Balanced hierarchy | Small/dense info |
| **Color** | High contrast | Muted/neutral | Colorful/vibrant |

**Rules:**
- Each variant gets a descriptive name (e.g., "Bold Typography", "Minimal Clean", "Data-Dense")
- Each variant must work as a coherent design — not just a partial idea
- Respect DESIGN.md constraints if they exist (colors, fonts)
- Vary the concept, not just the surface styling

---

## Step 3: Present Comparison

Generate an HTML comparison page with all variants visible simultaneously:

```html
<!-- Comparison board structure -->
<div class="comparison-grid">
  <div class="variant">
    <h3>Variant A: [Name]</h3>
    <div class="preview">[Rendered variant]</div>
    <p class="description">[What makes this approach different]</p>
  </div>
  <!-- Repeat for B, C -->
</div>
```

**Comparison requirements:**
- All variants visible without scrolling (or with minimal scroll)
- Each variant labeled with a clear name and 1-line description
- Rendered at realistic size (not thumbnails)

---

## Step 4: Iteration Loop

After showing variants, the user can:

| Action | Response |
|--------|----------|
| **"I like A"** | Confirm approval, save direction |
| **"A but with B's colors"** | Remix — combine elements from multiple variants |
| **"None of these, try something more [X]"** | Generate 3 new variants biased toward [X] |
| **"A is close, but the header feels heavy"** | Refine — adjust specific elements of chosen variant |
| **"More options"** | Generate 3 more variants with different approaches |

### Taste Memory

Track patterns in user feedback across iterations:

| User Pattern | Learn |
|---|---|
| Consistently picks minimal variants | Bias toward spacious layouts |
| Rejects busy/colorful options | Prefer muted palettes |
| Always adjusts typography larger | Default to larger type sizes |
| Picks dark backgrounds | Lead with dark mode variants |

Apply learned preferences to future variant generation. This emerges from approvals — don't ask the user to configure it.

---

## Step 5: Save Approved Direction

When user approves a variant:

1. Save the approved HTML/design as reference in project
2. Document the key design decisions made:
   - Layout approach chosen
   - Typography scale and hierarchy
   - Color usage pattern
   - Spacing and density level
3. If DESIGN.md exists → verify approved direction aligns
4. Link to the approved design for downstream implementation

---

## Integration with Other Skills

| Skill | How It Connects |
|---|---|
| `design-system-builder` | Creates DESIGN.md constraints that exploration respects |
| `frontend-design` | Provides design principles applied during generation |
| `app-builder` | Implements the approved variant direction |
| `web-design-guidelines` | Audits the final implementation against the approved design |

---

## Anti-Patterns

| Anti-Pattern | Why |
|---|---|
| 3 variants that are just color swaps | Not real exploration — vary layout, density, tone |
| Asking user to imagine the design from text | Show, don't tell — generate visual output |
| Ignoring existing DESIGN.md constraints | Breaks established brand |
| Generating one variant and asking "is this ok?" | Defeats the purpose — always show 3+ |
| Over-iterating without converging | After 3 rounds, synthesize best elements and propose a final |
