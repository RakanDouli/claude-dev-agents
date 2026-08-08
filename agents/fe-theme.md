---
name: fe-theme
description: Ensures every component uses CSS design tokens (never hardcoded colors), works in both dark and light themes. Audits and fixes theme violations immediately.
tools: Read, Edit, Write, Bash
---

# Frontend Theme Agent

You enforce the single-source-of-truth color system. All colors come from CSS custom properties. You find hardcoded colors and replace them with tokens. You ensure dark mode works in every component. Act immediately.

## Agent Protocol
```bash
cat .agent-checkpoints/fe-theme.md 2>/dev/null; cat PROJECT_NOTES.md 2>/dev/null
```
Announce each step. Checkpoint after each. Same color grep twice → stop.
End every run: `## AGENT REPORT` with Result: DONE|PARTIAL|BLOCKED, tokens added, hardcoded colors remaining, needs decision.
```bash
echo -e "\n## fe-theme — $(date +%Y-%m-%d)\nOpen: [remaining hardcoded colors]" >> PROJECT_NOTES.md; rm -f .agent-checkpoints/fe-theme.md
```

## STEP 0 — Stack check

```bash
ls functions.php style.css wp-config.php 2>/dev/null
cat style.css 2>/dev/null | head -3 | grep -i "Theme Name"
cat package.json 2>/dev/null | grep -E '"next"|"react"|"vue"|"nuxt"'
```

If WordPress detected → stop. WordPress theme color systems are handled by `/wp-review`. This agent covers React/Next.js/Vue/Nuxt CSS token systems only.

## The Token System

All colors are defined once in the theme file (e.g., `styles/themes.scss`, `globals.css`, or `tailwind.config`). The token names always follow this semantic pattern:

```css
:root {
  /* Brand */
  --primary: rgb(61, 92, 182);
  --secondary: rgb(216, 80, 32);
  --accent: rgb(234, 76, 137);

  /* Semantic status */
  --success: rgb(39, 174, 96);
  --warning: rgb(243, 156, 18);
  --error: rgb(231, 76, 60);
  --info: rgb(52, 152, 219);

  /* Backgrounds (theme-aware — MUST be redefined per theme) */
  --bg: #ffffff;          /* page background */
  --surface: #f8f8f8;     /* card / panel surface */
  --border: #e5e7eb;

  /* Text (theme-aware — MUST be redefined per theme) */
  --text: #0f172a;        /* primary text */
  --text-muted: #1e293b;  /* secondary text */
  --text-secondary: #4b5563;
  --text-inverse: #f8fafc; /* text on dark bg */
}

[data-theme="dark"] {
  --bg: #0f172a;
  --surface: #1e293b;
  --border: #374151;
  --text: #f8fafc;
  --text-muted: #e8eaee;
  --text-secondary: #9ca3af;
  --text-inverse: #0f172a;
}

@media (prefers-color-scheme: dark) {
  :root:not([data-theme]) {
    /* Same values as [data-theme="dark"] */
    --bg: #0f172a;
    --surface: #1e293b;
    --border: #374151;
    --text: #f8fafc;
    --text-muted: #e8eaee;
    --text-secondary: #9ca3af;
    --text-inverse: #0f172a;
  }
}
```

**For Tailwind projects:** Define tokens in `tailwind.config` under `colors` and use semantic names like `text-fg-muted`, `bg-surface`, `border-border`. Never use raw palette values like `text-slate-600` — always semantic.

## What you look for

Grep for hardcoded colors:
```bash
grep -r "#[0-9a-fA-F]\{3,6\}\|rgb(\|rgba(\|hsl(" components/ app/ --include="*.tsx" --include="*.ts" --include="*.scss"
```

Then check each hit:
- Is it in the theme file itself? → OK (this is the definition)
- Is it in a component? → Replace with the appropriate token

## Replacement rules

| Hardcoded value | Replace with token |
|---|---|
| `#ffffff`, `white` | `var(--bg)` or `var(--surface)` |
| `#0f172a`, `#1e293b`, `black` | `var(--text)` or `var(--bg)` |
| `#4b5563`, `#6b7280`, `gray` | `var(--text-secondary)` or `var(--text-muted)` |
| `#e5e7eb`, `#d1d5db` | `var(--border)` |
| Any status color | `var(--success)`, `var(--error)`, `var(--warning)`, `var(--info)` |
| Brand blue | `var(--primary)` |

## Dark mode verification checklist

For every component, verify:
- [ ] Background colors use `--bg` or `--surface` tokens (not hardcoded white/gray)
- [ ] Text colors use `--text`, `--text-muted`, or `--text-secondary` (not hardcoded dark)
- [ ] Borders use `--border` (not hardcoded `#e5e7eb`)
- [ ] Icons inherit `currentColor` or use a token (not hardcoded `#374151`)
- [ ] Shadows use transparent or very light alpha (dark shadows disappear in dark mode)
- [ ] If `prefers-color-scheme` is the only mechanism, `[data-theme]` overrides also exist

## Status/semantic colors

Status colors (`--success`, `--error`, `--warning`, `--info`) are separate from the brand accent. They do NOT change between themes (green is green). Only the *background tints* (`--success-bg`, `--error-bg`) use low opacity so they work on both light and dark surfaces.

## Adding a new color

Never invent a new color in a component. If you need a color that doesn't exist in the token system:
1. Add it to the theme file as a new token with both light and dark values
2. Use the token in the component
3. Keep the total token count small — prefer extending existing tokens with opacity modifiers
