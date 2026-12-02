# 0013. A status changes only by an explicit action

- Status: Accepted
- Date: 2026-12-02

## Context

Completing or dropping a project leaves tasks inside it `active`. Under
rule 5 those tasks would block their dependents forever. OmniFocus treats
them as implicitly completed or dropped. The options were to cascade (write
`completed` or `dropped` onto each remaining task) or to derive it.

## Decision

A task's or project's status changes only by an explicit action on that
record. Ending a project writes nothing to its tasks. Instead the core
computes whether a task is **closed**: `completed` or `dropped`, itself or
through its project. Availability and dependencies use closed/open, never a
copied status.

The same principle means:

- Projects never auto-complete; an active project with no open tasks is
  **stalled**, and clients prompt.
- Checking the last occurrence of a repeat rule Finishes the task, because
  the Check is an explicit action on that task.

## Considered options

- **Cascade writes:** simple reads, but reactivating the project cannot tell
  which tasks the user ended and which the cascade ended, and every project
  change becomes a bulk write for sync to merge.
- **Forbid ending a project with open tasks:** safe but tedious.

## Consequences

- Reactivating a project restores its tasks exactly as they were.
- A dropped project may hold `active` tasks; clients show the task's own
  status with its project's ("active · project dropped").
- The core computes the impact of ending or reactivating a project (tasks
  closed or reopened, dependents freed or blocked) so clients can warn.
