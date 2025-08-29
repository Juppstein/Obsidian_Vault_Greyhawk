---
type: character
is-npc: true
dg_campaign: saltmarsh
status: lebend
char-age:
groups:
  - Dämonen
job-title:
---

>[!INFO] Beschreibung
>- ![[Vroc.png|300]]
>- **Status**: `= this.status`
>- **Gruppierung**: `= this.groups`
>- **Beschreibung:** Vrock sind Dämonen und dienen als Elite-Kampftruppen im Blutkrieg. Ein Vrock sieht aus wie eine Kreuzung zwischen einem großen Menschen und einem Geier, mit starken, sehnigen Gliedmaßen, die mit feinen grauen Federn bedeckt sind; langen Hälsen und Geierköpfen; und groseen Krallen und einem Schnabel.
 
 >[!NOTE] Hintergrund
 > {CONTENT}

>[!TIP] Erscheint in
 >```dataview
TABLE WITHOUT ID file.link AS "Session", session-title AS "Title", date
FROM -"_resources/page_templates" AND [[#]]
WHERE type = "page-session"
SORT session-num asc