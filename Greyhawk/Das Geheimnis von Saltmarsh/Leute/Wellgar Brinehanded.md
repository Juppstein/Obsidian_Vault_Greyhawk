---
type: character
is-npc: true
dg_campaign: saltmarsh
status: lebend
char-age:
groups:
  - Procan
job-title: Priester
---

>[!INFO] Beschreibung
>- ![[Wellgar.png|300]]
>- **Alter:** `= this.char-age`
>- **Status**: `= this.status`
>- **Gruppierung**: `= this.groups`
>- **Beschreibung:** Ein etwas exzentrischer Ex-Seemann, der jetzt als Oberpriester in der Kirche von Procan in Saltmarsh dient.
 
 >[!NOTE] Hintergrund
 > Wellgar hat trotz seines fortgeschrittenen Alters ein scharfes Gedächtnis und eine nach aussen mürrische Natur. Er kann sich an jeden Sturm, jedes verlorene Schiff und jeden enormen Fang erinnern, der jemals in Saltmarshs Gewässern eingeholt wurde.

>[!TIP] Erscheint in
 >```dataview
TABLE WITHOUT ID file.link AS "Session", session-title AS "Title", date
FROM -"_resources/page_templates" AND [[#]]
WHERE type = "page-session"
SORT session-num asc