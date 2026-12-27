# Audit rules

Product design rules live in frontglance `DESIGN.md`. This file only says how to audit against them.

Lior Haruvi owns `DESIGN.md`. Treat its rules as facts: anything that breaks one is a **Bug**, not a decision. Never flag what `DESIGN.md` allows, including everything under its "Intentional behaviour".

## How to judge findings

- **Bug vs decision:** a finding that breaks a rule in `DESIGN.md` is a Bug. A finding no rule covers is a decision for Lior (Trivial decision or UX/UI process, see `triage-rules.md`); don't call it a Bug.
- **Shared UI:** when a shared element breaks `DESIGN.md`'s same-on-every-screen rule, flag it once and list the screens.

## Never flag

Never flag anything under "Intentional behaviour" in `DESIGN.md`, or a gray that its "Colour and contrast" section allows. Also never flag:

- Blank (empty) values

## In the old file but not in DESIGN.md

Kept here until Lior decides whether they belong in `DESIGN.md`:

- Side-panel examples: section rows "Admin Accounts 1" and "Threats 3"; the section link "View in Activity Monitoring"; the attribute row "Reports To manager@mail.com"; "No information" shown in gray.
- "Don't question the size" for the 10px text style.
