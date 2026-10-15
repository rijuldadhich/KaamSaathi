# Mock data and state contract

Use the existing project's conventions first. This document defines the meaning of the data, not a requirement to add a new state-management library.

## Suggested job shape

Each sample job should have a stable `id` and fields equivalent to:

- `id`: stable string.
- `trade`: electrician, plumber, carpenter, painter, cleaner, labourer, etc.
- `title`: short familiar job name.
- `description`: one or two plain-language sentences.
- `payAmount`: number.
- `payUnit`: per day, per task, or total (must be visible).
- `locationLabel`: realistic demo locality, clearly fictional where needed.
- `workHours`: e.g. “9 AM–5 PM”.
- `duration`: e.g. “1 day” or “3 days”.
- `paymentDateOrRule`: clear expected time/condition.
- `employerDisplayName`: fictional sample name for demo.
- `trustStatus`: e.g. `demo`, `not_checked`, or `warning`.
- `warningReason`: optional plain-language reason for a flagged sample listing.

## State that should remain consistent

- Current section/route.
- Selected language.
- Worker demo profile, if implemented.
- Saved job IDs.
- Accepted job IDs / My Work.
- Reported job IDs.
- Search/filter selection.

Use localStorage for only the minimal demo data needed to show persistence. Guard for invalid/missing stored values and fall back to sample defaults. Never store audio or secrets.

## Seed data rules

- Use a small and diverse set of jobs; include one flagged demo listing that asks for an unexplained upfront recruitment fee.
- Clearly present sample employer/listing information as demo data.
- Do not use real people's personal data.
- Ensure the same job ID has the same pay and terms in search, details and My Work.
- Include at least one empty filter state for testing.
