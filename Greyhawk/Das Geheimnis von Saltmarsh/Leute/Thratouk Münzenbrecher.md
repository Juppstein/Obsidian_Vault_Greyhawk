---
type: character
is-npc: true
dg_campaign: saltmarsh
status: lebend
char-age:
groups:
  - Königliche Minengesellschaft
job-title:
---

>[!INFO] Beschreibung
>- ![[default_portrait.png|300]]
>- **Alter:** `= this.char-age`
>- **Status**: `= this.status`
>- **Gruppierung**: `= this.groups`
> - **Beschreibung:** Wurde als ziviler Berater bei der Mine eingesetzt, war auf Konfrontation zu [[Manistrat Kupferlocke]], und der Gruppe nicht freundlich eingestellt.
 
 >[!NOTE] Hintergrund
 > {CONTENT}

>[!TIP] Erscheint in
 >```dataview
TABLE WITHOUT ID file.link AS "Session", session-title AS "Title", date
FROM -"_resources/page_templates" AND [[#]]
WHERE type = "page-session"
SORT session-num asc