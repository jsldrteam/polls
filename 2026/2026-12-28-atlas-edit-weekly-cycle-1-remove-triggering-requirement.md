---
title: Atlas Edit Weekly Cycle Proposal - December 28, 2026 (1 of 3) - Remove Triggering Requirement for Atlas Edit Weekly Cycle Proposals
summary: This Atlas edit removes the requirement for an Aligned Delegate to trigger Atlas Edit Weekly Cycle Proposals.
discussion_link: https://forum.skyeco.com/t/atlas-edit-weekly-cycle-proposal-week-of-2026-12-28/28632
parameters:
    input_format:
        type: single-choice
        abstain: [0]
    victory_conditions:
        - {
            type: 'and',
            conditions: [
                { type : plurality },
                { type : comparison, comparator : '>=', value: 480000000 }
            ]
        }
        - {type : default, value : 2 }
    result_display: single-vote-breakdown
version: v2.0.0
options:
   0: Abstain
   1: Yes
   2: No
start_date: 2026-12-28T16:00:00
end_date: 2026-12-31T16:00:00
---

# Atlas Edit Weekly Cycle Proposal - December 28, 2026 (1 of 3) - Remove Triggering Requirement for Atlas Edit Weekly Cycle Proposals

The Core Facilitators have placed an [Atlas Edit Weekly Cycle Proposal](https://sky-atlas.io/#14e99d92-71fc-44d9-9dbf-933bce2e1b32) into the [voting system](https://vote.sky.money/polling) [on behalf of Ranked Delegate Bonapublica](https://forum.skyeco.com/t/atlas-edit-weekly-cycle-proposal-week-of-2026-12-28/28632/2). This Governance Poll will be active for three days beginning on Monday, December 28 at 16:00 UTC.

**This is a binary vote.**

- **You may vote for a single option.**
- **You should vote for the option which you prefer.**
- **If you would accept either option, you should vote 'Abstain'.**

## Review

The community may vote in this poll to express support or opposition to the following Atlas Edit Weekly Cycle Proposal:

- [Atlas Edit Pull Request](https://github.com/sky-ecosystem/next-gen-atlas/pull/421)
- [Proposal Discussion Thread](https://forum.skyeco.com/t/atlas-edit-weekly-cycle-proposal-week-of-2026-12-28/28632)

A brief summary of this Atlas Edit has been provided by the Author and is shown below:

*Replaces the Triggering Requirement for Atlas Edit Weekly Cycle Proposals: a Proposal goes to a Governance Poll if it is submitted by Core GovOps or sponsored by a SKY holder or delegate with at least 480,000,000 SKY deposited in the DSChief. Requires each Governance Poll to cover one subject, with housekeeping edits allowed to be combined, and the final text to be posted by Friday at 08:00 UTC.*

## Outcomes

This poll implements a **Minimum Positive Participation** value. The Minimum Positive Participation for Atlas Edit Weekly Cycle Proposals is currently set to **480,000,000 SKY**.

**If the votes for the 'Yes' option exceed the votes for the 'No' option AND the votes for the 'Yes' option equal or exceed 480,000,000 SKY, then the following actions will be taken:**

- The associated Pull Request will be merged into The Atlas.

---

## Resources

If you are new to voting in the Sky Protocol, please see the [voting guide](https://manual.makerdao.com/governance/voting-in-makerdao/on-chain-governance) to learn how voting works.

Additional information about the Governance process can be found in the [Operational Manual](https://manual.makerdao.com).

To add current and upcoming votes to your calendar, please see the [Sky Governance Calendar](https://manual.makerdao.com/makerdao/calendars/governance-calendar).
