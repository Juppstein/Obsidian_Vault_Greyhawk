---
type: character
is-npc: false
dg_campaign: saltmarsh
player: Beni
status: lebend
char-age: jung
groups:
  - Helden
job-title: Kleriker
tags:
  - Spieler
---

>[!INFO] Beschreibung
>- ![[Firion.png|300]]
>- **Alter:** `= this.char-age`
> - **Beschreibung:** {CONTENT}
> - **Gesinnung:** {CONTENT}
 
 >[!NOTE] Hintergrund
 > ...
 
 >[!NOTE] Attribute
 >...

---

>[!TIP] Erscheint in
 >```dataview
TABLE WITHOUT ID file.link AS "Session", session-title AS "Title", date
FROM -"_resources/page_templates" AND [[#]]
WHERE type = "page-session"
SORT session-num asc