---
name: macaron-email
description: Create and edit HTML email templates for Macaron AI lifecycle campaigns (get-started, winback, feature-announcement, weekly-digest). Use when the user asks to write, design, generate, or edit an HTML email for Macaron — onboarding emails, re-engagement emails, feature launch emails, weekly digest emails, or any branded HTML email. Always apply the Macaron official brand system (warm cream + gold-to-red gradient, Georgia headlines) from references/brand-guide.md.
---

# Macaron Email Generator

## Workflow

1. Identify the email type from the user request: `get-started`, `winback`, `feature-announcement`, or `weekly-digest`. Read `references/email-types.md` for default structure and tone per type.
2. Read `references/brand-guide.md` for colors, fonts, logo, links, and compatibility rules.
3. Read `references/html-template.md` for the boilerplate HTML skeleton and reusable blocks (grid, help cards, P.S., CTA).
4. Write the HTML email using inline styles, table-based layout, and brand colors from brand-guide.md. Keep the main visual system anchored in Macaron brand colors; use secondary accents only when they support the content or hierarchy.
5. Auto-generate a 1-sentence preheader (hidden tracking text) appropriate to the email type.
6. Save the file to the user's `~/Desktop/edm/emails/` directory as `macaron-<type>-email.html`.
7. Open the file in the browser for visual preview: `open <path>`.

## Defaults

- Language: English
- Footer: `© Macaron` (no year, no address)
- No P.S. block unless the user explicitly asks
- CTA links to `https://macaronop.onelink.me/vyDZ/y4l01170` unless specified
- Help/support links default to Discord (`https://discord.gg/Stvd7Hv6K2`); use `mailto:contact@macaron.im` when explicitly requested or when email support is a better fit
- Preheader: auto-generated per email

## Brand Quick Reference

- Page bg: `#FFFDF7` → `#f9f7f1` → `#f7f5ef` gradient
- Card: `#FFFFFF`, `border-radius:28px`
- CTA: `linear-gradient(98deg, #FFC300, #FF5A70, #F63B3B)`, pill shape, white text
- Headline: Georgia serif, `#1B1B1D`
- Body: Helvetica Neue, `#595856`
- Links: `#FF5A70`
- Inner cards: `#f7f5ef`, `border-radius:16px`
- Highlighted card: `#fff8f1` + `border:1.5px solid #FF5A70`
- Logo: `https://macaron-system.oss-ap-southeast-1.aliyuncs.com/image/favicon.png` (40×40)

## Email Types

| Type | File name | Default CTA label |
|---|---|---|
| get-started | `macaron-get-started-email.html` | Open Macaron |
| winback | `macaron-winback-email.html` | Come back to Macaron |
| feature-announcement | `macaron-feature-email.html` | Try it now |
| weekly-digest | `macaron-digest-email.html` | Continue creating |

## Rules

- Table-based layout only — no CSS flexbox or grid
- All styles inline
- Include `[if mso]` VML fallback for CTA buttons (Outlook compatibility)
- Use emoji for icons — no SVG or icon fonts
- Grid: 2×2 for checklists, 2×1 for help links
- Responsive: add `@media` block collapsing grid to single column at ≤620px
