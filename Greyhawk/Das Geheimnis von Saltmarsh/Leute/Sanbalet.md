---
type: character
is-npc: true
dg_campaign: saltmarsh
status: lebend
char-age: "?"
groups:
job-title:
tags:
  - Saltmarsh
  - Geistervilla
---

>[!INFO] Beschreibung
>- ![[default_portrait.png|300]]
>- **Alter:** `= this.char-age`
>- **Status**: `= this.status`
>- **Gruppierung**: `= this.groups`
>- **Beschreibung:** 
>- Es ist bis jetzt nichts über die Person bekannt, aber wir wissen, dass sie im Untergeschoss der [[Verlassene Villa|Geistervilla]] einen eigenen, abgeschlossenen Raum besass. Und, dass diese Person Eigentümer eines [[Erotisches Buch|Schmuddelbuches]] ist...war.
>- So wie es aussieht, befehligt Sanbalet eine Gruppe von Personen, die im Untergeschoss ihre Basis eingerichtet haben. 
 
 >[!NOTE] Hintergrund
 > Keine Informationen vorhanden

---

>[!TIP] Erscheint in
 >```dataview
TABLE WITHOUT ID file.link AS "Session", session-title AS "Title", date
FROM -"_resources/page_templates" AND [[#]]
WHERE type = "page-session"
SORT session-num asc