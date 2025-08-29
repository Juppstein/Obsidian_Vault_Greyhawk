---
type: character
is-npc: true
dg_campaign: saltmarsh
status: lebend
char-age:
groups:
job-title: Schankwirt
---

>[!INFO] Beschreibung
>- ![[Kreb_Shenker.png|300]]
>- **Alter:** `= this.char-age`
>- **Status**: `= this.status`
>- **Gruppierung**: `= this.groups`
>- **Beschreibung:** Wirt der Taverne zum Leeren Netz in Saltmarsh
 
 >[!NOTE] Hintergrund
 > {CONTENT}

>[!TIP] Erscheint in
 >```dataview
TABLE WITHOUT ID file.link AS "Session", session-title AS "Title", date
FROM -"_resources/page_templates" AND [[#]]
WHERE type = "page-session"
SORT session-num asc