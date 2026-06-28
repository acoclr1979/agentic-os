# IKE Prompt — Raw Meeting Handoff
**Use in:** MS365 Copilot (Outlook or Teams)  
**Trigger:** Manually, every Friday by 3pm  
**Send output to:** acoclr1979@gmail.com

---

## Prompt (copy exactly)

```
Pull my Outlook calendar for this week (Monday through Sunday)
and next week (Monday through Sunday).

Output a raw meeting list only. Use this exact format:

THIS WEEK — [Mon Date] to [Sun Date]

DAY, DATE | START–END | MEETING TITLE

NEXT WEEK — [Mon Date] to [Sun Date]

DAY, DATE | START–END | MEETING TITLE

Rules:
- Include every calendar item: meetings, reminders,
  focus blocks, webinars, 1:1s — everything
- List in chronological order by day and time
- Do not skip any items
- Do not assess importance or criticality
- Do not flag conflicts
- Do not summarize, recommend, or explain anything
- No headers beyond the two week labels above
- No commentary before or after the list
```

---

## Email Format

**TO:** acoclr1979@gmail.com  
**SUBJECT:** IKE Weekly Handoff — Week of [Mon Date]  
**BODY:** Paste raw output only. Nothing else.

---

## Notes

- Raw output only — Claude does the conflict detection and analysis
- Do not edit or clean the output before sending
- If Copilot drifts from the format, re-paste the prompt and regenerate
- Gmail label: `IKE Handoff` — filter already configured
