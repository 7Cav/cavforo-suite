# ADR-0003: A closed ticket whose key is quiet for a week ends its link

- **Status:** Accepted
- **Date:** 2026-12-12
- **Amends:** [ADR-0002](0002-a-call-with-an-alert-key-joins-its-ticket.md),
  whose consequence "An alert that fires in July and again in October reopens
  July's ticket" this replaces. The rest of ADR-0002 stands.

ADR-0002 kept a link until staff locked, deleted or merged its ticket. Staff
rarely lock a resolved alert ticket, so a key named in July still reached
July's ticket in December. A firing call then reopened a ticket months old for
a new problem, and staff found the new reply under the old problem's history.

A link to a closed ticket now ends 7 days after the last call with its key.
Every call with a key dates its link, whether it opened the ticket or replied.
When the next call finds the ticket closed and the date 7 days old or more, it
acts as if the key linked nothing. A firing call opens a new ticket, and an
all-clear opens one and closes it at once. A ticket that is not closed keeps
its link however long the key is quiet.

Closed means what it means everywhere else in the hook: the ticket's status
has NF/Tickets' `is_close` flag. On this board those are Resolved, Closed and
Posted. HOLD, Backlog and the other working statuses are open.

## Considered options

- **End every quiet link, open or closed.** healthchecks.io calls once when a
  check goes down and once when it comes back. A check down for more than 7
  days would send its up to an ended link. The up would open and close a
  ticket of its own, and the down's ticket would stay open with no one told
  it recovered. An open ticket is still someone's problem, so its link stays.
- **Count from the close, not from the last call.** NF/Tickets 2.12.2 has a
  `last_status_change_date` column, but sets it only when it rebuilds a
  ticket, never when the status changes. The hook would have to record the
  close itself, and a close by staff would go unrecorded. The hook already
  writes to the key's row on every call.
- **Count from the ticket's last message.** A staff reply would keep an old
  alert's link alive. The question is whether the caller is still talking
  about the same thing, which only its own calls answer.
- **A per-hook setting for the limit.** One week covers Grafana's 4-hour repeat
  and a weekend of flapping. No caller has asked for another value.

## Consequences

- An alert that clears and fires again within a week reopens its ticket, as
  before, so a flapping alert stays on one ticket.
- An alert that fires again after a week opens a new ticket, and NF/Tickets
  notifies the category as for any new ticket. The old ticket stays as it was.
- An all-clear that arrives a week or more after its ticket closed opens a
  ticket and closes it at once, as an all-clear with no ticket does. A caller
  that sends all-clears on a schedule, rather than once per recovery, leaves
  one closed ticket a week.
- Upgrading from 1.1.0 leaves every existing key with no date. A key whose
  ticket is closed ends its link at the next call, so months-old tickets stop
  reopening from the upgrade on. A ticket closed the day before the upgrade
  gets a new ticket in its place, once.
- Locking stays the way to end a link at once.
