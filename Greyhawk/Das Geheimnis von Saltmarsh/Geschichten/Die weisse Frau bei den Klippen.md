---
type: page-story
dg_campaign: saltmarsh
story-title: Die weisse Frau bei den Klippen
tags:
  - Saltmarsh
  - Geisterhaus
  - Secunforth
---

# `= this.story-title`


## Details

Die Gräfin **(Name?)** von [[Haus Secunforth]] wartete in der [[Haus am Kliff|Hütte]] in der falschen Hoffnung, dass ihr Ehemann wieder zurückkommen würde. Sie starb dort auch und kam als Geist wieder, der fortan regelmässig von der Hütte zu den Klippen lief und von dort auf die See hinaus schaute. 

Der Ehemann, Ranulf Wymar,  wurde in Wahrheit damals entführt und das Schiff mit dem Lösegeld ist auf See gesunken. Daraufhin entschloss man sich ihn aufzugeben. 

[[Eufenia Wasserbieber]]'s Mann erfuhr davon und hatte von da an das Ziel, das Geld zu finden. 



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
