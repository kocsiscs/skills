# Conventions

How work lands in this repo, and the bug classes peculiar to it. The kocsiscs-skills skills read this file; where it disagrees with their defaults, this file wins.

## Commits

- **Subject**: <e.g. "Area: what changed (#ticket)", in English>
- **Body**: <e.g. "why, with measurements; decisions left out on purpose are named here">
- **One commit per ticket.** <or the repo's own rule>

## Pull requests and merging

- <e.g. "Every change goes through a PR; merge by squash or rebase only">
- <who reviews; what an approved PR may still get>

## Review feedback

- <e.g. "Answer a change request with a revert commit, never a force-push, so the reviewer's comment stays in place">

## Bug classes peculiar to this repo

Rules whose breach is a bug here, though it would not be one elsewhere. A hunt puts these into its brief.

- <e.g. "Usage is metered in the vendor layer, never in the solver: metering in both counts twice">
- <e.g. "A localized string changes in .resx, .hu.resx and .Designer.cs together">
