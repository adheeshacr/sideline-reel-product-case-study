# User Stories and Acceptance Criteria

> **In plain words:** what each user needs and why, plus the exact conditions that show the feature works.

Epic: **Trustworthy personalised reels through coach verification**

The stories below put the coach-verification workflow into user-story form and match the behaviour of the prototype. Each one links to the [requirements](../03_Feature_Specification/Feature_Specification.md) and [test cases](../07_Testing_and_Validation/Test_Plan_and_Cases.md).

---

### US-01: See the AI suggestion
**As a** coach, **I want** to see which player the AI suggests for each clip, **so that** I can check it quickly instead of identifying every clip from scratch.

- **Given** a clip is awaiting review, **when** I open it in Coach Review, **then** I see the AI-suggested player.
- **Given** a clip is awaiting review, **when** I open it, **then** I see the detected jersey number and a confidence indicator, and the indicator does not make the decision for me.

Requirements: FR-01, FR-14

### US-02: Confirm a correct suggestion
**As a** coach, **I want** to confirm the suggested player when it is right, **so that** the clip can be included in that player's reel.

- **Given** a clip with a suggested player, **when** I confirm, **then** the clip becomes Verified for that player.
- **Given** I have selected a player in the player selector, **when** I select Confirm Player, **then** the clip is assigned to **the player I selected**, not to any other player.

Requirements: FR-02, FR-03

### US-03: Change a wrong suggestion
**As a** coach, **I want** to change the player when the AI is wrong, **so that** the clip goes to the right family.

- **Given** the suggested player is wrong, **when** I choose the correct player and select Change Player, **then** the clip becomes Verified for the player I chose.
- **Given** I changed the player for a clip, **when** I view the Verified Reels, **then** the clip appears in the chosen player's reel and **not** in the originally suggested player's reel.

Requirements: FR-04

### US-04: Mark a clip as unidentified
**As a** coach, **I want** to mark a clip as unidentified when I can't tell who is in it, **so that** it isn't sent to the wrong family.

- **Given** a clip awaiting review, **when** I mark it as unidentified, **then** its state is Unidentified.
- **Given** a clip is Unidentified, **when** reels are shown, **then** the clip does not appear in any player's reel.

Requirements: FR-05, FR-07

### US-05: Review the audit history
**As a** coach, **I want** to see the history of decisions for a clip, **so that** I can check what the AI suggested, what was decided, and by whom.

- **Given** I made a decision on a clip, **when** I look at the audit history, **then** I see the original AI suggestion, my final decision, the reviewer and the time.
- **Given** I repeat the same decision on a clip, **when** I look at the audit history, **then** there is **no duplicate** entry.
- **Given** a clip is Verified, **when** I look at the audit history, **then** there is a coach decision for it, and the AI suggestion recorded there matches the one shown on the clip.

Requirements: FR-08, FR-09, FR-10, FR-15

*Note:* the submitted prototype doesn't meet the last criterion for its preset sample data (limitations L-01 and L-02).

### US-06: Receive only verified clips
**As a** family member, **I want** my child's reel to contain only clips a coach has verified, **so that** I can trust that every clip is of my child.

- **Given** there are Verified, Needs Review and Unidentified clips, **when** their reel is shown, **then** only the Verified clips are included.

Requirements: FR-06, FR-07, FR-12

### US-07: See review progress
**As a** coach, **I want** the Review Dashboard to show the current state of each clip, **so that** I know what still needs review.

- **Given** I make a decision on a clip, **when** I return to the Review Dashboard, **then** the counts and the queue show the clip's new state.

Requirements: FR-11

### US-08: Reset the prototype *(prototype only)*
**As a** person demonstrating or testing the prototype, **I want** to reset the sample data, **so that** each demonstration or test run starts from the same state.

- **Given** decisions have been made, **when** I select Reset Sample Data, **then** the clips, dashboard, reels and audit history return to their starting state.

Requirements: FR-13
