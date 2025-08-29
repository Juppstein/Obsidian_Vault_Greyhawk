---
type: page-story
dg_campaign: saltmarsh
story-title: Rätsel und offene Fragen
tags:
  - Saltmarsh
  - Rätsel
---

# `= this.story-title`


- [ ] Wer ist [[Sanbalet]]
- [ ] Wer sind die Personen die im Keller der Villa ein-und ausgehen
- [ ] Wo ist [[Ned Shakeshaft]] (der "Gefesselte" aus dem ersten stock der Villa)
- [ ] Wer ist [[2024-2 Grotte der Nachthexe#Details|Angara]]?  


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
