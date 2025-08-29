---
type: character
is-npc: true
dg_campaign: saltmarsh
status: Gottheit
char-age:
groups:
  - Fenmarel
job-title:
---

>[!INFO] Beschreibung
>- ![[Fenmarel.png|300]]
>- **Status**: `= this.status`
>- **Gruppierung**: `= this.groups`
>- **Beschreibung:** Fenmarel Mestarine ist der Elfengott der Ausgestoßenen und der Isolation.
 
 >[!NOTE] Hintergrund
 > Fenmarel Mestarine ist eine ewig ernste und mürrische Gottheit, und damit das perfekte Gegengewicht zu Erevan Ilesere. Fenmarel hat absolut kein Interesse an anderen Pantheons oder anderen Völkern als den Elfen und wenn er doch einmal das Wort an sie richten muss, ist er bitter und zynisch.

>[!TIP] Erscheint in
 >```dataview
TABLE WITHOUT ID file.link AS "Session", session-title AS "Title", date
FROM -"_resources/page_templates" AND [[#]]
WHERE type = "page-session"
SORT session-num asc