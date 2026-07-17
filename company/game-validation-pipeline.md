# Game Validation Pipeline

## Purpose

This pipeline turns an idea into an evidence-based production decision without assuming that every idea deserves a Roblox build. It uses existing CEO and producer/orchestration responsibilities; it creates no new department or agent hierarchy.

```text
Idea
  -> Opportunity Screening
  -> HTML5 Prototype
  -> Internal Review
  -> External Test
  -> Evidence Review
       -> Reject
       or
       -> Roblox Vertical Slice
       -> Platform Validation
       -> Production Decision
```

Only one validation and one production sprint may be active. Stage limits come from [current constraints](current-constraints.md).

## Stage gates

| Stage | Purpose | Expected outputs | Required evidence | Go / No-Go | Responsible role | Human approval |
| --- | --- | --- | --- | --- | --- | --- |
| Idea | Capture a possible player and game promise without starting work | Short opportunity note: player, desire, promise, platform assumption, riskiest belief | Source of the observation and clearly labeled assumptions | **Go:** specific enough to screen. **No-Go:** vague feature or technology demonstration with no player value | Producer/orchestration responsibility prepares; CEO may originate | No approval to record; CEO approval required before meaningful research consumes capacity |
| Opportunity Screening | Compare no more than three candidates for fit and cheap testability | Completed [opportunity comparison](opportunity-selection.md), proposed test, limit, threshold, displaced work | Evidence behind scores; unknowns scored as unknown | **Go:** no critical gate is zero and a bounded test is possible. **No-Go:** poor fit, unreachable players, excessive downside, or no discriminating test | Producer/orchestration responsibility | CEO selects one candidate and approves validation limits |
| HTML5 Prototype | Build the smallest artifact that tests the core-loop uncertainty | Playable HTML5 experiment, test instructions, instrumentation or observation plan | Artifact runs and exposes the named behavior; no claim of fun or demand yet | **Go:** ready to inspect against the test plan. **No-Go:** scope has expanded or the artifact cannot test the question | Bounded AI/human production under producer orchestration | CEO approval not required for in-scope reversible work; scope or cost change requires approval |
| Internal Review | Remove obvious usability or test-design failures before using external attention | Review notes, corrected blocker list, external-test version | The loop can be completed internally; test instructions and data capture are usable | **Go:** external results can answer the question. **No-Go:** defects or biased test design would invalidate results | Producer/orchestration responsibility; AI may check | CEO approval only if another retry, material scope, or limit change is needed |
| External Test | Observe intended players using the HTML5 experiment | Raw observations, behavior counts, feedback, tester context, anomalies | Intended-player behavior collected under the predefined method; no fabricated or inferred responses | **Go:** enough valid evidence for the declared threshold. **No-Go:** invalid sample, wrong audience, broken test, or limit reached | Producer/orchestration responsibility coordinates; CEO may recruit testers | CEO approves public distribution, claims, paid recruitment, or unapproved access/cost |
| Evidence Review | Decide what the HTML5 evidence supports | Completed [experiment scorecard](experiment-scorecard.md), evidence summary, recommendation | Results compared with thresholds; negative and ambiguous evidence included; AI and human cost recorded | **Go to Roblox:** promotion criteria met. **Return:** smaller revised discovery test can resolve uncertainty. **Reject:** stop criteria met | Producer/orchestration responsibility recommends | CEO approves reject, return, or promotion to Roblox |
| Reject | Stop investment and retain useful learning | Rejection rationale, preserved evidence, reusable asset/provenance note | Decision cites observed results and the relevant stop condition | **Go:** close the opportunity and release capacity. **No-Go:** do not continue disguised production | CEO owns decision; producer/orchestration closes work | Explicit CEO decision required |
| Roblox Vertical Slice | Test the proven loop in a minimal real-platform experience | Playable Roblox slice, platform test plan, analytics/observation plan, risk and workload estimate | HTML5 promotion evidence plus a bounded slice scope and verified target repository/place | **Go:** ready for intended-player platform test. **No-Go:** unresolved core-loop issue, unsafe target, scope growth, or capacity breach | Bounded production under producer/orchestration responsibility | CEO approves slice scope, spending, account access, and any public release |
| Platform Validation | Test platform fit, player behavior, reach, and operating burden | Roblox test results, device/performance findings, distribution evidence, moderation/live-operations estimate | Intended-player behavior on Roblox; channel evidence; costs and defects; platform risks | **Go:** evidence supports a production case. **Return:** discovery or slice revision has a bounded question. **No-Go:** platform fit or economics fail | Producer/orchestration responsibility coordinates and recommends | CEO approves external access/release and the resulting gate decision |
| Production Decision | Choose whether and how to invest beyond validation | Decision record: produce, revise, defer, or stop; smallest production scope; limits and next evidence gate | Consolidated HTML5 and Roblox evidence, capacity/cost case, risks, distribution route, stop conditions | **Go:** approve one bounded production sprint. **No-Go:** revise, defer, or stop without keeping hidden work active | CEO | Explicit CEO approval required |

## Evidence discipline

Every gate distinguishes observed behavior from assumption, records counter-evidence, and preserves actual founder time, AI usage, review effort, and defects. Passing one stage authorizes only the next bounded stage. A score, prototype, or platform build never proves demand or grants production authority.

