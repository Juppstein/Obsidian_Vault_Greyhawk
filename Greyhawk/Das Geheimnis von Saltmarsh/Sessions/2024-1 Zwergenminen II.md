---
type: page-session
dg_campaign: saltmarsh
date:
session-title: Die Zwergenminen, Teil 2
location:
tags:
  - Saltmarsh
  - Zwergenminen
---
**`= this.date`**


# `= this.session-title`

## Wichtige Momente
{CONTENT}
## Zusammenfassung
{CONTENT}
## Details

![[Zwergenmine_3.jpg|300]]


![[Zwergenmine_2.jpg|400]]

![[Zwergenmine_4.jpg|500]]

---

#### NPCs
```dataview
TABLE WITHOUT ID file.link AS "Character Name", upper(status) AS "Current Status", job-title AS "Role", groups AS "Affiliations"
FROM outgoing([[]])
WHERE type = "character" & is-npc
```