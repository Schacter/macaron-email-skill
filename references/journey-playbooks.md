# Macaron Journey Playbooks

Use these playbooks when the request involves more than one send, a behavioral
condition, or a required stop condition. A playbook is a reusable journey pattern;
it is not a rigid schedule. Adjust timing and thresholds to the product data supplied
by the user.

## Journey controls

Every journey should define:

1. **Entry:** the event or state that makes a user eligible.
2. **Eligibility:** the audience and product conditions required at send time.
3. **Sequence:** the message job and primary CTA at each step.
4. **Branch:** the behavior that changes the next step.
5. **Exit:** the success event, opt-out, or state that stops the journey.
6. **Cooldown:** how long to wait before allowing a similar journey again.

The default behavior is to stop a journey once its goal is achieved. Do not keep
promoting a feature after the user has already used it, and do not send a winback
message to a user who has returned.

## Activation journey

**Goal:** move a new user to the first meaningful value event.

```text
Entry: registration or first login
Eligibility: no first-value event yet
Step 1: reassure + teach the shortest useful next step
Step 2: provide examples or a checklist if the user still has not activated
Exit: first meaningful value event
Cooldown: reset after activation; do not re-enter as a new user
```

Use `get-started` as the default single-send version. For a series, keep each email
focused on one obstacle rather than repeating the same welcome message.

## Feature adoption journey

**Goal:** help eligible users try a specific capability.

```text
Entry: feature release or user becomes eligible
Eligibility: feature is available and user has not used it
Step 1: show the outcome and a concrete starting point
Step 2: show a second example or address the likely friction
Exit: first successful use of the feature
Cooldown: do not re-enter immediately after adoption
```

Use `feature-announcement` for a broadcast or first step. Use a hero, gallery, or
short walkthrough based on whether understanding or inspiration is the bottleneck.

## Retention and habit journey

**Goal:** reinforce useful recurring behavior without making the product feel noisy.

```text
Entry: recurring schedule or meaningful activity milestone
Eligibility: user has enough activity for the recap or suggestion to be useful
Step: summarize progress, surface one relevant next action, and link to the app
Exit: user changes preference, unsubscribes, or no longer meets the audience rule
Cooldown: respect the declared cadence
```

Use `weekly-digest` when the user's own activity is the content. Use an inspiration
email when the content is a set of new ideas rather than a personal recap.

## Reactivation journey

**Goal:** invite a lapsed user back with a low-pressure reason to return.

```text
Entry: inactivity or activity decline relative to the user's normal pattern
Eligibility: user has not returned since the last attempt
Step 1: remind the user of a relevant value or unfinished thread
Step 2: offer a fresh, concrete starting point only if appropriate
Exit: meaningful return activity
Cooldown: avoid repeated winback loops; respect a longer re-entry window
```

Use `winback` as the default one-send version. Do not use guilt, false urgency, or
claims about what the user remembers unless the data supports them.

## Feedback and research journey

**Goal:** collect one focused response from a user who has enough context to answer.

```text
Entry: meaningful usage milestone, support interaction, or explicit research cohort
Eligibility: user has not recently received another feedback request
Step: ask one clear question with a low-effort response path
Exit: response, opt-out, or expiry of the research window
Cooldown: cap repeated asks for the same topic
```

Keep the request separate from a promotional CTA unless the user asks for a combined
message and the two actions can remain unambiguous.

## Transactional and account notices

**Goal:** communicate a requested or account-critical event accurately.

```text
Entry: account, security, billing, verification, or delivery event
Eligibility: event data is complete and current
Step: state what happened and what action, if any, is required
Exit: the requested notice is delivered or the event expires
```

Use `notice` format and keep the copy factual. Do not force a marketing journey or
promotional framing onto an account notice.

## Sequence design rules

- One journey has one primary success event.
- Each send has one primary CTA.
- Branch on observable behavior, not guessed intent.
- Exit on conversion, opt-out, invalid eligibility, or journey expiry.
- Prefer a short series with clear stopping logic over an open-ended drip.
- Never use a later email to contradict a user's updated state.
