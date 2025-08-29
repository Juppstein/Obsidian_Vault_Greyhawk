---
type: character
is-npc: false
dg_campaign: saltmarsh
player: Thorsten
status: lebend
char-age: "21"
groups:
job-title: Magier
---

>[!INFO] Beschreibung
>- {INLINE IMAGE HERE}**Alter:** `= this.char-age`
> - **Beschreibung:** {CONTENT}
> - **Persönlichkeit:** {CONTENT}
 
 >[!NOTE] Hintergrund
 > {CONTENT}
 
 >[!NOTE] Attribute
 [[Charakterblatt_2e__JUPPSEN-250826.pdf]]

>[!TIP] Erscheint in
 >```dataview
TABLE WITHOUT ID file.link AS "Session", session-title AS "Title", date
FROM -"_resources/page_templates" AND [[#]]
WHERE type = "page-session"
SORT session-num asc