# Test Plan and Test Cases

> **In plain words:** how the prototype was tested and what each test checks.

## Test approach

| Item | Detail |
|---|---|
| What was tested | The three-screen Google AI Studio prototype |
| Types of testing | Functional QA testing, then regression testing after defect fixes |
| Who tested | I coordinated the testing, which was carried out with Claude. I reviewed the defects and confirmed the results |
| Test data | The prototype's sample data (simulated players and clips) |
| Not tested | Real AI accuracy, performance, security, accessibility, or usability testing with real coaches and families |

**This is testing of a prototype, not validation with customers.** It shows the workflow behaves as specified. It doesn't show that real coaches or families would use it, or how accurate a real AI model would be.

## Test cases

The test cases below are organised by requirement. The **Basis** column shows where each one comes from.

| ID | Test | Requirement | Expected result | Basis |
|---|---|---|---|---|
| TC-01 | Open a Needs Review clip in Coach Review | FR-01, FR-14 | The AI-suggested player, detected jersey number and confidence indicator are shown | Feature behaviour |
| TC-02 | Confirm the suggested player | FR-02 | The clip becomes Verified for that player | Feature behaviour |
| TC-03 | Select a player in the dropdown, then select Confirm Player | FR-03 | The clip is assigned to the selected player | **DEF-01** retest |
| TC-04 | Change a clip to a different player | FR-04 | Verified for the new player; appears in the new player's reel only | Regression: player corrections |
| TC-05 | Mark a clip as unidentified | FR-05, FR-07 | State is Unidentified; the clip appears in no reel | Regression: unidentified clips |
| TC-06 | View Verified Reels with a mix of clip states | FR-06, FR-07, FR-12 | Only Verified clips are shown in reels | Feature behaviour |
| TC-07 | Make a decision, then check the audit history | FR-08, FR-10 | The decision is recorded with the AI suggestion, final decision, reviewer and time | Regression: audit history |
| TC-08 | Repeat the same decision on a clip | FR-09 | No duplicate entry in the history | **DEF-02** retest |
| TC-09 | Make a decision and return to the dashboard | FR-11 | Counts and queue show the clip's new state | Regression: dashboard updates |
| TC-10 | Make several decisions, then select Reset Sample Data | FR-13 | Clips, counts, reels and audit history return to their starting state | Regression: reset behaviour |

### Additional checks from the portfolio review

These checks were added while preparing this repository. They test FR-15, which was written after the original testing. They were run against the **submitted prototype version**, which is kept unchanged.

| ID | Test | Requirement | Expected result | Result on the submitted version |
|---|---|---|---|---|
| TC-11 | Compare every Verified clip with the audit history | FR-15 | Each Verified clip has a matching coach decision | ❌ Not met: 6 of 8 Verified clips have no entry (L-01) |
| TC-12 | Compare each clip's AI suggestion and confidence with its audit record | FR-15 | They match on All Clips, Coach Review and the audit history | ❌ Not met for Clip 009 (L-02) |

*Note:* the regression areas confirmed in testing were player corrections, unidentified clips, dashboard updates, audit history and reset behaviour. The step-by-step scripts and the number of individual checks run weren't kept, so this table describes the test coverage rather than a run log.
