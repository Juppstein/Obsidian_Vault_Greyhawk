---
type: page-story
dg_campaign: saltmarsh
story-title: Quest- und Aufgabenliste
tags:
  - Saltmarsh
  - Aufgaben
---

# `= this.story-title`


## Liste


**Zwerge:**
- [ ] Tunnelschacht bei den Minen untersuchen, Anzeichen von Troglodyten,
- [x] Die Quelle von Zombies in den Minen finden, Infos bei [[Manistrat Kupferlocke]]


**Stadtwache:**
- [x] Bande von Goblins (10-15) in Ruine [[Alter Wachturm]] search and destroy, 300 Gold je
- [x] Vermisste Patrouille finden, 300 Gold je


**Alte Frau ([[Eufenia Wasserbieber]])**
- [x] Dachboden ausräumen, 150 Silber je
- [x] Karte ihres verstorbenen Mannes folgen (M1)


**Bibliothek von [[Krag]]:**
- [x] Untote/Miasma in den Höhlen/Minen/Hügeln von M1-A

**[[Verlassene Villa]]:**
- [x] Brechen des Fluchs um die Geistererscheinung des kleinen Kinds mit Anhang
- [x] [[Ned Shakeshaft]] umgangen (vorerst)

**[[Höhle der Nachthexe]]:**
- [ ] Zerstörung des Geistes der letzten Hexe
- [ ] Zerstörung des letzten Restes des aktiven [[Miasma]]
- [ ] Bergung der Kiste des [[Malekastos]]
- [ ] Brief in Kiste brachte uns auf die Spur des [[Der Alchemist|Alchemisten]] in der [[Verlassene Villa|verlassenen Villa]]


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
