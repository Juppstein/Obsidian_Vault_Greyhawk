---
type: character
is-npc: true
dg_campaign: saltmarsh
status: lebend
char-age: "?"
groups:
job-title: Assassin
tags:
  - Saltmarsh
  - Geistervilla
  - Gegner
---

>[!INFO] Beschreibung
>- ![[Ned.png|300]]
>- **Alter:** `= this.char-age`
>- **Status**: `= this.status`
>- **Gruppierung**: `= this.groups`
>- **Beschreibung:** Assassine / Dieb im Auftrag einer noch unbekannten Fraktion
 
 >[!NOTE] Hintergrund
 > - Wir trafen Ned zum ersten Mal der alten [[Verlassene Villa|verlassenen Villa]]. Er sass gefesselt in einem Zimmer des Hauses. Das ganze Setup war uns von Anfang an suspekt, also sprach [[Juppsen]] einen [[1 - Friends (Ench)]] auf Ned, womit dieser sehr freundlich wurde, und nach unserer Anweisung nach das Haus verlies. Der Spruch hält nicht lange, wir wissen also nicht, wie Ned reagiert hat oder wo er hingegangen ist.
 > - Nach weiterer Suche im Haus fanden wir auch Neds Rüstung sowie einen  [[Gift-Dolch]]. 

---

>[!TIP] Erscheint in
 >```dataview
TABLE WITHOUT ID file.link AS "Session", session-title AS "Title", date
FROM -"_resources/page_templates" AND [[#]]
WHERE type = "page-session"
SORT session-num asc