---
type: character
is-npc: true
dg_campaign: saltmarsh
status: lebend
char-age: 70+
groups:
  - "[[Haus Secunforth]]"
job-title: Rentner
---

>[!INFO] Description
>- ![[Eufenia_Waterbeaver.png|300]] 
>- **Alter:** `= this.char-age`
>- **Status**: `= this.status`
>- **Gruppierung**: `= this.groups`
> - **Description:** {CONTENT}
 
 >[!NOTE] Background
 > Eufenia's Familie war in den Diensten des Hauses Seconforth. Sie zog mit ihrem Mann vor vielen Jahren nach Saltmarsh, da dieser auf der Suche nach einem "Schatz" war. Diese Suche hat er bis zu seinem Tod vor ein paar Jahren nie aufgegeben.
 > Sie gab uns die eine Hälfte eines Medallions, mit dem wir ihren Mann identifizieren können, falls wir seinen Körper finden würden. 
 > 
 

>[!TIP] Appearances
 >```dataview
TABLE WITHOUT ID file.link AS "Session", session-title AS "Title", date
FROM -"_resources/page_templates" AND [[#]]
WHERE type = "page-session"
SORT session-num asc