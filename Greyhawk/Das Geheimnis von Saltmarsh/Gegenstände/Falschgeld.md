---
type: item
is-item: true
is-magic: false
is_ownedby: Spieler
is-questitem: true
dg_campaign: saltmarsh
tags:
  - Geld
---

>[!INFO] Beschreibung
>- ![[Coins.png|300]]
>- **Magisch:** `= this.is-magic`
>- **Eigentümer**: `= this.is_ownedby`
>- **Questgegenstand**: `= this.is-questitem`
>- **Beschreibung:** 200 falsche Keoland [[Allgemeines in Greyhawk#Währungen|Adler]]
 
 >[!NOTE] Hintergrund
 > 

---

>[!NOTE] Verbundene Quest oder Personen
> {CONTENT}

---

>[!TIP] Erscheint in
 >```dataview
TABLE WITHOUT ID file.link AS "Session", session-title AS "Title", date
FROM -"_resources/page_templates" AND [[#]]
WHERE type = "page-session"
SORT session-num asc