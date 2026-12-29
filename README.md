![Macrobrief · From release to reassessment](assets/en-banner.gif)

[Case study ↗](https://imsamuelcovalero.vercel.app/en/projects/macrobrief) · [Português](README.pt-BR.md)

## How do you test a thesis after the close?

Macrobrief turns US economic releases into Markdown briefings. Before interpreting a number, the system brings together the official release, expectations and the previous reading. It then records what would have to happen for the hypothesis to hold.

## Processing architecture

![Release, reconciliation, hypothesis, review and next-session calibration](assets/en-flow.gif)

The calendar starts a cycle for each release. Node.js and Bash scripts prepare the context for Codex-assisted analysis. The project uses PostgreSQL for persistence and Markdown files so a reviewer can read the report without a dedicated interface.

**Reconciliation.** The reported value and the consensus play different roles. The analysis checks the surprise against rates, the dollar and news to identify competing explanations.

**Briefing generation.** The agent separates observations from inferences, states a scenario and specifies what would invalidate it. A critical review looks for counterevidence before human approval.

## US retail sales

*Fictional example · abridged*

> **Fact.** Sales rose 0.5% on the month against a 0.2% consensus. The two-year Treasury yield rose 6 basis points after the release.
>
> **Hypothesis.** The 0.3 percentage point surprise may have reduced expectations of rate cuts. A simultaneous Fed headline could also explain the move.
>
> **Test.** If the yield gives back its entire rise in the next session, the initial reaction no longer supports a lasting shift.

<details>
<summary>D+1 · See how the hypothesis held up</summary>

**HOLD** · The yield returned to its pre-release level. The observation stays on record, but the timeline retains the previous interpretation. The reversal weakens the persistence thesis without proving what drove the move.

</details>

## Memory across events

The assisted review records the decision and its rationale. **HOLD** keeps the current reading. **PROMOTE** adds a new reading to the timeline. Weekly reviews turn recurring mistakes into proposals for human assessment.

---

Private source code and operational reports. Conceptual diagram and simulated data.

Samuel Covalero · [Static banner](assets/en-banner.png) · [Static diagram](assets/en-flow.png)
