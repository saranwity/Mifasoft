# Company Scorecard

## Purpose

The scorecard gives the CEO a small, decision-oriented view of company health. Metrics should trigger a choice, not reward activity. Definitions may be refined after the first real product establishes baselines; invented targets are prohibited.

## Five primary weekly metrics now

| Metric | What it measures | Why it matters | Review | Use |
| --- | --- | --- | --- | --- |
| Focused progress | The single most important evidence-producing milestone completed or blocked this week | Protects the primary bet from activity without progress | Weekly | Now |
| Validation signal | Behavior against the active experiment's predefined threshold | Shows whether the current belief earns more investment | Weekly while testing | Now |
| Qualified audience action | Intended-audience actions that indicate real interest: e.g. relevant sign-ups, prototype use, repeat engagement, or purchase intent | Connects distribution to the product rather than raw reach | Weekly | Now |
| Capacity and cash use | Founder hours, cash spend, and remaining approved experiment capacity versus plan | Makes time and money constraints visible before overrun | Weekly | Now |
| AI net leverage | Founder time plausibly saved minus review/rework, alongside AI usage cost and material error count | Tests whether AI is creating economic leverage rather than output volume | Weekly | Now |

Use one line for each: current observation, comparison or threshold where one exists, confidence, and next decision. Until baselines exist, report raw values and trends rather than arbitrary red/green targets.

Each HTML5 test uses the separate [experiment scorecard](experiment-scorecard.md). For meaningful autonomous AI work, record usage, human review effort, defects requiring correction, and estimated net time saved. Unusually high usage for a small feature triggers review rather than automatic rejection.

## Supporting measures

These measures are reviewed only when relevant. Do not place all of them on the weekly dashboard.

| Area | Metric | What it measures | Why it matters | Cadence | When useful |
| --- | --- | --- | --- | --- | --- |
| Company health | Founder sustainable capacity | Available focused hours and self-reported sustainability signal | Founder dependency makes overload a company risk | Weekly | Now |
| Company health | Active primary bets | Number of products consuming meaningful production capacity | Exposes loss of focus | Weekly | Now; target is one at this stage |
| Product delivery | Evidence milestone reliability | Planned evidence milestones completed on time and why misses occurred | Improves planning without rewarding task volume | Per milestone / monthly | Now |
| Product delivery | Critical quality failures | Severe defects or release blockers found after a gate | Shows whether speed is creating hidden cost | Per build / release | Once building |
| Market validation | Experiment decision rate | Experiments ending in a clear select, revise, or reject decision | Prevents endless research | Monthly | Now |
| Market validation | Core behavior signal | Product-specific activation, completion, repeat use, or willingness to pay | Tests actual value; definition depends on thesis | Per experiment | Now |
| Audience and distribution | Qualified conversion | Relevant audience members taking the intended next step per qualified exposure | Tests channel and message quality | Weekly / campaign | Now when distributing |
| Audience and distribution | Returning reachable audience | People who opt in or repeatedly return through a channel MifaSoft can contact | Builds distribution resilience | Monthly | Later, once a channel exists |
| Financial health | Runway view | Liquid funds divided by current essential monthly outflow, with assumptions | Protects decision time | Monthly | Now if company funds are committed |
| Financial health | Product contribution | Product revenue less direct platform, distribution, support, and production costs | Distinguishes revenue from economic value | Monthly | Later, after revenue |
| Organizational learning | Reuse realized | Existing assets or knowledge actually reused with measurable time/cost benefit | Tests compounding advantage | Monthly / retrospective | Now, after repeat work begins |
| Organizational learning | Repeated avoidable mistake | Recurrence of an issue already documented with a prevention rule | Tests whether records change behavior | Monthly | Later, after sufficient history |
| AI efficiency | Cost per accepted outcome | AI usage cost plus review/rework divided by accepted outputs or milestones | Supports tool and workflow choices | Monthly | Now, where measurable |
| AI efficiency | Material AI error rate | Material incorrect outputs found per reviewed set | Keeps confidence tied to verification | Monthly | Now |

## Review rules

- Start the weekly review with the decision the scorecard should enable.
- Segment evidence by relevant audience and source; aggregate numbers can mislead.
- Never substitute followers, impressions, tasks, prompts, or generated files for customer value.
- Add a metric only if it changes a recurring decision; remove it if it does not.
- Do not compare unlike experiments or turn early noisy data into false precision.
- Record metric definition changes so trends remain interpretable.
