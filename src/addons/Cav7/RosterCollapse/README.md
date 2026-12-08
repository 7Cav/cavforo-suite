# 7Cav - Roster Collapse

XenForo add-on for the [7th Cavalry](https://7cav.us) that makes the position groups on the NF/Rosters roster page (`/rosters/`) collapsible.

Each group header gets an arrow and a member count, and a click on it opens or closes that group. A **Collapse all** control at the right of the roster tabs closes every group, so the page reads as a list of sections; it reads **Expand all** once nothing is open. While you scroll through a long group, its header stays at the top of the window, below the forum's sticky navigation.

## Requirements

- XenForo 2.3.0+
- NF/Rosters 2.1.0+

## Installation

Install the release zip through the admin panel, or copy `src/addons/Cav7/RosterCollapse` into your XenForo installation at the same path and run `php cmd.php xf-addon:install Cav7/RosterCollapse`.

## Behaviour to expect

- Every group starts open. A group stays the way a visitor left it, in that browser, for a year from their last click on it. The state lives in the browser's local storage, so guests get it too, and it never reaches the server or the page cache.
- State is per roster and per group: closing a group on one roster leaves the other rosters alone.
- On narrow screens, where XenForo lets the roster table scroll sideways, the group headers do not stay at the top. Collapsing still works there.
- A roster with no position groups has no group headers, so the page shows no collapse controls.

The add-on patches the vendor template `nf_rosters_roster_index` with three template modifications. If a vendor update moves that markup, the page falls back to the vendor's own uncollapsible layout, and `php cmd.php cav7-core:check-template-modifications` names the modification that stopped applying.
