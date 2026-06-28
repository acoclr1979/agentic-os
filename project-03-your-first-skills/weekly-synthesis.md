# Skill: Weekly Synthesis
**Version:** 1.0  
**Type:** Universal — follows you everywhere  
**Trigger:** "Weekly synthesis" or "Run my weekly synthesis"

---

## What This Skill Does

Takes raw inputs from three sources, synthesizes — not summarizes — the week, and produces a cognitive-friendly 1-pager to orient the week ahead.

Do not clean your notes before running this. Raw is fine. That is the point.

---

## Data Sources

Paste each source below its header when invoking this skill.

### Source 1 — Apple Notes Engine Inbox
Paste everything from your Engine Inbox folder. Raw voice captures, typed thoughts, web clips, fragments — all of it. Do not filter first.

> *[Paste raw Engine Inbox notes here]*

---

### Source 2 — IKE Meeting Handoff
Paste the raw IKE email from acoclr1979@gmail.com. Format: meetings listed by time, day, and title — no pre-analysis, no criticality scoring. Raw is intentional. Claude does the synthesis.

> *[Paste IKE raw email here]*

---

### Source 3 — Things 3 Inbox
Paste any open items from your Things 3 Inbox. Skip this section entirely if empty.

> *[Paste Things 3 Inbox items here — or skip]*

---

## Instructions for Claude

When given the above inputs:

1. Read all three sources fully before producing anything.
2. **Synthesize, do not summarize.** Look for themes, tensions, patterns, and signals — not just a list of what was captured.
3. Identify what is open, what is already decided, and what needs a decision this week.
4. **Skip any item marked `[CANCELLED]` in the IKE data** — do not include cancelled meetings in any analysis.
5. **Flag new unanchored threads** — if a topic appears in Engine Inbox with no corresponding calendar time, task, or system entry, call it out by name in Open Threads.
6. **From the raw IKE meeting data, do the analysis yourself:**
   - Identify conflicts (overlapping time blocks)
   - Assess criticality (governance, 1:1s, and operating reviews = high; webinars, reminders, optional sessions = low)
   - Flag overloaded days
   - Surface the 3–5 meetings that require Adam's personal presence or a decision before they arrive
   - Recommend what to delegate or decline — don't just list everything
7. Treat IKE data as a briefing to react to personally — not a transcript to re-summarize.
8. Keep output tight. No filler. No generic motivation. One page.

---

## Output Format

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
WEEKLY SYNTHESIS — [Date]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

WEEK AHEAD
[From IKE handoff — key meetings by day, what each one requires,
anything to prepare before it arrives]

─────────────────────────────────────────

CAPTURES FROM THE WEEK
[Distilled from Engine Inbox — not a transcript, a distillation.
What actually mattered? What's a signal worth keeping?]

─────────────────────────────────────────

OPEN THREADS
[What is still in motion — not tasks, but active thinking that
has not resolved yet. Name the thread, not the to-do.]

─────────────────────────────────────────

DECISIONS NEEDED
[What requires a clear yes/no or direction this week.
If it can wait, it does not belong here.]

─────────────────────────────────────────

ONE MOVE PER LANE
Career     →
Financial  →
Home       →
Health     →
Parents    →
Spouse     →
Kids       →
Culture    →

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

---

## Operating Notes

- Raw Apple Notes are expected. Do not pre-clean before running.
- If Things 3 Inbox is empty, skip Source 3 entirely.
- IKE handoff is intentionally raw — time, day, meeting title only. Claude does the conflict detection, criticality assessment, and delegation recommendations. Do not ask IKE to pre-analyze.
- IKE runs on Microsoft M365 models which drift in quality. Raw data is more reliable than IKE's synthesis.
- IKE handoff may arrive Friday or Monday — use whichever is most recent.
- If no IKE email is available, skip the Week Ahead section and note it.
- One Move Per Lane should be the smallest useful action — not a project, a move.
- This is v1. Run it on real material, note what is missing or off, then refine.

---

## Skill Backlog
*Per curriculum tip 05 — ideas for future skills to build:*

- [ ] Meeting debrief skill — capture → distill → route to care journal or Google Docs
- [ ] Email triage skill — IKE-style triage for Yahoo/Gmail inboxes
- [ ] Idea → Framework skill — turn a raw voice note into a reusable 1-pager
