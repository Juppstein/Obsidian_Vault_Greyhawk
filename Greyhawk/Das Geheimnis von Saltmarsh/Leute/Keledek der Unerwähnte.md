---
type: character
is-npc: true
dg_campaign: saltmarsh
status: lebend
char-age: mittel
groups:
  - Ket
job-title: Magier
---

>[!INFO] Beschreibung
>- ![[Keledek.png|300]]
>- **Alter:** `= this.char-age`
>- **Status**: `= this.status`
>- **Gruppierung**: `= this.groups`
> - **Beschreibung:** 
> - Keledeks hat dunkle Haut und leuchtend rote Gewänder, er trägt immer einen Turban - Mit seiner Größe von fast 7 Fuss ist er eine unverwechselbare Figur in der Stadt. Keledek stammt aus Ket, einem fernen Land. Er wohnt am Westende von Saltmarsh in einem Turm.
> - Das Königreich Ket wird von den Einheimischen mit Misstrauen betrachtet. In der Stadt geht das Gerücht um, dass Keledek, wenn man seinen Namen laut ausspricht, für kurze Zeit ein Gespräch belauschen kann.


 
 >[!NOTE] Hintergrund
 > - Keledek scheint immer auf der Suche nach neuem Wissen zu sein
 > - Nach dem Tod von [[Magastos]], seinem Lehrling, hat er sich [[Juppsen]] als Nachfolger ausgesucht.
 > - Keledek scheint insgeheim ein Faible für Nekromantie zu haben
 > - Er hat einen Vertrauten Imp, der ihm stets unsichtbar folgt. 
 > 

>[!TIP] Appearances
 >```dataview
TABLE WITHOUT ID file.link AS "Session", session-title AS "Title", date
FROM -"_resources/page_templates" AND [[#]]
WHERE type = "page-session"
SORT session-num asc