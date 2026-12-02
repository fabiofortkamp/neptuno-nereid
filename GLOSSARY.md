# Nereid

Nereid is a local-first task manager: OmniFocus's model of folders, projects
and defer/due dates, plus cross-project dependencies and repeating tasks that
can be checked or finished.

## Language

### Containers

**Folder**:
A container for projects and other folders.

**Project**:
A container for tasks, either *sequential* (one task at a time, in order) or
*parallel* (all tasks at once).
_Avoid_: List

**On hold**:
A paused project. Its tasks stay open but are not available, and still block
their dependents.
_Avoid_: Paused, someday

**Stalled**:
An active project with no open tasks. A prompt to complete it, drop it or add
the next task; never an automatic change.
_Avoid_: Empty, idle

**Inbox**:
The place for tasks not yet assigned to a project.

### Dates

**Defer date**:
The moment before which a task is not available.
_Avoid_: Start date

**Deferred**:
An open task whose defer date, or its project's, is in the future.
_Avoid_: Scheduled, snoozed

**Due date**:
A task's deadline.

**Overdue**:
Past its due date. A flag, not a state: an overdue task can still be
available.

### Actions

**Complete**:
Close a task because it is done. A repeating task is Checked or Finished
instead.
_Avoid_: Done (as a verb), check off

**Drop**:
Close a task or project because you decided not to do it. The record is kept
and can be reactivated.
_Avoid_: Cancel, abandon

**Reactivate**:
Set a task or project back to active after it was completed, dropped or (for
a project) put on hold. A task reactivated inside a completed or dropped
project stays closed until the project is reactivated.
_Avoid_: Reopen, uncomplete, restore

**Delete**:
Remove a task or project permanently, as if it never existed: for mistakes
such as typos or duplicates. Its dependents lose it as a prerequisite.
_Avoid_: Drop (which is a decision not to do it, and is kept)

### Availability

**Closed**:
A task that no longer needs doing: completed or dropped, or in a completed or
dropped project. Its opposite is **Open**. A task's own status never changes
because of its project's.
_Avoid_: Done, finished (Finish is a repeat term), "counted as dropped"

**Available**:
A task that can be worked on now.
_Avoid_: Ready, actionable

**Blocked**:
A task that would be available except for an open prerequisite.
_Avoid_: Waiting (as a state)

### Dependencies

**Dependency**:
A relation where task B *waits on* task A: B is blocked until A is closed.

**Prerequisite**:
A task another task waits on.
_Avoid_: Blocker, parent

**Waiting on**:
The list of a task's prerequisites, as shown to the user.

### Repeats

**Occurrence**:
One scheduled instance of a repeating task; what a Check logs.

**Occurrence date**:
The date the repeat rule produces for an occurrence. Its defer date and
occurrence due sit at fixed offsets from it.

**Check**:
Completing one occurrence of a repeating task; the task stays active and its
dates advance.
_Avoid_: Complete (for one occurrence)

**Finish**:
Completing a repeating task for good; it stops repeating and unblocks its
dependents.
_Avoid_: Complete (for a repeating task), end

**Occurrence due**:
The due date of each occurrence of a repeating task; advances on Check.

**Series due**:
The deadline for Finishing a repeating task; never advances.
