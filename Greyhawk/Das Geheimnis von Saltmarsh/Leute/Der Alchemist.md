---
type: character
is-npc: true
dg_campaign: saltmarsh
status: tot
char-age: untot
groups:
job-title: Alchemist
tags:
  - Saltmarsh
  - Gegner
---

>[!INFO] Beschreibung
>- ![[Untoter_Alchemist.png|300]]
>- **Alter:** `= this.char-age`
>- **Status**: `= this.status`
>- **Gruppierung**: `= this.groups`
>- **Beschreibung:** Der Alchemist ist wohl durch seine Arbeit am [[Miasma]] nach seinem Ableben als Untoter wiederauferstanden. Wir trafen ihn zu einem finalen Endkampf in seinem Studierzimmer im Untergeschoss der [[Verlassene Villa|verlassenen Villa]]
 
 >[!NOTE] Hintergrund
 > Der Alchemist hat es durch seine Forschung geschafft, das von den Hexen erschaffene Miasma in eine Flüssigkeit zu destillieren, die sich in Flaschen abfüllen liess, um die Krankheit noch weiter in das Land tragen zu können.


---

>[!TIP] Erscheint in
 >```dataview
TABLE WITHOUT ID file.link AS "Session", session-title AS "Title", date
FROM -"_resources/page_templates" AND [[#]]
WHERE type = "page-session"
SORT session-num asc