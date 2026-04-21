# Transcript — Persona 2: Internal / Contributing / Wide

**Character:** Priya, a senior product manager. Had a tough sprint review but found a workaround, stayed late to help a struggling teammate, and kept the customer impact front of mind throughout.

---

**[START]**
> Welcome back. Before you close the day — one honest look at it.
> How would you describe today in a single word?

→ **Draining**

*Signal recorded: START.mood = "draining"*
*Next node: A1_Q1*

---

**[A1_Q1] Axis 1 · Locus of Control**
> When something didn't go as planned today, what was your first instinct?

→ **I found a workaround and kept moving**

*Signal: locus = +1*
*Next node: A1_Q2*

---

**[A1_Q2] Axis 1 · Locus of Control**
> Think of the moment today where you felt least in control. Looking back — was there a choice available to you, even a small one?

→ **Yes — I can see it now, even if I didn't then**

*Signal: locus += +1 → total locus = +2*
*Next node: A1_DECISION*

---

**[A1_DECISION]** locus_score = +2 → route to **A1_R_INTERNAL**

---

**[A1_R_INTERNAL] Reflection**
> You noticed your hand on the wheel today — even when the road was rough.
>
> That kind of awareness isn't passive. It's what makes adaptation possible. What you can name, you can navigate.

→ *[Continue]*

---

**[A1_BR] Bridge**
> From *how you responded* — to *what you brought*.

→ *[Continue]*

---

**[A2_Q1] Axis 2 · Orientation**
> Which moment from today feels most like *you* when you look back at it?

→ **I helped someone with something that wasn't my job**

*Signal: orientation = +1*
*Next node: A2_Q2*

---

**[A2_Q2] Axis 2 · Orientation**
> At the end of today, what occupied your mind more?

→ **What I contributed — problems solved, people helped**

*Signal: orientation += +1 → total orientation = +2*
*Next node: A2_DECISION*

---

**[A2_DECISION]** orientation_score = +2 → route to **A2_R_CONTRIBUTION**

---

**[A2_R_CONTRIBUTION] Reflection**
> You gave something today that didn't require anyone to notice. That's not naivety — it's the kind of contribution that compounds quietly.
>
> People who operate this way don't just do good work. They raise the quality of the work around them.

→ *[Continue]*

---

**[A2_BR] Bridge**
> From *what you gave* — to *who you touched*.

→ *[Continue]*

---

**[A3_Q1] Axis 3 · Radius**
> When you picture today's biggest challenge — who else is in that picture?

→ **The customer or end-user we're ultimately serving**

*Signal: radius = +1*
*Next node: A3_Q2*

---

**[A3_Q2] Axis 3 · Radius**
> Did you do anything today — even something small — that made someone else's day a little easier?

→ **Yes, intentionally — I made time for it**

*Signal: radius += +1 → total radius = +2*
*Next node: A3_DECISION*

---

**[A3_DECISION]** radius_score = +2 → route to **A3_R_WIDE**

---

**[A3_R_WIDE] Reflection**
> You held more than just your own corner today. You thought past yourself — to your team, your colleagues, or the people your work ultimately serves.
>
> Maslow called this self-transcendence: not the loss of self, but the expansion of what self cares about. That's not sacrifice. It's the direction in which meaning lives.

→ *Next: SUM_DEC*

---

**[SUM_DEC]**
- locus = +2
- orientation = +2
- radius = +2
- **total = +6** → route to **SUMMARY_VEC**

---

**[SUMMARY_VEC] End of day**
> Today's shape:
>
> ▸ You saw your agency — even where things were imperfect.
> ▸ You gave something, without needing it recognized.
> ▸ You held space for more than just your own experience.
>
> That's not a perfect day. It's a directed one. The kind that compounds.
>
> Close the laptop. You showed up.

---

**Score summary:**
| Axis | Score |
|------|-------|
| Locus | +2 |
| Orientation | +2 |
| Radius | +2 |
| **Total** | **+6** |

**Path:** SUMMARY_VEC

---

## Side-by-side comparison

| | Persona 1 (Arjun) | Persona 2 (Priya) |
|---|---|---|
| Mood | Frustrating | Draining |
| Locus response | Felt blocked; no choice seen | Found workaround; saw choice in hindsight |
| Locus reflection | External — "happened to you" | Internal — "hand on the wheel" |
| Orientation response | Felt unacknowledged; mind on credit | Helped someone; mind on contribution |
| Orientation reflection | Entitlement — "what you were owed" | Contribution — "compounds quietly" |
| Radius response | Alone; heads-down | Customer in mind; made time for others |
| Radius reflection | Narrow — "frame stayed close" | Wide — "self-transcendence" |
| **Summary** | **SUMMARY_EXT** | **SUMMARY_VEC** |
| **Total score** | **-6** | **+6** |

Both paths through the same 22-node tree. Same questions. Same logic. Entirely different conversations — because the branching responds to the person, not to a script.