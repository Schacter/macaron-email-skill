# Macaron Email Metrics and Governance

Use this reference whenever a request involves audience selection, recurring sends,
multiple emails, delivery rules, unsubscribe behavior, or a send-ready HTML file.
The purpose is to make the email useful and governable, not to turn every request
into a reporting project.

## Objective to metric mapping

Choose one primary metric that reflects the stated objective. Opens can be a
diagnostic signal, but should not be the only success measure.

| Objective | Primary metric | Useful guardrails |
|---|---|---|
| Activation | First-value event rate | Click rate, unsubscribe rate |
| Adoption | First successful use of the feature | Repeat use, unsubscribe rate |
| Retention | Return or meaningful activity after send | Complaint rate, frequency |
| Reactivation | Meaningful return within the chosen window | Unsubscribe and complaint rate |
| Education | Completion of the taught action | Click-to-action rate |
| Feedback | Response or survey completion rate | Abandonment, repeat-ask rate |
| Transactional | Successful completion of the requested action | Delivery and bounce rate |
| Community | Qualified join or participation | Unsubscribe, low-quality joins |

## Eligibility and suppression

Before a marketing email is send-ready, confirm:

- the user is eligible for the stated audience and the relevant feature or event;
- global unsubscribe and campaign/list suppression are checked before sending;
- a user who completed the goal is removed from the remaining journey;
- duplicate sends are deduplicated across overlapping campaigns where possible;
- a frequency cap or cooldown exists for recurring and reactivation messages;
- invalid, bounced, or blocked addresses are excluded;
- personalization is based on available data and does not imply unsupported behavior;
- the body includes a clear unsubscribe link using `{{unsubscribe_url}}` when the
  message is a marketing or lifecycle email.

The sending system should also add the appropriate `List-Unsubscribe` and
`List-Unsubscribe-Post` headers. These are transport-level headers and cannot be
replaced by HTML alone. Do not invent provider-specific header syntax in the email
body.

## Journey governance

For a sequence, define the following before creating multiple files:

```text
entry_condition
goal_event
exit_condition
max_sends
minimum_delay
cooldown_after_exit
suppression_rules
```

If the user has not provided thresholds, use qualitative language such as
"after meaningful inactivity" in the brief and avoid presenting an arbitrary number
as a product fact. Existing defaults such as approximately 30 days for winback are
starting points, not universal rules.

## Send-ready QA

- One primary CTA is obvious above the fold or after the first meaningful content.
- The preheader adds information rather than repeating the subject or headline.
- Every image has useful alt text and a stable fallback when images are blocked.
- The HTML uses the compatibility rules in `brand-guide.md` and `html-template.md`.
- The mobile layout remains readable at narrow widths.
- The footer identifies why the recipient is receiving the email and provides the
  unsubscribe path when applicable.
- Links use the intended destination and do not contain placeholder URLs in the
  final artifact.
- The tone does not manufacture urgency, personal history, or user behavior.

## Reporting language

When results are not available, describe the intended metric rather than inventing
performance. When results are available, separate:

- **Outcome:** whether the user completed the desired action.
- **Engagement:** whether the email helped the user get there.
- **Deliverability:** whether the message was accepted and reached the inbox.
- **Negative signal:** unsubscribe, complaint, bounce, or suppression volume.
