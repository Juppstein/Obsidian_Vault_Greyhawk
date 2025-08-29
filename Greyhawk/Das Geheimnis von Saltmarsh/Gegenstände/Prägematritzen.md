---
type: item
is-item: true
is-magic: false
is_ownedby: Spieler
is-questitem: true
dg_campaign: saltmarsh
tags:
  - Währung
---

>[!INFO] Beschreibung
>- ![[Coin_Die_Stamp.png|300]]
>- **Magisch:** `= this.is-magic`
>- **Eigentümer**: `= this.is_ownedby`
>- **Questgegenstand**: `= this.is-questitem`
>- **Beschreibung:** Prägematritzen für einen Keolandischen [[Allgemeines in Greyhawk#Währungen|Adler]]
 
 >[!NOTE] Hintergrund
 > {CONTENT}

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