# Macaron Email Types

Each entry below is a default playbook, not a complete email taxonomy. Before
selecting one, use `references/email-architecture.md` to identify the objective,
trigger, audience state, message job, and format. Adapt content per request; keep
brand and layout consistent. The tone notes below are directional starting points;
use `references/voice-and-tone.md` to adapt them to the topic and user context.

## get-started (New User Onboarding)

- **Audience**: New or unactivated users; use a concrete product eligibility rule when one is available
- **Goal**: Activate low-engagement new users
- **Structure**:
  1. Logo + headline (welcome + value prop)
  2. 2×2 grid checklist (4 cards): Start first chat / Try a template / Generate a video / Share with passcode
  3. CTA: "Open Macaron" → app link
  4. "Need more help?" section: 2 cards → Discord links
  5. Footer
- **Tone**: Encouraging, quick-win oriented
- **Preheader**: Auto-generated, 1 sentence teasing the checklist

## winback (30-Day Churn Recovery)

- **Audience**: Users whose activity has declined or stopped for a meaningful, declared window
- **Goal**: Reactivate lapsed users
- **Structure**:
  1. Logo + emotional headline ("we've missed you")
  2. Short body copy (nostalgic, low-pressure)
  3. CTA: "Come back to Macaron" → app link
  4. Footer
- **Tone**: Warm, personal, no guilt
- **Preheader**: Auto-generated, 1 sentence about coming back

## feature-announcement (New Feature Launch)

- **Audience**: All users or targeted segment
- **Goal**: Drive adoption of a new feature
- **Structure**:
  1. Logo + headline (feature name + value)
  2. Hero image or GIF (if available)
  3. 1–2 paragraphs explaining the feature
  4. CTA: "Try it now" → app link
  5. Footer
- **Tone**: Exciting, benefit-first, concise
- **Preheader**: Auto-generated, 1 sentence about the feature

## weekly-digest (Weekly Summary)

- **Audience**: Active users
- **Goal**: Maintain engagement with usage recap
- **Structure**:
  1. Logo + headline ("Your week with Macaron")
  2. Stats cards: messages sent, projects created, videos generated
  3. Highlight: featured creation from the week
  4. CTA: "Continue creating" → app link
  5. Footer
- **Tone**: Celebratory, data-driven
- **Preheader**: Auto-generated, 1 sentence about the week's stats

## General Rules

- Grid layouts: use `2×2` for checklists, `2×1` for help links
- First card in a grid can be highlighted with `border: 1.5px solid var(--brand-pink)` and tinted background
- All CTAs link to the app URL unless specified otherwise
- "Need more help?" section defaults to Discord
- No P.S. unless explicitly requested by the user
- Marketing/lifecycle emails include a clear unsubscribe link when `{{unsubscribe_url}}` is available
- Inactivity does not automatically call for more humor or intimacy; feature launches do not automatically call for more hype
