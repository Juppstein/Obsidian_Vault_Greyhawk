---
type: page-session
dg_campaign: saltmarsh
date:
session-title: Verlassene Villa
location: "[[Verlassene Villa]]"
tags:
  - Saltmarsh
  - Session
---

# `= this.session-title`

[[Verlassene Villa|Karte zur Geistervilla]]

## Wichtige Momente

- Trafen auf den "gefesselten" [[Ned Shakeshaft]]
- Auflösen des Fluches, der ein geisterhaftes Kind stets durch das Haus wandeln liess.
- Kolonie Pilze gefunden, die für [[Ferrin Castilar]] interessant ist (Pilzeintopf)
- Im Untergeschoss versteckten Zugang zu unterirdischem Stützpunkt gefunden
- Kampf gegen den untoten [[Der Alchemist|Alchimisten]], den letzten Besitzer der Villa
- Die letzten Flaschen Miasma gefunden


## Zusammenfassung

- Durchsuchung eines abgeschlossenen Raumes der einer Person namens [[Sanbalet]] gehört.
- Es muss sich regelmässig eine Gruppe in den Kellergewölben aufhalten, aber bis jetzt ist nicht klar wer und in welchen Abständen ([[Rätsel und offene Fragen]]).

## Details




![[Untoter_Alchemist.png|250]]

---

#### NPCs
```dataview
TABLE WITHOUT ID file.link AS "Character Name", upper(status) AS "Current Status", job-title AS "Role", groups AS "Affiliations"
FROM outgoing([[]])
WHERE type = "character" & is-npc
```