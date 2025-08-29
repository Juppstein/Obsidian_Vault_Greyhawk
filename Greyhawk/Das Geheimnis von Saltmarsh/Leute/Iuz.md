---
type: character
is-npc: true
dg_campaign: saltmarsh
status: Gottheit
char-age:
groups:
  - Iuz
job-title: Herrscher
---

>[!INFO] Beschreibung
>- ![[Symbol_Iuz.gif]]
>- **Status**: `= this.status`
>- **Gruppierung**: `= this.groups`
> - **Beschreibung:** Herrscher über die Lande von Iuz, Halbgott
 
 >[!NOTE] Hintergrund
 > Iuz ist der Halbgott des Betrugs, des Bösen, der Unterdrückung, des Schmerzes und der Schlechtigkeit. Iuz wird unter anderem auch "der Alte" und "der Alte Böse" genannt. Er herrscht über einen großen Teil der Flanaess, der als das Reich von Iuz bekannt ist. Sein Symbol ist ein grinsender menschlicher Schädel, oder ein menschlicher Schädel mit blutroten Augen.

>[!TIP] Erscheint in
 >```dataview
TABLE WITHOUT ID file.link AS "Session", session-title AS "Title", date
FROM -"_resources/page_templates" AND [[#]]
WHERE type = "page-session"
SORT session-num asc