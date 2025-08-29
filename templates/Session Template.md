---
type: page-session
dg_campaign:
date:
session-title: "{UNTITLED}"
location:
tags:
---
**`= this.date`**


# `= this.session-title`

## Wichtige Momente
{CONTENT}
## Zusammenfassung
{CONTENT}
## Details
{CONTENT}

---

#### NPCs
```dataview
TABLE WITHOUT ID file.link AS "Character Name", upper(status) AS "Current Status", job-title AS "Role", groups AS "Affiliations"
FROM outgoing([[]])
WHERE type = "character" & is-npc
```