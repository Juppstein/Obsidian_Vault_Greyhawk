---
type: character
is-npc: true
dg_campaign: saltmarsh
status:
char-age:
groups:
job-title:
tags:
---

>[!INFO] Beschreibung
>- ![[default_portrait.png|300]]
>- **Alter:** `= this.char-age`
>- **Status**: `= this.status`
>- **Gruppierung**: `= this.groups`
>- **Beschreibung:** Der Name wurde in einem Brief des [[Der Alchemist|Alchemisten]] als Adressat erwähnt
 
 >[!NOTE] Hintergrund
 > Kein Hintergrund bekannt

---

>[!TIP] Erscheint in
 >```dataview
TABLE WITHOUT ID file.link AS "Session", session-title AS "Title", date
FROM -"_resources/page_templates" AND [[#]]
WHERE type = "page-session"
SORT session-num asc