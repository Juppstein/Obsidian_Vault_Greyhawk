---
type: character
is-item: true
is-magic: true
is_ownedby: Spieler
is-questitem: false
dg_campaign: saltmarsh
tags:
---

>[!INFO] Beschreibung
>- ![[Scroll_Tube.png|300]]
>- **Magisch:** `= this.is-magic`
>- **Eigentümer**: `= this.is_ownedby`
>- **Questgegenstand**: `= this.is-questitem`
>- **Beschreibung:** Erhalten von [[Keledek der Unerwähnte]]
 
 >[!NOTE] Hintergrund
 > Wurde [[Juppsen]] ausgehändigt, nachdem ihm das unsichtbare Flattertier von Keledek in den Hals gepiekst hat. 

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