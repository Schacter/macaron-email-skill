---
name: macaron-email
description: Create and edit HTML email templates for Macaron AI lifecycle and product messaging. Use when the user asks to write, design, generate, or edit a Macaron email — onboarding, activation, feature adoption, retention, winback, digest, feedback, community, or other branded HTML email. Always apply the Macaron official brand system (warm cream + gold-to-red gradient, Georgia headlines) from references/brand-guide.md.
---

# Macaron Email Generator

## Workflow

1. Read `references/email-architecture.md` and resolve the email brief: objective, trigger, audience state, message job, format, primary CTA, exit condition, and metric. Treat the existing four email types as default playbooks, not the full taxonomy.
2. Read `references/email-types.md` for the closest default playbook. For a multi-send or behavior-driven request, also read `references/journey-playbooks.md` and define entry, eligibility, branch, exit, and cooldown before writing the sequence.
3. Read `references/voice-and-tone.md` and infer the voice from the topic, user state, message job, stakes, and requested action. Do not ask the user to select rigid style parameters unless they explicitly request it.
4. Read `references/brand-guide.md` for colors, fonts, logo, links, and compatibility rules.
5. Read `references/metrics-and-governance.md` for any send-ready, recurring, segmented, multi-email, unsubscribe, or delivery-related request.
6. Read `references/html-template.md` for the boilerplate HTML skeleton and reusable blocks (grid, help cards, feature hero, prompt gallery, P.S., CTA, and unsubscribe footer).
7. Write the HTML email using inline styles, table-based layout, and brand colors from brand-guide.md. Keep the main visual system anchored in Macaron brand colors; use secondary accents only when they support the content or hierarchy.
8. Auto-generate a 1-sentence preheader appropriate to the email's message job, topic, and content.
9. Save the file to the user's `~/Desktop/edm/emails/` directory as `macaron-<type>-email.html`.
10. Open the file in the browser for visual preview: `open <path>`.

## Defaults

- Language: English
- Footer: `© Macaron` (no year, no address)
- No P.S. block unless the user explicitly asks
- CTA links to `https://macaronop.onelink.me/vyDZ/y4l01170` unless specified
- Help/support links default to Discord (`https://discord.gg/Stvd7Hv6K2`); use `mailto:contact@macaron.im` when explicitly requested or when email support is a better fit
- Preheader: auto-generated per email
- Marketing/lifecycle emails include a clear footer unsubscribe link using `{{unsubscribe_url}}` when the sending system provides the variable; transport-level unsubscribe headers belong to the sender infrastructure
- Use one primary CTA by default; add a second action only when the user explicitly needs it
- Do not invent user behavior, usage statistics, feature availability, or performance claims
- Default voice: an intelligent creative companion — warm, observant, lightly playful when the topic supports it, and not overly familiar
- Treat tone as contextual, not as a fixed persona or set of sliders; lifecycle stage alone does not determine humor, intimacy, or energy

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

## Default Playbooks

These are the most common Macaron playbooks. Use `references/email-architecture.md`
to classify requests that do not fit one of them.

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
