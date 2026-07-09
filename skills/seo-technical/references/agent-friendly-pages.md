# Agent-Friendly Pages Reference

## Why This Matters

AI agents increasingly interact with websites through three channels:
1. **Vision models** on screenshots
2. **Raw HTML/DOM** parsing
3. **Accessibility tree** (cleanest signal for programmatic interaction)

The accessibility tree is the semantic representation of the UI that assistive technologies use — and it's the most structured signal for AI agents.

## Audit Criteria

### Semantic HTML
- ✅ Real `<button>` and `<a>` elements (not `<div onclick>`)
- ✅ Proper heading hierarchy (h1 → h2 → h3)
- ✅ Semantic landmarks (`<main>`, `<nav>`, `<aside>`, `<header>`, `<footer>`)
- ✅ Form elements with proper `<label for="id">` associations
- ✅ ARIA labels where native labels aren't possible

### Interactive Elements
- ✅ Minimum 48×48px touch targets
- ✅ 8px spacing between interactive elements
- ✅ `cursor: pointer` on clickable elements
- ✅ Focus indicators visible
- ✅ Keyboard accessible (Tab navigation, Enter/Space activation)

### Accessibility Tree Quality
- Low `role="generic"` ratio (prefer native semantics)
- All interactive elements have accessible names
- No unnamed interactive elements
- Logical reading order

## Detection Script

```bash
# Render with Playwright + capture accessibility tree, then score
python3 scripts/agent_ux_check.py https://example.com --json
```

Outputs:
- Agent-UX score (0-100)
- HTML findings: real buttons/anchors, `<div onclick>` widgets, semantic landmarks, inputs without `<label for>`, inputs without ARIA labels
- Accessibility tree findings: total nodes, interactive nodes, unnamed interactive elements, `role="generic"` ratio

## Capture Without Scoring

```bash
python3 scripts/render_page.py <url> --a11y-tree --json
```

Uses Playwright's `page.accessibility.snapshot(interesting_only=False)`.

## Guidelines

**Surface findings as opportunities, not failures.** The standards (WebMCP, agent UX heuristics) are early — don't gate audits on a sub-100 score.

This is a forward-looking audit dimension. Current search engines don't rank on agent-friendliness, but AI agents will increasingly be a traffic source.