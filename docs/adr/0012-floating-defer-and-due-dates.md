# 0012. Floating defer and due dates

- Status: Accepted
- Date: 2026-12-02

## Context

Defer and due dates were leaning towards UTC instants. Two cases break that:
a weekly 09:00 repeat drifts to 10:00 local after a DST change, and a task
due "Friday" set in Lisbon reads "Thursday 23:00" in Boston.

## Decision

Defer and due dates are **floating local date-times** with no zone:
`"2026-12-04T09:00"`, or date-only `"2026-12-04"` (start of day for defer,
end of day for due). They mean the wall clock wherever the device is.
Comparisons with "now" use the device's local time, and repeat rules run in
floating time.

Record timestamps (`createdAt`, `updatedAt`, `completedAt`, `droppedAt`, the
Check log) stay **UTC instants**: they record when something happened.

## Consequences

- No time-zone conversion or DST math anywhere in the core.
- Two devices in different zones may disagree briefly on whether a task is
  deferred; acceptable for one person.
- Pinning a date to a specific zone ("09:00 New York time") is a possible
  later addition: an optional zone on the date. Not planned.
