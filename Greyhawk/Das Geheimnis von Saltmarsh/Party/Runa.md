---
type: character
is-npc: false
dg_campaign: saltmarsh
player: Corinne
status: lebend
char-age: jung
groups:
  - Helden
job-title:
tags:
  - Spieler
---

>[!INFO] Beschreibung
>- ![[Runa.png|300]]
>- **Alter:** `= this.char-age`
> - **Beschreibung:** Mönch Stufe ???
> - **Gesinnung:** Neutral
 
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