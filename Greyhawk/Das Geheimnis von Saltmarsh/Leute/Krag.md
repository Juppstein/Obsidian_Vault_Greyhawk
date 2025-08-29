---
type: character
is-npc: true
dg_campaign: saltmarsh
status: lebend
char-age:
groups:
  - Procan
job-title: Totengräber
---

>[!INFO] Beschreibung
>- ![[Krag.png|300]]
>- **Alter:** `= this.char-age`
>- **Status**: `= this.status`
>- **Gruppierung**: `= this.groups`
>- **Beschreibung:** Krag ist der Totengräber und Friedhofswärter in Saltmarsh. Er arbeitet mit [[Wellgar Brinehanded]] zusammen.
 
 >[!NOTE] Hintergrund
 > Krag ist eine Art Historiker, spezialisiert in der Geschichte von Saltmarsh. Er unterhält eine ausführliche Sammlung von Werken über die Historie der Stadt und ihrer Umgebung.

>[!TIP] Erscheint in
 >```dataview
TABLE WITHOUT ID file.link AS "Session", session-title AS "Title", date
FROM -"_resources/page_templates" AND [[#]]
WHERE type = "page-session"
SORT session-num asc