# Interactive Prototype

> **In plain words:** a clickable model of the coach-verification workflow. It was built to try out and test the idea, and it is not a working product.

**▶ [Open the prototype](https://sideline-reel.ai.studio/)**: the **submitted prototype version**. It is public, needs no sign-in, and is kept unchanged on purpose. The screenshots below are from this version.

## About the prototype

| Item | Detail |
|---|---|
| Built with | Google AI Studio |
| Screens | Review Dashboard, Coach Review, Verified Reels (connected) |
| AI identification | **Simulated**: jersey numbers, suggestions and confidence values are preset sample data, not output from a recognition model |
| Sample data | One fictional youth team and match: 12 clips, 6 players and 1 coach. All names are fictional |
| Images | The match images are **AI-generated**. Their files carry Google's AI-generated media labels, and no real children appear |
| Version | The **submitted version**. It is preserved exactly as submitted, so the [known limitations](#known-prototype-limitations) below have **not** been fixed in it |
| Status | A prototype for demonstration and testing. It is not used by real clubs, coaches or families |

## How the screens connect

```mermaid
flowchart LR
    A["Review Dashboard"] -->|"Review Clip / Start Next Review"| B["Coach Review"]
    B -->|"Decision saved; counts and history update"| A
    A --> C["Verified Reels"]
    B -.->|"Verified clips only"| C
```

---

## 1. Review Dashboard

![Review Dashboard](screenshots/review_dashboard.png)

The coach's starting point for a match. It shows:
- **summary counts:** clips processed, verified, awaiting coach review and marked unidentified;
- the **Coach Verification Queue**, filterable by *Awaiting Review*, *All Clips*, *Verified* and *Unidentified*, plus a search box;
- each flagged clip's **AI-detected jersey number, suggested player and confidence**;
- the **Verification Audit History**, which compares the original AI suggestion with the coach's final decision, along with the reviewer and the time.

*Note:* the subtitle reads "Verify low-confidence AI jersey identifications…". That wording suggests a confidence threshold, which the prototype doesn't actually use (see limitation L-03).

## 2. Coach Review

![Coach Review](screenshots/coach_review.png)

Where the coach decides on one clip:
- a simulated match frame with an **AI detection box** around the player, and *Hide Detection Box*, *Zoom Jersey* and *Restart* controls;
- an **AI Jersey Analysis** panel with the detected jersey number, the suggested player, a confidence indicator and a short reason (for example, "side stride angle partially obscures the leading digit");
- **Assign Roster Player:** a dropdown of candidate players matched to the detected digits;
- three decisions: **Confirm Player**, **Change Player** and **Mark Unidentified**;
- the **audit history for that clip**, once a decision has been made.

The confidence indicator has three bands: *High confidence* (80% and above), *Needs confirmation* (50–79%) and *Low confidence / unreadable* (below 50%). These bands are **display indicators only**: they change the indicator's colour and label, and they don't accept, reject or route any clip. This was confirmed in the prototype's code.

## 3. Verified Reels

![Verified Reels](screenshots/verified_reels.png)

The family-facing result. Personalised reels are grouped by player, and each contains **only verified clips**. A summary line shows how many verified clips there are and how many unidentified clips were excluded. Reels can be filtered by player.

---

## Reset Sample Data

**Reset Sample Data** returns the prototype to its starting state, so each demonstration or test run begins the same way.

## How the sample data starts

| Item | Starting state |
|---|---|
| Clips | 12: **3** Needs Review, **8** Verified, **1** Unidentified |
| Audit history | 3 entries: Clip 011 confirmed, Clip 009 changed to another player, Clip 012 marked unidentified |

## Known prototype limitations

A detailed review of the submitted version, carried out while preparing this repository, found three issues in its **sample data and wording**. They were not part of the original testing scope (see [Test Results](../07_Testing_and_Validation/Test_Results.md)). The submitted version is preserved as it is, so **these issues are still present in it**.

| ID | Limitation | Where you can see it | Why it matters |
|---|---|---|---|
| L-01 | **Six clips start as Verified without a coach decision.** Clips 004, 005, 006, 007, 008 and 010 are preset as Verified, but there is no matching entry in the audit history. Only Clips 009 and 011 have one | Review Dashboard (All Clips), Verified Reels, audit history | Breaks the rule that a clip reaches a reel only after a coach decision, and makes the audit history incomplete |
| L-02 | **Clip 009's AI suggestion doesn't match its audit history.** All Clips and Coach Review show the AI suggesting Emma Carter (#14) at 95% confidence. The audit history records the original AI suggestion as Olivia Brown (#4) at 68%, changed by the coach to Emma Carter (#14) | All Clips, Coach Review (Clip 009), audit history | The record of what the AI suggested should be the same everywhere; otherwise the audit can't be trusted |
| L-03 | **Dashboard wording implies a confidence threshold.** The subtitle says "Verify low-confidence AI jersey identifications…" and a card says "Flagged for jersey confirmation", but the confidence bands are display indicators only | Review Dashboard, Coach Review ("Flagged clips") | Suggests an automatic threshold decides which clips need review, which contradicts design decision D-06 |

None of these issues affects the behaviour that was tested: confirming, changing, marking unidentified, dashboard updates, audit entries for new decisions, and reset.

## Proposed improvements (not implemented)

These changes are **proposed only**. They have not been made to the submitted prototype.

| ID | Proposed improvement | Fixes |
|---|---|---|
| PI-01 | Set Clips 004, 005, 006, 007, 008 and 010 to **Needs Review** (or add a recorded coach decision for each), so every Verified clip has a matching audit entry | L-01 |
| PI-02 | Make Clip 009's AI fields match its audit history: detected **#4 (or #14)**, suggested **Olivia Brown (#4)**, **68%**, with the coach's change to Emma Carter (#14) | L-02 |
| PI-03 | Change the subtitle to **"Review AI-suggested player identifications before clips are added to personalised reels."** and replace "flagged" wording with "awaiting a coach decision" | L-03 |
| PI-04 | Make sure **Reset Sample Data** restores the corrected starting state | L-01, L-02 |

With PI-01 and PI-02 applied, the starting state would be 12 processed, 2 Verified, 9 Needs Review and 1 Unidentified, and the reels would start with Clips 009 and 011 only.

**For a production-ready workflow:** a clip should only become Verified through a recorded coach decision. Each audit entry should be created from the same decision that changes the clip, so the clip's data and its history can never disagree. An automatic data-integrity check should flag any Verified clip without a matching coach decision.

## Suggested walkthrough (about 3 minutes)

1. On the **Review Dashboard**, note the counts and the three clips awaiting review.
2. Open **Clip 001**. The AI is unsure between #14 and #4 (64%). Choose a player and select **Confirm Player**.
3. Open **Clip 003**. The jersey is unreadable (18%). Select **Mark Unidentified**.
4. Go back to the dashboard and check that the counts and the **audit history** have updated.
5. Open **Verified Reels** and check that the unidentified clip doesn't appear in any reel.
6. Select **Reset Sample Data** to start again.
