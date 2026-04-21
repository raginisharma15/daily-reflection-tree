# Daily Reflection Tree — Branch Diagram

```mermaid
flowchart TD
    START([🌱 START\nHow would you describe today?]) --> A1_Q1

    subgraph AXIS1 ["AXIS 1 · Locus of Control"]
        A1_Q1[A1_Q1\nWhen something didn't go as planned,\nwhat was your first instinct?]
        A1_Q2[A1_Q2\nWas there a choice available to you\nin your least-in-control moment?]
        A1_DEC{A1_DECISION\nlocus_score ≥ 1?}
        A1_RI[A1_R_INTERNAL\n'You noticed your hand\non the wheel...']
        A1_RE[A1_R_EXTERNAL\n'Today felt like something\nthat happened to you...']
    end

    BRIDGE1([⟶ BRIDGE\nFrom how you responded\nto what you brought])

    subgraph AXIS2 ["AXIS 2 · Contribution Orientation"]
        A2_Q1[A2_Q1\nWhich moment from today\nfeels most like you?]
        A2_Q2[A2_Q2\nAt end of day, what occupied\nyour mind more?]
        A2_DEC{A2_DECISION\norientation_score ≥ 1?}
        A2_RC[A2_R_CONTRIBUTION\n'You gave something\nwithout needing notice...']
        A2_RE[A2_R_ENTITLEMENT\n'Today your attention pulled\ntoward what you were owed...']
    end

    BRIDGE2([⟶ BRIDGE\nFrom what you gave\nto who you touched])

    subgraph AXIS3 ["AXIS 3 · Radius of Concern"]
        A3_Q1[A3_Q1\nWho else is in the picture\nof today's biggest challenge?]
        A3_Q2[A3_Q2\nDid you make someone else's\nday a little easier?]
        A3_DEC{A3_DECISION\nradius_score ≥ 1?}
        A3_RW[A3_R_WIDE\n'You held more than\njust your own corner...']
        A3_RN[A3_R_NARROW\n'Today your frame stayed close...']
    end

    SUM_DEC{SUMMARY_DECISION\ntotal_score?}
    SUM_VEC([✦ SUMMARY_VEC\nStrong positive path\n'You showed up.'])
    SUM_MID([◈ SUMMARY_MID\nMixed path\n'That's an honest day.'])
    SUM_EXT([◇ SUMMARY_EXT\nStrong negative path\n'That awareness is not a small thing.'])

    A1_Q1 -->|internal signal| A1_Q2
    A1_Q1 -->|external signal| A1_Q2
    A1_Q2 --> A1_DEC
    A1_DEC -->|internal| A1_RI
    A1_DEC -->|external| A1_RE
    A1_RI --> BRIDGE1
    A1_RE --> BRIDGE1
    BRIDGE1 --> A2_Q1

    A2_Q1 --> A2_Q2
    A2_Q2 --> A2_DEC
    A2_DEC -->|contribution| A2_RC
    A2_DEC -->|entitlement| A2_RE
    A2_RC --> BRIDGE2
    A2_RE --> BRIDGE2
    BRIDGE2 --> A3_Q1

    A3_Q1 --> A3_Q2
    A3_Q2 --> A3_DEC
    A3_DEC -->|wide| A3_RW
    A3_DEC -->|narrow| A3_RN
    A3_RW --> SUM_DEC
    A3_RN --> SUM_DEC

    SUM_DEC -->|score ≥ 4| SUM_VEC
    SUM_DEC -->|0 ≤ score < 4| SUM_MID
    SUM_DEC -->|score < 0| SUM_EXT

    style AXIS1 fill:#f0f4ff,stroke:#7c9ef8
    style AXIS2 fill:#f0fff4,stroke:#68d391
    style AXIS3 fill:#fff8f0,stroke:#f6ad55
    style SUM_VEC fill:#c6f6d5,stroke:#38a169
    style SUM_MID fill:#fefcbf,stroke:#d69e2e
    style SUM_EXT fill:#fed7d7,stroke:#c53030
```

## Signal Scoring Reference

| Question | Option → Signal | Score |
|----------|----------------|-------|
| A1_Q1 | internal_reflect / internal_adapt | +1 locus |
| A1_Q1 | external_blocked / external_wait | -1 locus |
| A1_Q2 | yes_hindsight | +1 locus |
| A1_Q2 | maybe_unsure | 0 locus |
| A1_Q2 | no_external | -1 locus |
| A2_Q1 | helped_others / quiet_extra | +1 orientation |
| A2_Q1 | unacknowledged | -1 orientation |
| A2_Q1 | own_work_first | 0 orientation |
| A2_Q2 | contrib_focus | +1 orientation |
| A2_Q2 | receive_focus | -1 orientation |
| A2_Q2 | both_focus | 0 orientation |
| A3_Q1 | wide / other | +1 radius |
| A3_Q1 | proximate | 0 radius |
| A3_Q1 | self_only | -1 radius |
| A3_Q2 | yes_intent / yes_passive | +1 / 0 radius |
| A3_Q2 | no_headsdown / unsure | -1 radius |

**Max possible score:** +6 → SUMMARY_VEC  
**Min possible score:** -6 → SUMMARY_EXT  
**Total possible paths:** 96 distinct conversation paths  
**Total nodes:** 22