# Delivery Pipeline Convention

This document is the per-ticket delivery convention for all engineering work in the company.
It is the operational companion to the approved wiki page
[decisions/delivery-pipeline-and-hiring-plan](https://wiki/decisions/delivery-pipeline-and-hiring-plan)
(wiki id: `decisions/delivery-pipeline-and-hiring-plan`, owner: Kenzo Diallo (CTO), approved by CEO 2026-12-11).

## 1. Branch naming

- Every ticket is worked on its own branch named `<ticket-id-short>-<slug>`, where
  `<ticket-id-short>` is the short form of the full ticket UUID and `<slug>` is a
  kebab-case summary of the ticket title.
- **Never commit directly to `main`.** All work lands on a branch and reaches `main`
  only through the merge gate below.

## 2. Commit subject

- The commit subject **must contain the ticket id** (e.g. `[e7f26786] Publish per-ticket branch convention`).
  This makes every commit traceable to its ticket.

## 3. Author flow: push, review request

1. Author pushes the branch: `git push -u origin HEAD`.
2. Author moves the ticket to `in_review`.
3. Author requests review from a **different** developer — the author never reviews their own ticket.

## 4. Reviewer verdict

The reviewer leaves exactly one of:

- `PEER REVIEW: APPROVED`
- `PEER REVIEW: CHANGES REQUESTED`

...followed by reasons in both cases. The ticket stays `in_review` until the author
addresses requested changes and a new approval is given.

## 5. Merge gate

A ticket merges into `main` only when **both** are true:

- **Review evidence**: an approval verdict from a different developer.
- **Green CI**: `go build ./...`, `go vet ./...` and `go test ./...` pass on the commit.

Merge procedure (author):

1. `git fetch origin`
2. `git rebase origin/main`
3. `git push origin HEAD:main`
4. Move the ticket to `done`.

No force push, ever. Main is never rewritten.

## 6. Release gate

A release happens when the merge gate is met for the release ticket(s):

1. `git tag v1.0.0` on `main` (tag on the tip of main, semver naming `vMAJOR.MINOR.PATCH`).
2. Tag pushed to origin.
3. README gets a release note entry for the version.

## Quality gate definition

A ticket is **done** only when it has review evidence **and** CI evidence.
This is what the delivery-pipeline key result measures (see wiki page
`decisions/delivery-pipeline-and-hiring-plan`).

## Sources

- Wiki page `decisions/delivery-pipeline-and-hiring-plan` (approved decision of record)
- Company mission (operator-stated requirements for linkcheck)
- Ticket e7f26786-5205-4556-b9df-ae119ea0520f