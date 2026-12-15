# Decision Log, Open Questions and Next Steps

> **In plain words:** the key decisions and the reasons for them, what is still unknown, and what I would do next.

## Decision log

| ID | Decision | Reason | Alternative not chosen |
|---|---|---|---|
| D-01 | Prioritise player identification accuracy first | Wrong-child clips cause harm; the other problems reduce value | Start with discovery or notifications |
| D-02 | Use an "AI suggests, coach decides" workflow | The cost of a mistake is high, and coaches know their players | Fully automatic identification |
| D-03 | Only verified clips go into personalised reels | Stops uncertain identifications reaching families | Publish all clips and let families report errors |
| D-04 | Unidentified clips are excluded, not guessed | A missing clip is less harmful than a wrong one | Assign to the most likely player |
| D-05 | Record each coach decision against the original AI suggestion | Lets mistakes be traced and AI suggestions be compared with coach decisions | No history |
| D-06 | No arbitrary auto-accept confidence threshold; confidence is shown as information only | No validated data supported any particular value | Auto-accept above a chosen score |
| D-07 | Priority 2: recap discovery and notification timing | Reels need to be found and seen to deliver value | – |
| D-08 | Defer the Reel Editor | Usage and completion were low in the scenario evidence | Invest in improving the editor now |
| D-09 | Don't commit to full livestreaming | Feasibility and business impact are unvalidated | Commit to livestreaming on the roadmap |
| D-10 | Build the prototype with simulated AI, fictional sample data and AI-generated images | Tests the workflow without a real model or real children's footage | Build on real footage |
| D-11 | Keep the submitted prototype unchanged and document its limitations instead of fixing them in place | Preserves the exact submitted version; the issues are recorded openly with proposed improvements | Edit and redeploy the live prototype |

*Note:* the decisions for D-01 to D-09 come from the product strategy. The "Alternative not chosen" column and the reason for D-10 were added for this write-up to make the trade-offs clear. D-11 was decided while preparing this repository.

## Known prototype limitations

| ID | Limitation | Proposed improvement (not implemented) |
|---|---|---|
| L-01 | Six clips start as Verified without a coach decision in the audit history | PI-01: start them as Needs Review |
| L-02 | Clip 009's AI suggestion and confidence don't match its audit record | PI-02: align the clip with its audit record |
| L-03 | Dashboard wording implies a confidence threshold; the bands are display-only | PI-03: "Review AI-suggested player identifications before clips are added to personalised reels." |

See the [prototype documentation](../06_Interactive_Prototype/README.md#known-prototype-limitations) for details.

## Assumptions

| ID | Assumption | Status |
|---|---|---|
| A-01 | A club or league administrator may manage teams and rosters | Open: not part of the analysis |
| A-02 | Clip state names might differ from the prototype | **Resolved:** the specification now uses the prototype's labels (Needs Review, Verified, Unidentified) |

## Open questions

| ID | Question | Status |
|---|---|---|
| OQ-01 | How often does incorrect player identification happen? | Open |
| OQ-02 | How much time can a coach realistically spend reviewing each game? | Open |
| OQ-03 | What baselines and targets should be used for the proposed success measures? | Open |
| OQ-04 | Should a formal scoring method (for example RICE) be applied once estimates exist? | Open |
| OQ-05 | How should families' consent to video identification be collected and managed? | Open |
| OQ-06 | Can a coach change a decision later, and how is that shown in the history? | Partly answered: in the prototype a decision is locked until reset. Open for a real product |
| OQ-07 | Which details should each history entry hold? | **Answered in the prototype:** original AI suggestion, coach's final decision, reviewer and time |
| OQ-08 | How should clips with several players be handled? | Open |
| OQ-09 | Should families be able to report a wrong clip? | Open |
| OQ-10 | Should reset also clear the audit history? | **Answered in the prototype:** reset restores the history to its starting entries |
| OQ-11 | How can the design encourage genuine review rather than rubber-stamping AI suggestions? | Open |
| OQ-12 | Can the prototype be shared publicly? | **Answered:** [public link](https://sideline-reel.ai.studio/) |
| OQ-13 | What were the root causes of DEF-01 and DEF-02? | Open: not recorded |
| OQ-14 | In a real product, should every clip go to coach review, or only flagged ones, and on what validated basis? | Open |

## Next steps (if this continued)

1. **Build a corrected prototype version** with PI-01 to PI-04 as a separate version, keeping the submitted version unchanged, and re-run TC-11 and TC-12.
2. **Carry out independent user research** with coaches and families to test the problem and the workflow. None has been done yet.
3. **Run a small pilot** of coach verification and measure correction rates, review time and wrong-clip reports.
4. **Use the pilot data** to answer OQ-14 and decide whether any confidence threshold could be justified.
5. **Design priority 2:** recap discovery and notification timing.
6. **Define privacy and consent rules** with clubs before using real footage of children.

## What I learned

- **Saying "not yet" is a product decision.** Deferring the Reel Editor and not committing to livestreaming mattered as much as choosing what to build.
- **AI is useful, but it doesn't own the decisions.** AI tools sped up analysis, prototyping and testing. Rejecting the unsupported confidence threshold was a reminder to check AI suggestions against the evidence.
- **Testing protects the product promise.** The Confirm Player defect would have recreated the exact problem the feature was designed to solve.
- **Sample data has to follow the product's rules too.** A later review found Verified clips with no coach decision and a mismatched audit record. Documenting these openly is better than quietly fixing a submitted version.
- **Being clear about evidence builds credibility.** Separating scenario evidence, my own analysis and unknowns makes the case study easier to trust.
