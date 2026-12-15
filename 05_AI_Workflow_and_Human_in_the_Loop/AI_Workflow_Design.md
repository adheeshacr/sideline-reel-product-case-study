# AI Workflow and Human-in-the-Loop Design

> **In plain words:** where AI helps, where a person must decide, and why.

This document covers two things: how AI is used **inside the product** (player identification), and how I used AI **to do the product work**.

## Part 1: AI inside the product

### The workflow

```mermaid
flowchart TD
    A["Game clip"] --> B["AI reads the jersey number<br/>and suggests a roster player"]
    B --> C["Confidence indicator shown<br/>(information only)"]
    C --> D["Flagged clip waits in the<br/>Coach Verification Queue"]
    D --> E{"Coach decides in Coach Review"}
    E -->|"Confirm Player"| F["Verified"]
    E -->|"Change Player"| F
    E -->|"Mark Unidentified"| G["Unidentified"]
    F --> H["Included in the player's reel"]
    G --> I["Excluded from all reels"]
    E -.-> J["Audit history: AI suggestion vs<br/>coach decision, reviewer, time"]
```

In the prototype, the AI step is **simulated**: the jersey numbers, suggestions and confidence values are preset sample data.

### Who does what

| Step | AI | Coach |
|---|---|---|
| Read the jersey number and suggest a player | Suggests, with a confidence indicator and a short reason | – |
| Decide who is in a flagged clip | – | **Decides**: confirm, change or mark unidentified |
| Decide what reaches a family | – | Only verified clips are eligible |
| Keep a record | – | Each decision is logged against the original AI suggestion |

### Why a person stays in the loop

| Reason | Explanation |
|---|---|
| The cost of a mistake is high | A wrong identification shows a family another child's clip |
| The coach knows the players | The coach is best placed to recognise their own players |
| Mistakes must be traceable | The audit history shows what the AI suggested and what the coach decided |
| Uncertainty has a safe exit | "Mark Unidentified" lets a coach avoid guessing |

### The confidence-threshold decision

A common design is to accept AI suggestions automatically above a set confidence score. Introducing such a threshold came up during the work, and **I rejected it**:

- no validated data showed how accurate the AI is at any confidence level;
- any number chosen would have been arbitrary;
- an unjustified threshold could let wrong clips through without a coach seeing them.

**How the prototype reflects this:** it does show a confidence indicator, with colour bands for *High confidence* (80%+), *Needs confirmation* (50–79%) and *Low / unreadable* (under 50%). These bands **only change the indicator's colour and label**. No clip is accepted or rejected because of its score.

**Known limitations in the submitted prototype:** six clips start as Verified without a coach decision (L-01), and the dashboard wording describes the queue as "low-confidence" identifications (L-03). Both are documented with proposed improvements in the [prototype documentation](../06_Interactive_Prototype/README.md#known-prototype-limitations), but the submitted version hasn't been changed.

**Still open (OQ-14):** a real product would need to decide, based on validated accuracy data (for example from a pilot that measures coach corrections), whether **every** clip goes to a coach, or only some, and on what basis. Either way, no clip should become Verified without a recorded coach decision.

### Risks and how the design handles them

| Risk | How the design responds | Remaining gap |
|---|---|---|
| AI suggests the wrong player | Coach confirms or changes the player before a flagged clip is used | Depends on coach attention |
| Coach is unsure | "Mark Unidentified" excludes the clip from reels | Families may get fewer clips |
| Coach confirms the wrong player by mistake | The audit history lets the mistake be traced | The process for undoing a decision is open (OQ-06) |
| Clip data and audit history disagree | Production rule BR-04: every Verified clip has a matching coach decision, and clip and audit data come from the same decision | Seen in the submitted prototype's sample data (L-01, L-02) |
| Coach review takes too long | The coach reviews a suggestion instead of identifying from scratch | Real workload is unknown (OQ-02) |
| Privacy of minors | Only verified clips reach families | Consent and access rules need defining (OQ-05) |
| Over-reliance on the AI ("rubber-stamping") | The confidence indicator and reason are shown to prompt a real check | OQ-11: how to encourage genuine review |

## Part 2: AI in the product work

| Activity | AI tool | How it helped | My responsibility |
|---|---|---|---|
| Product analysis | AI assistant | Explored and structured the problem areas | Judged which problems mattered and why |
| Prioritisation | AI assistant | Explored prioritisation options | Made the final priority decisions |
| Prototype | Google AI Studio | Generated the prototype and its sample images from my instructions | Defined the screens, workflow and rules; checked the result |
| QA and regression testing | Claude | Ran the tests and reported the defects | Coordinated the testing, reviewed the defects and confirmed the fixes |
| Documentation | AI assistant | Helped draft and organise this repository | Reviewed and approved all content |

**How I kept ownership:** I treated AI output as suggestions, checked it against what was actually known, and rejected assumptions without evidence. The confidence threshold is the clearest example.
