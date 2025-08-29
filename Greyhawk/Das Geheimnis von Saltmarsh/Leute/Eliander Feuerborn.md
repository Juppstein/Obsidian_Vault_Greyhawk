---
type: character
is-npc: true
dg_campaign: saltmarsh
status: lebend
char-age: älter
groups:
  - Loyalisten
job-title: Kommandant der Stadtwache
tags:
  - Saltmarsh
  - Stadtwache
---

>[!INFO] Beschreibung
>- ![[Eliander.png|300]]
>- **Alter:** `= this.char-age`
>- **Status**: `= this.status`
>- **Gruppierung**: `= this.groups`
>- **Beschreibung:** Läuft auf einem Holzbein, Narben im Gesicht, stur und loyal
 
 >[!NOTE] Hintergrund
 > Kommandant der Stadtwache

---

>[!TIP] Erscheint in
 >```dataview
TABLE WITHOUT ID file.link AS "Session", session-title AS "Title", date
FROM -"_resources/page_templates" AND [[#]]
WHERE type = "page-session"
SORT session-num asc