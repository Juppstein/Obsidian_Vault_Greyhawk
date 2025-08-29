---
type: character
is-npc: true
dg_campaign: saltmarsh
status: lebend
char-age: älter
groups:
job-title: Lastesel
---

>[!INFO] Beschreibung
>- ![[mule.png|300]]
>- **Alter:** `= this.char-age`
>- **Status**: `= this.status`
>- **Gruppierung**: `= this.groups`
>- **Beschreibung:** Reginald der Lastenesel gehört [[Eufenia Wasserbieber]] und wurde der Gruppe freundlicherweise ausgeliehen. Er schon mehrfach ein treuer und nützlicher Helfer.
 
 >[!NOTE] Hintergrund
 > Ein zuverlässiges Mitglied der Gruppe. Ruhig und belastbar.

>[!TIP] Erscheint in
 >```dataview
TABLE WITHOUT ID file.link AS "Session", session-title AS "Title", date
FROM -"_resources/page_templates" AND [[#]]
WHERE type = "page-session"
SORT session-num asc