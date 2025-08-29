---
type: page-location
dg_campaign: saltmarsh
location-title: Die Grotte der Seehexe
tags:
  - Saltmarsh
---

# `= this.location-title`


## Beschreibung

Man kam in diese Höhle durch die Grotte [[M1B.png]] (Thar Be Gold) an der Klippe [[Nördlich von Saltmarsh (M1)]]

## Karten
![[Grotto_Sea_Hag.jpg]]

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
