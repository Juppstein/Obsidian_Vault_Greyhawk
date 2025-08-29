---
type: page-location
dg_campaign: saltmarsh
location-title: Keoland
tags:
  - Saltmarsh
  - Location
  - Keoland
---

# `= this.location-title`

Keoland, eigentlich bekannt als das **Königreich Keoland**, ist eine Nation in der Sheldomar im Westen der Flanaess. Es ist das älteste durchgehend regierte Menschen-Reich in der Flanaess und kann seine ununterbrochene Thronfolge fast tausend Jahre zurückverfolgen.


## Beschreibung

**Lokale Gottheit**: Procan, Gott der Meere/Stürme


**Herrscher**:	König Kimbertos Skotti (564-)
**Regierung**:	Konstitutionelle Monarchie
**Gegründet**:	-342 CY

**Demografie**
Hauptstadt:	Niole Dra
Großstädte:	Niole Dra

Provinzen:	Königlicher Bezirk, 26 weitere Herzogtümer, Grafschaften, Märsche, Territorien und Baronien.
Bevölkerung:	1.800.000
Rassen:	Mensch (SOf), Elf, Gnom, Halbling, Halbelf, Zwerg
Sprachen:	Allgemein, Keolandisch, Elbisch, Gnomisch und Halbling


## Karten
![[Azure_Sea_Keoland.webp]]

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
