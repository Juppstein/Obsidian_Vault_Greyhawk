---
type: character
is-npc: true
dg_campaign: saltmarsh
status: lebend
char-age:
groups:
  - Iuz
job-title: Kapitän
---

>[!INFO] Beschreibung
>- ![[Xendros.png|300]]
>- **Alter:** `= this.char-age`
>- **Status**: `= this.status`
>- **Gruppierung**: `= this.groups`
> - **Beschreibung:** Kapitänin eines Handelsschiffes das zur Zeit in Saltmarsh angelegt hat. Es wird vermutet, dass ihr Schiff im Auftrag von Iuz unterwegs ist.
 
 >[!NOTE] Hintergrund
 > Xendros bietet ihre Dienste als Ausbilderin für Diebe an.

>[!TIP] Erscheint in
 >```dataview
TABLE WITHOUT ID file.link AS "Session", session-title AS "Title", date
FROM -"_resources/page_templates" AND [[#]]
WHERE type = "page-session"
SORT session-num asc