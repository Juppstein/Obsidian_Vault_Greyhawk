---
type: page-session
dg_campaign: saltmarsh
date: 9 Flocktime 578
session-title: Exkursion zur Versunkenen Grotte, Teil 1
location:
tags:
  - Saltmarsh
  - Session
---
**`= this.date`**

# **`= this.session-title`**

## Zusammenfassung

- Ankunft in Saltmarsh
- Auskundschaften des Gebietes um [[M1.png|M1]]
- Inspektion der Minen in [[M1A.PNG|M1A]]
- Erkunden der Klippen und der Grotte bei [[M1B.PNG|M1B]]
- Untersuchen der Hütte bei [[M1C.PNG|M1C]]
- Entdeckung des Schiffswracks bei [[M1C.PNG|M1C]]

## Details

[[Conan]], [[Firion]], [[Juppsen]] und [[Runa]] erreichten endlich das Stadttor zu [[Saltmarsh]], das Abenteuer konnte beginnen.

---

Wir fanden nach kurzer Suche denn auch das Anschlagsbrett ([[Quest- und Aufgabenliste]]) beim Hauptposten der Stadtwache, das gleichzeitig als Gefängnis diente.

Zuerst wollten wir uns dem Problem der Stadtwache mit den Goblins kümmern, aber die Welt war nicht bereit für diese Exkursion, also änderten wir den Plan und folgten der Karte der alten Frau [[Eufenia Wasserbieber]] um den Schatz in der Grotte an der Klippe zu finden.


![[session_1_maps.png]]

• **M1-A** Inspektion der Höhle ergibt, dass dort Silber abgebaut wurde, das Vorkommen  scheint immer noch ergiebig.

• **M1-B** Die Klippen sind 18 Meter hoch. Bei Flut steigt das Wasser 6 Meter an, die Oberkante der Grotte ist also 3 Meter unter Wasser, sie ist also nur bei Ebbe zu Fuss erreichbar

- Der feuchte Sandboden senkt Bewegungrate auf 1/3 
- Grotte ist am Eingang 3 Meter hoch, verengt sich danach aber schnell auf 1 Meter Höhe 
- Einige Meter tiefer scheint der Gang um einiges breiter zu werden 
- Es ist sehr unklar, wie die Tiden zeitlich ablaufen und wann die Höhle wieder unzugäglich wird. Sollten wohl in Saltmarsh die Bevölkerung befragen.

• **M1-C** Einzeln stehende Hütte, gehobener Standard, einstöckig. Im Innern gut ausgestattet und für eine Person ausgerichtet. Geist einer Frau bewegt sich im Umkreis der Hütte, gemäss einem dort gefundenen Buch wartete der Geist vergeblich auf einen nicht mehr von See zurückgekehrten Geliebten/Verlobten. Laut LETZTER STANDORT!

• **M1-D** Es scheint sich tatsächlich um ein auf ein Riff gelaufenes Schiffswrack zu handeln.


---

#### NPCs
```dataview
TABLE WITHOUT ID file.link AS "Character Name", upper(status) AS "Current Status", job-title AS "Role", groups AS "Affiliations"
FROM outgoing([[]])
WHERE type = "character" & is-npc
```