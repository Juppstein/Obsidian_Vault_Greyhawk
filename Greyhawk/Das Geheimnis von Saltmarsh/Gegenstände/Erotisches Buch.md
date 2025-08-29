---
type: character
is-item: true
is-magic: false
is_ownedby: Spieler
is-questitem: false
dg_campaign: saltmarsh
tags:
  - Buch
---

>[!INFO] Beschreibung
>- ![[Erotisches_Buch.jpg|300]]
>- **Magisch:** `= this.is-magic`
>- **Eigentümer**: `= this.is_ownedby`
>- **Questgegenstand**: `= this.is-questitem`
>- **Beschreibung:** Buch mit....Bildern. Aber man liest das ja nur wegen den guten Rechercheartikeln....
 
 >[!NOTE] Hintergrund
 > Gefunden im Untergeschoss der verlassenen Villa in einem abgeschlossenen Raum, der von einer Person namens [[Sanbalet]] bewont wird.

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