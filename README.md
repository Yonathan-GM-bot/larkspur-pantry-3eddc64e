# Larkspur Pantry

Made by the TRP2 delivery harness. Desk: **fallback** (a guarded generic desk: a model proposes, code checks every action).

`mold.yaml` is what discovery learned (JSON, valid YAML); each rule cites the question or policy page it came from, and each default says why.

## Rules

- **r1** (policy:changes): Customers may skip, pause or change their box up to 48 hours (2 days) before the scheduled delivery day.
- **r2** (policy:changes): If a meal is missing or damaged, refund the meal price to the customer's card when the issue is reported within 7 days.
- **r4** (q:topic-declan-1): Each delivery day has a packing cutoff in Irish time: Tuesday boxes close Sunday 18:00, Thursday boxes close Tuesday 18:00, Saturday boxes close Thursday 18:00; changes after the cutoff apply to the following week.
