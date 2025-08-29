---
type: page-location
dg_campaign: saltmarsh
location-title: Saltmarsh und Umgebung
tags:
  - Saltmarsh
  - Location
  - Keoland
---

# `= this.location-title`


## Beschreibung
{CONTENT}
## Karten

![[Saltmarsh_Environs.jpg]]


---

#### NPCs
```dataview
TABLE WITHOUT ID file.link AS "Character Name", upper(status) AS "Current Status", job-title AS "Role", groups AS "Affiliations"
FROM outgoing([[]])
WHERE type = "character" & is-npc
```

>[!TIP] Erscheint in
 >```dataview
TABLE WITHOUT ID file.link AS "Session", session-title AS "Title", date
FROM -"_resources/page_templates" AND [[#]]
WHERE type = "page-session"
SORT session-num asc