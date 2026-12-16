---
name: macaron-email
description: Create and edit HTML email templates for Macaron AI lifecycle and product messaging. Use when the user asks to write, design, generate, or edit a Macaron email — onboarding, activation, feature adoption, retention, winback, digest, feedback, community, or other branded HTML email. Always apply the Macaron official brand system (warm cream + gold-to-red gradient, Georgia headlines) from references/brand-guide.md.
---

# Macaron Email Generator

## Workflow

1. Read `references/email-architecture.md` and resolve a compact brief: objective, trigger, audience state, message job, format, primary CTA, exit condition, and metric. Treat the four named email types as default playbooks, not the full taxonomy.
2. Read `references/content-strategy.md` for loose topics, creative prompts, trend-sensitive subjects, or any brief that could produce generic marketing copy. Establish a concrete recipient moment, reason-now, content anchor, and evidence boundary before drafting.
3. Read `references/email-types.md` for the closest playbook. For a multi-send or behavior-driven request, also read `references/journey-playbooks.md` and define entry, eligibility, branch, exit, and cooldown before writing the sequence.
4. Read `references/voice-and-tone.md` and infer the voice from the topic, user state, message job, stakes, and requested action. Do not ask the user to select rigid style parameters unless they explicitly request it.
5. Read `references/brand-guide.md` for colors, fonts, logo, links, and compatibility rules.
6. Read `references/metrics-and-governance.md` for any send-ready, recurring, segmented, multi-email, unsubscribe, or delivery-related request.
7. Read `references/html-template.md` for the boilerplate HTML skeleton and reusable blocks (grid, help cards, feature hero, prompt gallery, P.S., CTA, and unsubscribe footer).
8. Write the HTML email using inline styles, table-based layout, and brand colors from brand-guide.md. Keep the main visual system anchored in Macaron brand colors; use secondary accents only when they support the content or hierarchy.
9. Auto-generate a 1-sentence preheader that adds information rather than repeating the subject or headline.
10. Run the content and send-ready checks before handing off: the email has a specific situation, one clear action, no unsupported claims, useful image alt text, valid non-placeholder links, a visible unsubscribe path when applicable, and a mobile-safe layout.
11. Save the file to the user's `~/Desktop/edm/emails/` directory as `macaron-<type>-email.html` unless the user specifies another path. Open the file in the browser for visual preview when local UI access is available.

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
- Do not hide missing context behind generic copy. If a concrete fact is required, either ask for the smallest missing input, use an explicitly labeled assumption, or research a current public source when browsing is appropriate.
- When the topic could be time-sensitive (trend, holiday, cultural moment, industry change, or current event), decide whether freshness is part of the brief before writing. Do not add a made-up trend merely to make the email feel current.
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

## Output handoff

For a copy or HTML request, briefly state the resolved brief and assumptions before
the artifact when that helps the user review the result. Do not present invented
metrics as results. If the user asks for a sequence or send plan, include the exit
condition and suppression logic alongside the files.
