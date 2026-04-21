# Transcript — Persona 1: External / Entitled / Narrow

**Character:** Arjun, a mid-level analyst. Missed a deadline today because a stakeholder didn't send him data on time. He feels uncredited for good work he did last week and barely interacted with his team.

---

**[START]**
> Welcome back. Before you close the day — one honest look at it.
> How would you describe today in a single word?

→ **Frustrating**

*Signal recorded: START.mood = "frustrating"*
*Next node: A1_Q1*

---

**[A1_Q1] Axis 1 · Locus of Control**
> When something didn't go as planned today, what was your first instinct?

→ **I felt blocked by things outside my control**

*Signal: locus = -1*
*Next node: A1_Q2*

---

**[A1_Q2] Axis 1 · Locus of Control**
> Think of the moment today where you felt least in control. Looking back — was there a choice available to you, even a small one?

→ **No — the situation was genuinely out of my hands**

*Signal: locus += -1 → total locus = -2*
*Next node: A1_DECISION*

---

**[A1_DECISION]** locus_score = -2 → route to **A1_R_EXTERNAL**

---

**[A1_R_EXTERNAL] Reflection**
> Today felt like something that happened *to* you, more than something you moved *through*. That's an honest observation — not a verdict.
>
> One question to sit with: was there any moment, however small, where a different choice was yours to make?

→ *[Continue]*

---

**[A1_BR] Bridge**
> From *how you responded* — to *what you brought*.

→ *[Continue]*

---

**[A2_Q1] Axis 2 · Orientation**
> Which moment from today feels most like *you* when you look back at it?

→ **I felt the effort I put in wasn't acknowledged the way it deserved to be**

*Signal: orientation = -1*
*Next node: A2_Q2*

---

**[A2_Q2] Axis 2 · Orientation**
> At the end of today, what occupied your mind more?

→ **What I received — or didn't receive — in feedback, credit, support**

*Signal: orientation += -1 → total orientation = -2*
*Next node: A2_DECISION*

---

**[A2_DECISION]** orientation_score = -2 → route to **A2_R_ENTITLEMENT**

---

**[A2_R_ENTITLEMENT] Reflection**
> Today your attention pulled toward what you were owed — credit, recognition, fairness. That's human, especially on hard days.
>
> A useful reframe: the days when recognition feels most absent are often the days when giving something freely has the largest effect on how *you* feel about the work.

→ *[Continue]*

---

**[A2_BR] Bridge**
> From *what you gave* — to *who you touched*.

→ *[Continue]*

---

**[A3_Q1] Axis 3 · Radius**
> When you picture today's biggest challenge — who else is in that picture?

→ **No one else — it was mine to carry alone**

*Signal: radius = -1*
*Next node: A3_Q2*

---

**[A3_Q2] Axis 3 · Radius**
> Did you do anything today — even something small — that made someone else's day a little easier?

→ **Not really — I was heads-down on my own work**

*Signal: radius += -1 → total radius = -2*
*Next node: A3_DECISION*

---

**[A3_DECISION]** radius_score = -2 → route to **A3_R_NARROW**

---

**[A3_R_NARROW] Reflection**
> Today your frame stayed close — your tasks, your challenges, your experience of the day. Sometimes the work demands that. It's not selfishness.
>
> But here's a small experiment for tomorrow: notice one moment where someone near you needs something small. See how that changes how the day feels from the inside.

→ *Next: SUM_DEC*

---

**[SUM_DEC]**
- locus = -2
- orientation = -2
- radius = -2
- **total = -6** → route to **SUMMARY_EXT**

---

**[SUMMARY_EXT] End of day**
> Today's shape:
>
> It was a day where things felt beyond you — where the ledger felt unbalanced, where the frame stayed close.
>
> That's worth naming. Not to judge it, but because you can't navigate from where you aren't. You know where today landed. That awareness — right now, at the end of the day — is not a small thing.
>
> Tomorrow is a new path through the tree.

---

**Score summary:**
| Axis | Score |
|------|-------|
| Locus | -2 |
| Orientation | -2 |
| Radius | -2 |
| **Total** | **-6** |

**Path:** SUMMARY_EXT