# Macaron Email Architecture

Use this reference to decide what an email is trying to do before choosing a layout.
The existing `get-started`, `winback`, `feature-announcement`, and `weekly-digest`
types are common playbooks, not an exhaustive taxonomy. A request may combine one
objective, one trigger, one audience state, and one format.

## The eight-field brief

Before writing copy or HTML, resolve these fields from the request. If the user did
not provide a field, make the smallest reasonable assumption and keep it visible in
the working brief rather than inventing product facts.

```text
objective: activation | adoption | retention | reactivation | education | feedback | transactional | community
trigger: signup | event | milestone | inactivity | release | schedule | request | system_event
audience_state: new | unactivated | activated | active | feature_eligible | at_risk | churned | reactivated
message_job: teach | inspire | reassure | remind | summarize | celebrate | ask
format: single_cta | checklist | feature_hero | prompt_gallery | digest | story | survey | notice
primary_cta: the one action that matters most
exit_condition: the event or state that stops this message or journey
metric: the primary success metric plus the guardrails
```

## Objective taxonomy

| Objective | User outcome | Typical Macaron examples |
|---|---|---|
| Activation | Reach the first meaningful value moment | First chat, first creation, first share |
| Adoption | Use a specific capability or workflow | New image mode, prompt workflow, export |
| Retention | Build a useful repeat habit | Weekly recap, creation ideas, progress |
| Reactivation | Return after meaningful inactivity | Winback, unfinished project reminder |
| Education | Understand how to get better results | Tips, examples, prompt walkthrough |
| Feedback | Tell us what worked or what is missing | Short survey, feature feedback |
| Transactional | Complete or understand a requested account event | Verification, receipt, security notice |
| Community | Participate, share, or learn with other creators | Discord invitation, showcase, event |

Use `transactional` only for requested or account-critical events. Do not add
promotional framing to a transactional message unless the user explicitly asks for it.

## Trigger taxonomy

- **Event-triggered:** a user action or product event occurs.
- **State-triggered:** a user enters a condition such as `unactivated` or `at_risk`.
- **Schedule-triggered:** a recurring date or cadence, such as a weekly digest.
- **Release-triggered:** a feature or product update becomes available.
- **Request-triggered:** the user explicitly asks for a link, result, or follow-up.
- **System-triggered:** an account, security, billing, or delivery event requires a notice.

Prefer an event or state trigger when the message depends on behavior. Use a
schedule only when the value of the email is inherently periodic.

## Audience state

Lifecycle stage is useful, but it is not enough on its own. Pair it with behavior or
eligibility when possible:

- `new`: recently registered, with little or no product history.
- `unactivated`: registered but has not reached the first meaningful value event.
- `activated`: has reached first value but may not have formed a habit.
- `active`: uses the product at a useful recurring cadence.
- `feature_eligible`: can use the relevant feature and has not used it yet.
- `at_risk`: activity has declined relative to the user's normal pattern.
- `churned`: has been inactive long enough to justify a reactivation attempt.
- `reactivated`: returned after a lapse; avoid treating this user as new.

Do not claim that a user performed an action, viewed a feature, or created a result
unless the sending data actually supports that claim.

## Message job

The message job describes the help the email provides, not the business department
that requested it:

- **Teach:** explain a next step or a feature.
- **Inspire:** show what is possible and provide a starting point.
- **Reassure:** reduce uncertainty, risk, or blank-page anxiety.
- **Remind:** bring an unfinished or valuable next step back into view.
- **Summarize:** reflect activity, progress, or highlights.
- **Celebrate:** recognize a milestone without manufacturing importance.
- **Ask:** request feedback, a decision, or a small contribution.

Choose one primary job. A secondary job may support it, but it should not create a
second competing CTA.

## Format and module mapping

Format is a presentation choice and should not be confused with lifecycle stage.
Use the existing blocks in `html-template.md` where they fit:

| Format | Best for | Typical modules |
|---|---|---|
| `single_cta` | One clear next step | Headline, short copy, CTA |
| `checklist` | Reduce activation friction | 2x2 checklist grid, CTA |
| `feature_hero` | Explain one capability | Hero image, benefit copy, CTA |
| `prompt_gallery` | Inspire creation | Thumbnail cards, prompt examples |
| `digest` | Periodic reflection | Stats, highlights, gallery |
| `story` | Build understanding or trust | Narrative, proof, CTA |
| `survey` | Collect a focused response | One question, response links |
| `notice` | Deliver requested account information | Clear status, supporting details |

When no existing format fits, compose a small custom block instead of creating a
new email type for a one-off layout.

## Routing examples

```text
get-started
  objective: activation
  trigger: signup or new-user state
  audience_state: new / unactivated
  message_job: reassure + teach
  format: checklist

feature-announcement
  objective: adoption
  trigger: release
  audience_state: feature_eligible
  message_job: inspire + teach
  format: feature_hero or prompt_gallery

weekly-digest
  objective: retention
  trigger: schedule
  audience_state: active
  message_job: summarize + celebrate
  format: digest

winback
  objective: reactivation
  trigger: inactivity state
  audience_state: at_risk / churned
  message_job: remind + reassure
  format: single_cta or story
```

If the request describes a sequence, read `journey-playbooks.md` before writing the
email. If it describes sending rules, read `metrics-and-governance.md` as well.
