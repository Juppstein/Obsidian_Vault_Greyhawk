---
type: character
is-item: true
is-magic: false
is_ownedby: Spieler
is-questitem: false
dg_campaign:
tags:
  - Waffe
---

>[!INFO] Beschreibung
>- ![[Poison_Dagger.png|300]]
>- **Magisch:** `= this.is-magic`
>- **Eigentümer**: `= this.is_ownedby`
>- **Questgegenstand**: `= this.is-questitem`
>- **Beschreibung:**  Ein Dolch mit einem Mechanismus, der es auf Knopfdruck erlaubt, Gift auf der Scheide anzubringen. 
 
 >[!NOTE] Hintergrund
 > Gefunden in [[Verlassene Villa]]

---

>[!NOTE] Verbundene Quest oder Personen
> Waffe war ursprünglich im Besitz von [[Ned Shakeshaft]]

---

>[!TIP] Erscheint in
 >```dataview
TABLE WITHOUT ID file.link AS "Session", session-title AS "Title", date
FROM -"_resources/page_templates" AND [[#]]
WHERE type = "page-session"
SORT session-num asc