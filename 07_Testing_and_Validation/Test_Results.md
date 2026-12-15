# Test Results

> **In plain words:** what testing found, what was fixed, and what was confirmed afterwards.

## Defects found

| ID | Defect | What went wrong | Why it mattered | Status |
|---|---|---|---|---|
| DEF-01 | **Confirm Player ignored the selected player** | When the coach selected a player in the dropdown and then selected Confirm Player, the selection was ignored | This is the exact failure the feature exists to prevent: a clip could be assigned to a player other than the one the coach chose | **Fixed** and retested (TC-03) |
| DEF-02 | **Duplicate audit records** | Repeating a decision could create duplicate entries in the audit history | A history with duplicates is harder to rely on when checking what happened | **Fixed** and retested (TC-08) |

The fixes were made in the prototype and confirmed by retesting (TC-03 and TC-08). The root causes and exact reproduction steps weren't recorded beyond what is described above (open question OQ-13).

## Regression testing

After the fixes, regression testing confirmed that these areas worked as intended:

| Area | Result |
|---|---|
| Player corrections | ✅ Worked as intended |
| Unidentified clips | ✅ Worked as intended |
| Dashboard updates | ✅ Worked as intended |
| Audit history | ✅ Worked as intended |
| Reset behaviour | ✅ Worked as intended |

## Check of the published prototype

On 15 December 2026, while preparing this repository, I ran the [suggested walkthrough](../06_Interactive_Prototype/README.md#suggested-walkthrough-about-3-minutes) against the published prototype, with AI assistance. It confirmed that:
- choosing a different player in the dropdown and selecting **Confirm Player** assigns the chosen player, and the clip then appears in that player's reel;
- once a clip has been decided, it can't be decided again until **Reset Sample Data** is used, so a decision can't be repeated;
- **Mark Unidentified** keeps the clip out of every reel;
- the dashboard counts and the audit history update after each decision;
- **Reset Sample Data** restores the clips, counts and audit history to their starting state.

## Sample-data limitations found in the portfolio review

The same review checked the preset sample data against the audit history. It found three limitations in the **submitted prototype version**. They are documented, but **not fixed**, because the submitted version is kept unchanged:

| ID | Finding | Test | Proposed improvement |
|---|---|---|---|
| L-01 | Six clips (004–008 and 010) start as Verified with no coach decision in the audit history | TC-11 ❌ | PI-01: start them as Needs Review |
| L-02 | Clip 009 shows the AI suggesting Emma Carter (#14) at 95%, but its audit record shows Olivia Brown (#4) at 68%, changed to Emma Carter | TC-12 ❌ | PI-02: align the clip's AI fields with the audit record |
| L-03 | Dashboard wording ("low-confidence", "flagged") implies a confidence threshold. The 80% and 50% bands are display indicators only (confirmed in the code) | Wording review | PI-03: new dashboard wording |

Details are in the [prototype documentation](../06_Interactive_Prototype/README.md#known-prototype-limitations). These limitations are in the **preset starting data and wording**. Decisions made during a session are recorded correctly.

## What these results show, and what they don't

| They show | They don't show |
|---|---|
| The prototype follows the workflow rules: only verified clips reach reels, and unidentified clips are excluded | How accurate a real AI model would be |
| The two defects were fixed without breaking the main workflow | Whether real coaches would find the workflow quick and usable |
| Decisions made in a session are recorded correctly in the audit history | That the preset sample data is fully consistent (it isn't: L-01, L-02) |
| Defects that would undermine trust were caught before the prototype was finalised | Any effect on families' trust or on business results |

## Lessons from testing

- **DEF-01 shows why the feature needs testing at all.** A button that looks right but saves the wrong player recreates the very problem the feature is meant to solve.
- **Check the sample data, not just the behaviour.** The workflow worked, but the preset data didn't fully follow the product's own rules (L-01, L-02). A data-consistency check (TC-11, TC-12) should be part of the test plan from the start.
- **Requirements were made more precise afterwards.** FR-03 (confirm assigns the selected player) and FR-09 (no duplicate history entries) are now stated explicitly, so they can be tested directly.
