---
type: character
is-npc: true
dg_campaign: saltmarsh
status: lebend
char-age: mittel
groups:
  - Traditionalisten
job-title: Reeder
tags:
  - Saltmarsh
  - Stadtrat
---

>[!INFO] Beschreibung
>- ![[Gellan.png|300]]
>- **Alter:** `= this.char-age`
>- **Status**: `= this.status`
>- **Gruppierung**: `= this.groups`
>- **Beschreibung:** Reeder und Fischer
 
 >[!NOTE] Hintergrund
 > {CONTENT}

---

>[!TIP] Erscheint in
 >```dataview
TABLE WITHOUT ID file.link AS "Session", session-title AS "Title", date
FROM -"_resources/page_templates" AND [[#]]
WHERE type = "page-session"
SORT session-num asc