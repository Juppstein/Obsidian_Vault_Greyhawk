---
type: page-location
dg_campaign: saltmarsh
location-title: Die Verlassene Villa
tags:
  - Saltmarsh
  - Geisterhaus
---
# `= this.location-title`

## Beschreibung

Das verlassene Geisterhaus befindet sich nördlich von Saltmarsh ([[M1.png|Karte M1]]), etwas oberhalb der alten Hütte bei den Klippen wo sich auch [[M1B.png|die Grotte]] befindet.

> Die Straße zum Haus schlängelt sich durch die felsige Küstenlandschaft und gibt oft den Blick auf das Meer frei. Tief hängende Wolken drücken auf euch, gelegentlich taucht das Sonnenlicht über dem Wasser auf. Ein steifer Wind weht von den Wellen heran und trägt den salzigen Geruch des aufgewühlten Salzwassers mit sich.



## Karten


![[Haunted_House.png]]

### Erdgeschoss
![[Villa_1.jpg]]

### Kellergewölbe
![[Villa_2.jpg]]
---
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
