# Write-up: Design Rationale for the Daily Reflection Tree

---

## Why these questions

The hardest constraint in this assignment was the ban on free text. Every question had to offer options that genuinely capture a spectrum — where the "wrong" answer is still honest, and where choosing it doesn't feel like a trap.

**Axis 1 (Locus)** needed questions that surfaced instinct, not ideal self-image. "What was your first instinct?" is better than "Did you take responsibility?" because it asks for a behavior, not a judgment. The follow-up — "was there a choice available to you?" — is designed for the employee on the external end of the spectrum. It doesn't demand they admit fault. It simply invites a second look. That's the difference between reflection and interrogation.

**Axis 2 (Orientation)** is the trickiest axis because entitlement is invisible to the person who holds it. Asking "were you entitled today?" would be useless. Instead, the first question asks what moment felt *most like you* — a softer frame that lets the employee self-identify without a loaded label. The second question shifts to mind-share: what did you find yourself *thinking about more?* Thinking patterns are harder to dress up than stated values.

**Axis 3 (Radius)** exploits a clean visual: "who else is in the picture?" The options are ordered by radius — self, proximate, other, wide — which lets even a self-centric employee move along the spectrum naturally. The follow-up is concrete and observable: did you make anyone's day easier? It doesn't ask for philosophical self-transcendence. It asks for one small action.

---

## How branching was designed

The tree has two branching mechanisms.

**Per-axis decision nodes** resolve based on the sum of that axis's signals. A signal of +1 (internal/contribution/wide) or -1 (external/entitlement/self) is recorded per option. If the axis sum is ≥ 1, the employee gets the affirming reflection. If ≤ 0, they get the reframing reflection. A mixed employee (one internal + one external) tips into the reframing branch — a deliberate choice. Mild positivity deserves acknowledgment, but the more useful intervention is reflection, not praise.

**Summary routing** aggregates all three axis scores. Total ≥ 4 → "directed day" summary. Total 0–3 → "honest day" summary. Total < 0 → "naming it" summary. These thresholds avoid two failure modes: a tree that only ever gives positive feedback (useless) and a tree that moralizes on hard days (harmful).

**The bridges** between axes are not decorative. Each reframes the previous axis's insight as the motivation to look at the next. "From how you responded — to what you brought" is a causal framing: how you respond to difficulty shapes what you're able to give. "From what you gave — to who you touched" widens the lens progressively. The axes were designed to pull in one direction, not operate as three independent quizzes.

---

## Psychological grounding

The psychological sources shaped specific design decisions, not just vocabulary.

**Rotter (1954)** argues locus of control is a stable trait, not a situational one — which is why the first axis question asks about instinct, not considered reflection. Instinct is closer to the true locus.

**Dweck (2006)** distinguishes growth from fixed mindset not by outcome but by interpretation of failure. The A1_Q2 question ("was there a choice available to you?") operationalizes this: the growth-mindset interpretation of any hard situation is that learning was available somewhere in it.

**Campbell et al. (2004)** notes entitlement manifests as a distorted credit-contribution ratio. The Axis 2 questions avoid the word entitlement entirely. They ask about attention and moments — which is where the distortion actually shows up before the person can rationalize it away.

**Organ (1988)** on Organizational Citizenship Behavior directly shaped the contribution-side options: helping with something not your job, doing something extra without being asked — these are canonical OCB behaviors, not invented descriptors.

**Maslow (1969)** on self-transcendence provided the Axis 3 reflection's core claim: that the expansion of concern isn't self-sacrifice, it's the most reliable route to meaning. This reframe is more psychologically accurate than "think of others" — and far less preachy.

---

## Trade-offs made

**Fixed options vs. nuance.** Some options inevitably miss edge cases. The mitigation is offering options that acknowledge ambiguity (the "maybe" and "both equally" choices) with a neutral signal (0), so that honest uncertainty isn't penalized.

**Axis depth vs. fatigue.** Two questions per axis was a deliberate minimum. Three would be more statistically reliable but risks fatigue at 7pm. The opening mood question is a warmup — no scored signal, just barrier reduction.

**Tone vs. precision.** Reflection texts are written to feel like a colleague talking, not a framework being recited. Maslow's 1969 paper uses more qualified language than the reflection text does. That's a trade I'd make again — the tool is used by tired humans, not academics.

---

## What I'd improve with more time

1. **Per-answer interpolation.** The data structure supports `stores_as` fields on every question node. I'd build template interpolation so the summary references specific answers — "you said you found a workaround earlier — that's the agency the locus reflection pointed to" — rather than a generic closing.

2. **Longitudinal tracking.** A week of sessions would reveal patterns invisible in a single day. I'd add a lightweight local-storage log and a weekly summary node comparing today's scores to a 7-day moving average.

3. **Deeper Axis 1 branching.** The locus axis is the most psychologically rich but has the simplest branching. With more nodes, I'd distinguish "situational" external locus (today was genuinely hard) from "habitual" external locus (this pattern recurs) — the interventions are different.

4. **Calibration testing.** Signal weights and summary thresholds were set by logic, not data. Running the tree with real users and comparing self-reported wellbeing to scores would let me calibrate the thresholds empirically rather than by design assumption.