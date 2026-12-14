# MyArsenal requirements

Draft for v0.1 · [Project overview](README.md) · [Dashboard mockup](image-1.png)

## Goal and scope

The first release serves the person maintaining their own dashboard. In one visit, they should be able to record a skill, add evidence if they have it, and log a habit. After a week, they should be able to tell which scheduled sessions they completed by looking at their habit history.

| Planned for v0.1 | Later releases |
| --- | --- |
| Personal dashboard, skill cards, habit check-ins, progress calendar, browser storage | Custom learning roadmaps, detailed documentation, automatic profile summaries, cloud storage, résumé builder, public portfolio showing entries the owner chooses to share |

## Dashboard

The owner writes a short introduction and enters short- and long-term career goals. Below the profile, separate carousels show skills and habits. Each section has its own add action, including when the section is empty. Returning owners see their saved cards and check-ins.

Hovering over a skill card previews its description. Clicking, tapping, or activating the card with a keyboard opens its details and any attached evidence. The dashboard calculates the skill count from the current cards.

## Skills

Each skill requires a name and a description. The owner decides when to list it as a current skill and sets their own proficiency. They can add a screenshot or photo as evidence, update the card, or delete it. Deleting a skill also removes the evidence saved with that card. A future roadmap will let the owner break a skill they want to learn into steps and document their progress as they finish them.

## Habits and progress

Each habit requires a name and a description. The owner sets a minimum for a completed session, such as ten minutes of bass practice. They can optionally choose practice days or attach evidence.

- Record at most one completion per habit per local calendar day. The owner can add, correct, or undo a check-in for today or an earlier date.
- Show one calendar square per day for each habit. Distinguish completed sessions, scheduled days without a check-in, and unscheduled days. Opening a square shows its date and status.
- For scheduled habits, show how many scheduled sessions the owner completed out of those due that week. For habits without a schedule, show the logged dates. The banner below the profile can suggest a habit with a missed session.

**Example.** Bass practice is scheduled for Monday, Wednesday, and Friday. By Sunday, the owner has logged Monday and Friday. The weekly summary reads **2 of 3 scheduled sessions completed**. Wednesday shows a missed session and Sunday shows an unscheduled day. Adding a check-in for Wednesday updates the summary to **3 of 3**.

## Saving and validation

Save entries, evidence, and habit history in the current browser so they survive a refresh. Identify any missing required field before saving. Warn the owner if an entry name is already in use. If a local save fails, show the failure, keep the edit available, and let the owner retry.

## Acceptance checklist

Use these checks when a working implementation is available.

- [ ] Add Python as the first skill. One card appears and the skill count changes from 0 to 1.
- [ ] Rename Python. The same card updates and the count stays at 1.
- [ ] Delete the only skill. Its saved evidence is removed, the count returns to 0, and the add action is visible in the empty section.
- [ ] Open skill details using only a keyboard, then by tapping the card on a phone.
- [ ] Mark the same habit complete twice on the same date. Only one completion counts.
- [ ] Undo today's check-in. Yesterday's record stays unchanged.
- [ ] Reproduce the bass practice example. The summary changes from 2 of 3 to 3 of 3 after the Wednesday correction.
- [ ] Refresh the page. Saved skills, their evidence, and habit history are still available.
