---
type: page-session
dg_campaign: saltmarsh
date: 3 Freeday 578
session-title: Der Alte Wachturm
location:
tags:
  - Saltmarsh
  - Session
---
**`= this.date`**

# `= this.session-title`

## Wichtige Momente

- Angriff auf den alten Wachturm
- Befreiung der entführten Stadtwachen

## Details

**3 Freeday, 15. Flocktime 578**
 
 # Auf dem Weg zum Turm 

Nach kurzem Wandern schlugen wir ein Lager auf und bereiteten uns auf den Abend vor.
Die Trulla sorgte für Abendessen in Form eines Rehkitzes. Beim Gespräch kam heraus,
dass [[Loragella]] die Tochter einer Waldelfin aus dem Dreadwook und eines Hochelfen-Magiers
ist. Ihre Stimme und die Narben verdankt sie einem misslungenen Experimentes, bei dem
auch ihr Vater ums Leben kann, welcher sich auf Elementar und Nekromantiemagie
spezialisiert hatte. Sie zog sich danach in den Dreadwood zurück.

**16 Flocktime, 3. Starday 578**

Wir beschlossen, zusammen den alten Turm bei Nacht anzugreifen. [[Loragella]] versteckte
sich auf einem Baum und deckte den Weg ab. 

![[session_3_maps.png]]

Ich konnte einen erfolgreichen Schlaf auf die Goblins im Innenhof wirken, was uns den Einstieg erheblich vereinfachte. Wir arbeiteten uns auf den oberen Stock und konnten nach hartem Kampf den Anführer Grimrock überwältigen. 

Nach kurzen Durchsuchen fanden wir dann einen Zugang zum Verlies unter dem Turm wo wir auch tatsächlich dann die 4 vermissten Stadtwachen. Wir bauten mehrere Tragen und als wir uns auf den Weg zurück nach Saltmarsh liefen wir in einen Hinterhalt des Goblinschamanen Gurlok, den wir aber niederschlagen konnten.

---

#### NPCs
```dataview
TABLE WITHOUT ID file.link AS "Character Name", upper(status) AS "Current Status", job-title AS "Role", groups AS "Affiliations"
FROM outgoing([[]])
WHERE type = "character" & is-npc
```