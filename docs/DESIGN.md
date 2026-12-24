# Design principles: Home Watch

Draft from `README.md` and `public/`. This file is thin because the visual rules were not written down anywhere I could read; Jim should add them.

## Purpose

Answer "is everything fine at both houses?" in a glance from a phone, and "what exactly is wrong and since when?" in one more.

## Patterns

- Grouped by home, then by device.
- Each device shows its state, when it reported and how stale that is.
- Problems rise to the top; normal readings stay quiet.
- An Unassigned group appears only when it has devices.
- Sample mode is labeled as illustrative so it is never mistaken for the real houses.

## Rules

- Responsive: one column on a phone.
- State is conveyed by words and icons as well as color.
- Never present a stale reading with the same weight as a fresh one.
- Plain HTML, CSS and JavaScript in `public/`; no framework.
