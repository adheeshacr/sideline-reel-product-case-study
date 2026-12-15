# Feature Specification: AI-Assisted Player Identification with Coach Verification

> **In plain words:** exactly what the feature must do, so it can be built and tested.

## Purpose

Stop uncertain or incorrect identifications from reaching families. The AI **suggests** a player for each clip, and a **coach decides** on flagged clips before they can appear in a personalised reel.

## Users

| User | Role in this feature |
|---|---|
| Coach | Reviews flagged clips and makes the identity decision |
| Family | Receives personalised reels built only from verified clips (no direct action in this feature) |

## Clip states

These are the labels used in the prototype.

| State | Meaning | Included in reels? |
|---|---|---|
| **Needs Review** | Flagged for jersey confirmation; the coach hasn't decided yet | No |
| **Verified** | The player identity is confirmed (or changed by the coach) | **Yes** |
| **Unidentified** | The coach marked that the player can't be identified | No |

## Functional requirements

| ID | Requirement | Priority |
|---|---|---|
| FR-01 | The system shall show the coach the AI-suggested player for each clip awaiting review | Must |
| FR-02 | The coach shall be able to **confirm** the suggested player, which sets the clip to Verified | Must |
| FR-03 | When the coach selects **Confirm Player**, the system shall assign **the player currently selected** in the player dropdown | Must |
| FR-04 | The coach shall be able to **change** an incorrect assignment to a different roster player, which sets the clip to Verified for that player | Must |
| FR-05 | The coach shall be able to **mark a clip as unidentified** | Must |
| FR-06 | Only **Verified** clips shall be included in a player's personalised reel | Must |
| FR-07 | **Unidentified** and **Needs Review** clips shall be excluded from all personalised reels | Must |
| FR-08 | The system shall record each coach decision in the **audit history**, with the original AI suggestion, the coach's final decision, the reviewer and the time | Must |
| FR-09 | Repeating the same decision shall **not** create duplicate entries in the audit history | Must |
| FR-10 | The coach shall be able to **view the audit history** | Must |
| FR-11 | The Review Dashboard shall update its counts and queue after each decision | Must |
| FR-12 | The Verified Reels screen shall show reels built only from Verified clips | Must |
| FR-13 | *(Prototype only)* **Reset Sample Data** shall return the sample data to its starting state | Should |
| FR-14 | The system shall show the detected jersey number and a **confidence indicator** for each clip, as information for the coach only | Must |
| FR-15 | Every Verified clip shall have a matching coach decision in the audit history, and the AI suggestion and confidence shown for a clip shall match its audit record | Must |

FR-03 and FR-09 were stated explicitly after testing found defects DEF-01 and DEF-02 (see [Test Results](../07_Testing_and_Validation/Test_Results.md)). FR-08 and FR-14 describe what the prototype shows.

The same requirements are in [Requirements.csv](Requirements.csv), with links to user stories and test cases.

## Business rules

| ID | Rule |
|---|---|
| BR-01 | A clip flagged for review cannot appear in any reel until a coach has decided on it |
| BR-02 | When in doubt, a clip is marked unidentified rather than guessed |
| BR-03 | The confidence indicator **informs** the coach; it does not accept or reject clips automatically. No auto-accept threshold is used unless one is justified by validated data |
| BR-04 | A clip becomes Verified **only** through a recorded coach decision. The AI suggestion and confidence shown on a clip must match its audit history |

*Prototype status:* the submitted prototype follows BR-01 to BR-03 for new decisions, but its preset sample data doesn't fully meet BR-04 (limitations L-01 and L-02 in the [prototype documentation](../06_Interactive_Prototype/README.md#known-prototype-limitations)).

## Non-functional considerations (for a production version)

These were **not built** in the prototype. A production version would need to settle them.

| ID | Consideration |
|---|---|
| NFR-01 | **Privacy of minors:** clips of children should only be visible to the right family and authorised club staff |
| NFR-02 | **Consent:** how families consent to video identification needs defining with clubs (OQ-05) |
| NFR-03 | **Traceability:** the audit history should not be editable, so it can be relied on when checking mistakes |
| NFR-04 | **Coach effort:** review should be quick enough to fit around coaching (target not set; see OQ-02) |

## Open questions for this feature

| ID | Question |
|---|---|
| OQ-06 | Can a coach change a decision later, and how is that shown in the history? |
| OQ-08 | How should clips with several players be handled? |
| OQ-09 | Should families be able to report a wrong clip? |
| OQ-14 | In a real product, which clips should go to coach review (all clips, or only flagged ones), and on what validated basis? |
