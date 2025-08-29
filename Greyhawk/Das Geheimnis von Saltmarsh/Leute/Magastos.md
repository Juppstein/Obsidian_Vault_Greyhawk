---
type: character
is-npc: true
dg_campaign: saltmarsh
status: tot
char-age:
groups:
job-title: Lehrling
---

>[!INFO] Beschreibung
>- ![[Magastos.png|400]]
>- **Alter:** `= this.char-age`
>- **Status**: `= this.status`
>- **Gruppierung**: `= this.groups`
> - **Beschreibung:** Ehemals Lehrling von [[Keledek der Unerwähnte]]. Verstarb bei der Untersuchung eines Spruchbuches im Turm von Keledek
 
 >[!NOTE] Hintergrund
 > {CONTENT}

>[!TIP] Erscheint in
 >```dataview
TABLE WITHOUT ID file.link AS "Session", session-title AS "Title", date
FROM -"_resources/page_templates" AND [[#]]
WHERE type = "page-session"
SORT session-num asc