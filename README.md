# SidelineReel: AI-Assisted Youth Sports Video Platform

![Type](https://img.shields.io/badge/type-product%20case%20study-dbe7f3?labelColor=f6f8fa)
![Prototype](https://img.shields.io/badge/prototype-Google%20AI%20Studio-e3eedd?labelColor=f6f8fa)
![Data](https://img.shields.io/badge/data-simulated-f3e6d8?labelColor=f6f8fa)
![Status](https://img.shields.io/badge/status-prototype%2C%20not%20launched-ece4f1?labelColor=f6f8fa)

**▶ [Try the interactive prototype](https://sideline-reel.ai.studio/)** · submitted prototype version · no sign-in needed

> [!NOTE]
> This is an **independent portfolio case study** built around a prototype I developed. SidelineReel is **not a launched product**, and this repository is not affiliated with any company. The prototype uses **simulated AI and sample data**. The problem evidence comes from a **case scenario I was given**, not from research I conducted. No customer validation or real-world results are claimed.

## At a glance

| | |
|---|---|
| **Problem** | AI player identification can be wrong, so families can receive highlight clips of someone else's child |
| **Decision** | Fix identification accuracy first; improve recap discovery and notification timing next; defer the Reel Editor; don't commit to livestreaming without validation |
| **Feature** | An AI-assisted workflow where a coach confirms, corrects or marks clips as unidentified, and only verified clips reach family reels |
| **Prototype** | Three connected screens built in Google AI Studio ([submitted version](https://sideline-reel.ai.studio/)), with [known sample-data limitations](06_Interactive_Prototype/README.md#known-prototype-limitations) documented |
| **Testing** | Two important defects found and fixed; regression testing confirmed the main workflow |
| **My contribution** | Product analysis, prioritisation, requirements definition, prototype development and testing coordination |

## Introduction

This case study shows how I approach a product problem from start to finish:
- working out what is going wrong for users;
- deciding what to fix first, and what *not* to build yet;
- specifying a feature and writing user stories with acceptance criteria;
- designing a workflow where AI suggests and a person decides;
- building a clickable prototype and coordinating its testing.

I worked on it independently. AI tools supported the analysis, the prototype and the testing, but the product decisions were mine. The [AI assistance disclosure](#ai-assistance-disclosure) below gives the details.

---

## The product idea

**SidelineReel** is a platform concept for **youth sports clubs and leagues**. It is meant to help:

- **coaches** review game footage and identify the players in each video clip;
- **families** receive personalised highlight reels and weekly recaps of their own child.

## The customer problem

The scenario raised several product questions. The most serious was **incorrect player identification**: if the wrong player is matched to a clip, a family can receive clips of **another child** in their personalised reel. For a youth sports product, that damages trust and raises privacy concerns.

| Area | Question |
|---|---|
| **Player identification** | Are clips matched to the right child? |
| Reel discovery | Can families easily find their recaps and reels? |
| Notification timing | Do recap notifications arrive at a useful time? |
| Reel Editor adoption | Is the editing feature used and completed? |
| Livestreaming | Should livestreaming be prioritised? |

**About the evidence:** these problems and observations, including low Reel Editor usage, came from the **case scenario**. I did not run interviews, surveys or tests with real coaches or families.

📄 [Customer Problem Analysis](01_Customer_Problem_Analysis/Customer_Problem_Analysis.md)

---

## Product strategy: what comes first, and why

| Priority | Decision | Why |
|---|---|---|
| **1. Now** | Improve player identification accuracy with an **AI-assisted, coach-verified workflow** | Sending a child's clip to the wrong family is the most harmful problem, and it should be fixed before reels are promoted further |
| **2. Next** | Improve **recap discovery and notification timing** | Reels only deliver value if families find and watch them |
| **3. Deferred** | The **Reel Editor** | Usage and completion were low in the scenario evidence, so more investment isn't justified yet |
| **4. Not committed** | Full **livestreaming** | Needs technical feasibility and business impact validated first |

📄 [Product Strategy](02_Product_Strategy_and_Roadmap/Product_Strategy.md) · [Roadmap and Prioritisation](02_Product_Strategy_and_Roadmap/Roadmap_and_Prioritisation.md)

---

## The feature: AI-assisted player identification with coach verification

The AI reads the jersey number in a clip and suggests a player, with a confidence indicator. Clips flagged for review go to the coach, who **makes the final decision**. For each flagged clip, the coach can:

- ✅ **Confirm** the suggested player;
- ✏️ **Change** to the correct player;
- ❔ **Mark the clip as unidentified**;
- 🕘 **Review the audit history** of decisions.

**The key rule:** only **verified** clips are added to a player's personalised reel. Unidentified clips are left out.

```mermaid
flowchart LR
    A["Game clip"] --> B["AI reads jersey number<br/>and suggests a player"]
    B --> C{"Coach review"}
    C -->|Confirm| D["Verified clip"]
    C -->|Change player| D
    C -->|Mark unidentified| E["Excluded from reels"]
    D --> F["Personalised<br/>player reel"]
    C -.-> G["Audit history"]
```

📄 [Feature Specification](03_Feature_Specification/Feature_Specification.md) · [User Stories](04_User_Stories_and_Acceptance_Criteria/User_Stories.md) · [AI and Human-in-the-Loop Design](05_AI_Workflow_and_Human_in_the_Loop/AI_Workflow_Design.md)

---

## The prototype

**▶ [Open the prototype](https://sideline-reel.ai.studio/)** (the **submitted prototype version**, kept unchanged): built in **Google AI Studio** with three connected screens. It uses **simulated AI identification and sample data**, not a real recognition engine. The team, players, coach and match are fictional, and the match images are AI-generated.

| Review Dashboard | Coach Review |
|---|---|
| [![Review Dashboard](06_Interactive_Prototype/screenshots/review_dashboard.png)](06_Interactive_Prototype/screenshots/review_dashboard.png) | [![Coach Review](06_Interactive_Prototype/screenshots/coach_review.png)](06_Interactive_Prototype/screenshots/coach_review.png) |
| The review queue, clip counts and the verification audit history | The AI's jersey analysis and the coach's three decisions: Confirm, Change or Mark Unidentified |

| Verified Reels |
|---|
| [![Verified Reels](06_Interactive_Prototype/screenshots/verified_reels.png)](06_Interactive_Prototype/screenshots/verified_reels.png) |
| Personalised reels grouped by player, built only from verified clips |

### Known prototype limitations

A review of the submitted version, carried out while preparing this repository, found three sample-data and wording issues. I have **documented them rather than changing the submitted prototype**:

| ID | Limitation | Proposed improvement (not implemented) |
|---|---|---|
| L-01 | Six clips (004–008 and 010) start as **Verified without a coach decision** in the audit history | Start them as Needs Review, so every Verified clip has a recorded coach decision |
| L-02 | **Clip 009:** the AI suggestion shown on the clip (Emma Carter, 95%) doesn't match the audit history (Olivia Brown, 68%, changed to Emma Carter) | Make the clip's AI fields match the audit history |
| L-03 | The dashboard says "Verify **low-confidence** AI jersey identifications", which suggests a threshold. The 80% and 50% bands are **display indicators only** | "Review AI-suggested player identifications before clips are added to personalised reels." |

In a production-ready workflow, every Verified clip would need a matching coach decision, and the clip's data and its audit history would have to agree.

📄 [Interactive Prototype, limitations and proposed improvements](06_Interactive_Prototype/README.md)

---

## Testing and validation

I coordinated QA and regression testing of the prototype, which was carried out with Claude. Testing found **two important defects**, and both were fixed:

| ID | Defect | Fix confirmed by |
|---|---|---|
| DEF-01 | **Confirm Player** ignored the player selected in the dropdown, so a clip could be assigned to a player the coach hadn't chosen | Retest: the selected player is assigned |
| DEF-02 | Repeating a decision could create **duplicate audit records** | Retest: no duplicate entries |

After the fixes, **regression testing** confirmed that player corrections, unidentified clips, dashboard updates, audit history and reset behaviour worked as intended.

A later review of the submitted version found three **sample-data limitations** (L-01 to L-03 above). They are documented, not fixed.

This was **functional testing of a prototype with sample data**. It shows that the workflow behaves as specified. It is not user research or customer validation.

📄 [Test Plan and Cases](07_Testing_and_Validation/Test_Plan_and_Cases.md) · [Test Results](07_Testing_and_Validation/Test_Results.md)

---

## Key decisions

| Decision | Reason |
|---|---|
| A coach decides on flagged clips before they can reach a reel | Wrong-child clips are the most harmful failure, so the AI suggests and a person decides |
| Unidentified clips are left out rather than guessed | A missing clip is less harmful than showing a family another child |
| Every coach decision is recorded with the original AI suggestion | Mistakes can be traced and AI suggestions compared with coach decisions |
| **No arbitrary auto-accept confidence threshold** | Introducing one was considered and rejected: no validated data supported any particular value |
| Defer the Reel Editor | Usage and completion were low in the scenario evidence |
| No livestreaming commitment yet | Feasibility and business impact aren't validated |

📄 [Decision Log and Next Steps](08_Decisions_and_Lessons/Decision_Log_and_Next_Steps.md)

---

## AI assistance disclosure

I used AI tools throughout this case study. Here is how:

| Activity | How AI helped | What I did |
|---|---|---|
| Product analysis | Helped explore and structure the problem areas | Decided which problems mattered most and why |
| Prioritisation | Helped explore prioritisation options | Made the final priority decisions |
| Prototype | Google AI Studio generated the prototype, including its sample images | Defined the screens, workflow and rules, and checked the result |
| Testing | Claude carried out QA and regression testing | Coordinated the testing, reviewed the defects and confirmed the fixes |
| Documentation | Helped draft and organise this repository | Reviewed and approved all content |

**I kept ownership of the product decisions** and rejected suggestions that the evidence didn't support. For example, I declined to introduce an arbitrary confidence threshold without validation.

---

## What's in this repository

| Folder | What you'll find |
|---|---|
| [00_Case_Study_Overview](00_Case_Study_Overview/Case_Study_Overview.md) | Context, my contribution, scope, and what is real or simulated |
| [01_Customer_Problem_Analysis](01_Customer_Problem_Analysis/Customer_Problem_Analysis.md) | Users, problems, scenario evidence and the problem statement |
| [02_Product_Strategy_and_Roadmap](02_Product_Strategy_and_Roadmap/Product_Strategy.md) | Strategy, priorities, roadmap and deferred items |
| [03_Feature_Specification](03_Feature_Specification/Feature_Specification.md) | Requirements for the coach-verification workflow ([CSV](03_Feature_Specification/Requirements.csv)) |
| [04_User_Stories_and_Acceptance_Criteria](04_User_Stories_and_Acceptance_Criteria/User_Stories.md) | User stories with Given / When / Then acceptance criteria |
| [05_AI_Workflow_and_Human_in_the_Loop](05_AI_Workflow_and_Human_in_the_Loop/AI_Workflow_Design.md) | Where AI helps, where people decide, and the risks |
| [06_Interactive_Prototype](06_Interactive_Prototype/README.md) | The submitted prototype link, screenshots, a walkthrough of each screen, known limitations and proposed improvements |
| [07_Testing_and_Validation](07_Testing_and_Validation/Test_Plan_and_Cases.md) | Test approach, test cases, defects and regression results |
| [08_Decisions_and_Lessons](08_Decisions_and_Lessons/Decision_Log_and_Next_Steps.md) | Decision log, assumptions, open questions and next steps |
| [GLOSSARY.md](GLOSSARY.md) | Plain-English explanations of the terms used |

## Skills this project shows

| Product analysis and strategy | Requirements and delivery | Quality and AI |
|---|---|---|
| Finding the most harmful user problem | Writing a clear feature specification | Coordinating QA and regression testing |
| Prioritising a roadmap, including what to defer | Writing user stories with acceptance criteria | Logging defects and confirming fixes |
| Saying "not yet" when evidence is missing | Tracing requirements to stories and tests | Designing human-in-the-loop AI workflows |
| Separating evidence from assumptions | Building an interactive prototype | Using AI tools while keeping decision ownership |

## Please note

SidelineReel is a **case study and prototype**. It is not a commercially launched product and is **not affiliated with any company**. The prototype uses **simulated AI and sample data**: the team, players, coach and match are fictional, and the match images are AI-generated. The linked prototype is the submitted version, with its known limitations documented rather than fixed. Problem evidence comes from a case scenario, not from independent customer research. No production deployment, business results or customer validation are claimed. Anything not yet confirmed is marked as an **assumption** or **open question**.
