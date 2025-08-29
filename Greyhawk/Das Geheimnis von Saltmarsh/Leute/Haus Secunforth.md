---
type: character
is-npc: true
dg_campaign: saltmarsh
status: aktiv
char-age:
groups:
  - Sul
job-title: Adelsfamilie
tags:
  - Greyhawk
  - Keoland
  - Salinmoor
---

>[!INFO] Beschreibung
>- ![[Salinmoor.png|300]]
>- **Status**: `= this.status`
>- **Gruppierung**: `= this.groups`
>- **Beschreibung:** **Haus Secunforth** ist ein Suel Adelshaus, das [[Keoland]] während der Großen Migration besiedelte. House Secunforth regiert die Grafschaft von Salinmoor, in der auch [[Saltmarsh]] liegt. Cronin Secunforth III ist der derzeitige Viscount von Salinmoor
 
 >[!NOTE] Hintergrund
 > 

---

>[!TIP] Erscheint in
 >```dataview
TABLE WITHOUT ID file.link AS "Session", session-title AS "Title", date
FROM -"_resources/page_templates" AND [[#]]
WHERE type = "page-session"
SORT session-num asc