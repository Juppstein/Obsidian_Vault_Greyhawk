---
type: page-session
dg_campaign: saltmarsh
date: 22 Flocktime 578
session-title: Die Zwergenminen, Teil 1
location:
tags:
  - Saltmarsh
  - Zwergenminen
---
**`= this.date`**


# `= this.session-title`

## Wichtige Momente

- Konflikt zwischen [[Manistrat Kupferlocke]] und [[Thratouk Münzenbrecher]]
- [[Bebic Höhlenwut]] kommt als Hilfe mit in die Mine
- [[Bebic Höhlenwut]] scheint teils verwirrt und wirkt seltsam
- Erste Kontakte mit Untoten die unter dem Einfluss eines dunklen Nebels zu sein scheinen ( [[Miasma]])

## Details

**22 Flocktime, 578.**

Ankunft bei Mine am Abend gleichen Tages. Keine festen Gebäude, nur Zelte. [[Thratouk Münzenbrecher]] (ziviler Berater) hat ein Problem mit [[Manistrat Kupferlocke]]. Silber wird im Tagbau  abgetragen, 25 Minenarbeiter, 1 Schichten-Abbau, Mine bringt guten Ertrag. Thratouk versucht Manistrat zu diskreditieren. Er hat die Sträflinge unter sich, Manistrat die professionelle Mineure. [[Bebic Höhlenwut]] ist ein glühender Anhänger von Manistrat.

**23 Flocktime 578**
Einstieg in die Mine am Morgen des 23ten.

![[session_6_maps.png|500]]

7 Untotenköpfe + Silberbrocken in einem Sack im ersten Gang deponiert.

![[Zwergenmine_1.jpg|400]]

---

#### NPCs
```dataview
TABLE WITHOUT ID file.link AS "Character Name", upper(status) AS "Current Status", job-title AS "Role", groups AS "Affiliations"
FROM outgoing([[]])
WHERE type = "character" & is-npc
```
