---
type: character
is-item: true
is-magic: false
is_ownedby:
is-questitem: false
dg_campaign:
tags:
---

>[!INFO] Beschreibung
>- ![[default_portrait.png|300]]
>- **Magisch:** `= this.is-magic`
>- **Eigentümer**: `= this.is_ownedby`
>- **Questgegenstand**: `= this.is-questitem`
>- **Beschreibung:** {CONTENT}
 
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