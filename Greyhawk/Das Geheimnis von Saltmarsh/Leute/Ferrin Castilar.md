---
type: character
is-npc: true
dg_campaign: saltmarsh
status: lebend
char-age:
groups:
  - Obad-Hai
job-title: Druide
---

>[!INFO] Beschreibung
>- ![[Ferrin.png|300]]
>- **Alter:** `= this.char-age`
>- **Status**: `= this.status`
>- **Gruppierung**: `= this.groups`
>- **Beschreibung:**  Der Hüter und Druide des Hains in Saltmarsh
 
 >[!NOTE] Hintergrund
 > {CONTENT}

---

>[!TIP] Erscheint in
 >```dataview
TABLE WITHOUT ID file.link AS "Session", session-title AS "Title", date
FROM -"_resources/page_templates" AND [[#]]
WHERE type = "page-session"
SORT session-num asc