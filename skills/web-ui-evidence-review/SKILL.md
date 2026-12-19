---
name: web-ui-evidence-review
description: Review a website UI change (theme, glass/blur styles, navbar, forms, hover effects) in a real browser with measured evidence: contrast, fallbacks, input types, scroll performance and regressions. Use when checking a visual or interaction change before it is pushed, especially when you cannot sign in or must not touch real data.
example-prompt: Check the new glass navbar and admin menu on the preview before we push.
---

# Web UI evidence review

Goal: a PASS/FAIL with Critical / Important / Minor findings, each backed by a number, a screenshot path or a line of code.

## Checklist
1. **Contrast:** measure WCAG contrast per text box from real screenshots, in light and dark themes. Include easy-to-miss text: placeholders, labels on translucent inputs, small caps headings, text on image thumbnails, footer links. A browser default placeholder (#757575) on a translucent field often fails 4.5:1.
2. **Fallbacks:** `@supports not (backdrop-filter)`, `prefers-reduced-transparency`, `prefers-reduced-motion`, touch devices (`hover: none`). Text must stay readable and motion must stop where asked.
3. **Menus and forms:** every link and its active state (`aria-current`), keyboard order and visible focus, and forms that change state still use POST with their CSRF field. Check narrow width (360px) for overflow and touch target size.
4. **Performance:** count blur layers and nesting, scroll A/B against the previous commit (p50/p95 frame time, long tasks, CLS). Compare to a baseline before reporting a slowdown.
5. **Regressions:** theme switch, scroll reveals, existing animations and every page type (home, list, detail, error), console errors (note errors that also exist on the old commit).
6. **Hover effects with transforms:** the visual point must match the pointer while the element is tilted or scaled; measure the offset in px at corners and center.

## When you cannot sign in or use real data
- Use saved logins only. Stop after 3 refused sign-ins to avoid a lockout, and report it.
- Render the templates with fake data behind a read-only proxy that serves the real CSS and JS. Say clearly which checks this covers and which still need a live session.
- Never edit, add or delete real records, upload files, or open secret files.

## Report
Status, PASS/FAIL, findings by severity with evidence and a suggested fix, what you could not test and why, and confirm you left nothing running (proxies, temp files, tabs).
