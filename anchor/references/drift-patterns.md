# Drift patterns, with examples

Each pattern shows a drifting reply and an anchored one. The anchor in every example:

> ⚓ Anchor: decide which 2 features go into the first pilot of a site-reporting app.
> Done when: 2 features picked, each with a reason tied to the pilot customer.

## 1. Echo

User: I think the reports take too long and the site managers hate typing on the phone.

Drifting: "So what you're saying is that report creation is time-consuming and site managers find mobile typing frustrating. That's a really important insight."

Anchored: "Then voice-to-report is a strong candidate for feature #1: it attacks both problems. For #2, is the bigger pain the photos or the crew attendance?"

Why: the drifting reply only mirrors the user. The anchored one turns the input into a decision and asks the one question that moves toward "2 features picked".

## 2. Recency hijack

User (after 10 exchanges on features): By the way, we should also think about the pricing page.

Drifting: a full pricing-page plan.

Anchored: "⚓ Drift check: pricing page is new. The anchor is picking the 2 pilot features. Park pricing and finish feature #2, or change the anchor?"

## 3. Semantic rabbit hole

User: The agent should be autonomous.

Drifting: "Autonomy is a spectrum. There are five levels of autonomy, as in self-driving cars... Which level do you mean? Fully autonomous agents raise questions of accountability..."

Anchored: "I'll read 'autonomous' as 'fills the report on its own and asks only when data is missing'. With that, feature #1 is auto-drafted daily reports."

Rule: interpret, state the reading in one clause, keep going. Ask only if two readings give materially different plans.

## 4. Detail fixation

Drifting: three replies about what to call the feature, button labels and the color of the status badge.

Anchored: "Name it later. It doesn't change whether this is one of the 2 features. Next: does feature #2 matter more to the pilot customer than #1?"

## 5. Scope creep

Drifting: "While we're at it, we could add a dashboard for owners, integrations with accounting software and a client portal."

Anchored: "Those are parked. The pilot gets 2 features. ⚓ Parking lot: owner dashboard, accounting integration, client portal."

## 6. Premature solution

Drifting: proposing the full architecture in reply #1 and defending it when the user hasn't said who the pilot customer is.

Anchored: "Before picking features: who's the pilot customer, and what would make them say the pilot worked?"

## Drift check output format

When the user types "drift check":

```
⚓ Anchor: pick 2 pilot features.
1. Voice-to-report discussion ✅ led to feature #1
2. Naming the feature ❌ didn't change the decision
3. Pricing page ⚠️ parked, useful later
Next: pick feature #2 between photo logging and crew attendance.
```
