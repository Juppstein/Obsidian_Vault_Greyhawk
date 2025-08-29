---
type: item
is-item: true
is-magic: true
is_ownedby: Spieler
is-questitem: false
dg_campaign: saltmarsh
tags:
  - Beutel
---

>[!INFO] Beschreibung
>- ![[Ablassbeutel.png|300]]
>- **Magisch:** `= this.is-magic`
>- **Eigentümer**: `= this.is_ownedby`
>- **Questgegenstand**: `= this.is-questitem`
>- **Beschreibung:** Beutel mit übernatürlicher Kapazität, jedoch werden 10% des zugefügten Goldes automatisch an die Kirche von Heironeous gesendet. Gegenstände sind davon nicht beroffen.
 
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