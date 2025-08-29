---
type: character
is-npc: true
dg_campaign: saltmarsh
status: lebend
char-age: mittel
groups:
job-title: Gemischtwarenhändler
---

>[!INFO] Beschreibung
>- ![[Winston.png|300]]
>- **Alter:** `= this.char-age`
>- **Status**: `= this.status`
>- **Gruppierung**: `= this.groups`
>- **Beschreibung:** Inhaber des Gemischtwarenladens in Saltmarsh, wobei Winston scheinbar ¨spezielle¨ Kontakte hat um auch exotische Gegenstände, für den richtigen Preis, zu beschaffen.
 
 >[!NOTE] Hintergrund
 > {CONTENT}

---

>[!TIP] Erscheint in
 >```dataview
TABLE WITHOUT ID file.link AS "Session", session-title AS "Title", date
FROM -"_resources/page_templates" AND [[#]]
WHERE type = "page-session"
SORT session-num asc