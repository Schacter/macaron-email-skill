# Macaron Email Skill

An instruction skill for creating branded, production-minded HTML emails for Macaron
AI. It covers lifecycle, product, retention, feedback, community, digest, and
transactional email requests while keeping content specific and the HTML compatible
with common email clients.

## What this skill does

- Resolves the email's objective, trigger, audience state, message job, format, CTA,
  exit condition, and metric before drafting.
- Chooses a concrete recipient moment and content anchor so broad topics do not turn
  into interchangeable marketing copy.
- Applies Macaron's warm cream, gold-to-red gradient, Georgia headline, and card-based
  visual system.
- Produces table-based, inline-styled HTML with Outlook fallbacks, responsive rules,
  preheader text, alt text, and a visible unsubscribe path when applicable.
- Handles one-off emails and multi-send journeys with eligibility, branching, exit,
  cooldown, suppression, and send-ready QA.

## Repository map

| Path | Purpose |
|---|---|
| [`SKILL.md`](SKILL.md) | Entrypoint and routing workflow |
| [`agents/openai.yaml`](agents/openai.yaml) | UI metadata and default prompt |
| [`references/email-architecture.md`](references/email-architecture.md) | Eight-field email brief and taxonomy |
| [`references/content-strategy.md`](references/content-strategy.md) | Specificity, scenarios, freshness, and research gates |
| [`references/email-types.md`](references/email-types.md) | Default single-send playbooks |
| [`references/journey-playbooks.md`](references/journey-playbooks.md) | Behavioral sequences and stopping logic |
| [`references/brand-guide.md`](references/brand-guide.md) | Colors, typography, links, and compatibility |
| [`references/voice-and-tone.md`](references/voice-and-tone.md) | Contextual Macaron voice |
| [`references/html-template.md`](references/html-template.md) | Reusable email skeleton and blocks |
| [`references/metrics-and-governance.md`](references/metrics-and-governance.md) | Metrics, suppression, unsubscribe, and QA |

## Default playbooks

- `get-started`: activation and first meaningful value
- `feature-announcement`: adoption of a specific capability
- `weekly-digest`: recurring activity recap or inspiration
- `winback`: respectful reactivation after inactivity

These are starting points, not a closed list. The skill can compose other formats
when the user's objective and content require them.

## Using the skill

Ask for a Macaron email or invoke the skill explicitly. Provide the audience, goal,
topic, available product facts, CTA destination, and any timing or segmentation rules
when known. Missing information is handled with minimal labeled assumptions rather
than invented behavior or performance claims.

Generated HTML defaults to `~/Desktop/edm/emails/` unless another path is requested.

## Validation

Run the skill validator from the Codex skill-creator package:

```bash
python3 /Users/schacter/.codex/skills/.system/skill-creator/scripts/quick_validate.py \
  /Users/schacter/Documents/ChatGPT/skills/macaron-email
```

The validator checks the skill structure and frontmatter. For an actual email,
also review the rendered HTML at desktop and mobile widths and verify every final
link, image fallback, unsubscribe path, and sending-system header separately.
