---
type: page-location
dg_campaign: saltmarsh
location-title: Saltmarsh Stadtkarte
tags:
  - Saltmarsh
  - Location
  - Keoland
---

# `= this.location-title`


## Beschreibung

Saltmarsh ist ein kleines, respektables Fischerdorf in der Grafschaft Salinmoor, im südlichsten Teil von [[Keoland]], bekannt bei Abenteurern, obwohl es normalerweise eine verschlafene kleine Stadt ist.

Während der Kaiserzeit von [[Keoland]] (ca. 286 CY-488 CY) war die Expansion des Königreichs durch Eroberungen im Norden gekennzeichnet, die dem Königreich beträchtlichen Reichtum brachten. Seine südlichen Küstenabschnitte, insbesondere diejenigen, die vom Rest Keolands durch den Dreadwood getrennt sind, sah von diesem Wachstum nur sehr wenig. 

Ein katastrophaler Versuch von King Tavish III, die Länder im Süden zu erobern, endete in 453 CY mit seinem Tod,  und sein Nachfolger,  Tavish IV, beschloss seine Truppen aus den Grenzgebieten abzuziehen.

## Karten


```leaflet  
id: Saltmarsh_Stadtkarte ### Must be unique with no spaces  
image: [[saltmarsh_unnumbered.jpg]] ### Link to the map image file. Do not add a ! in front of the image  
bounds: [[0,0], [3574, 4546]] ### Size of the map in px Height_y, Width_x. Ignore 0,0  
height: 850px ### Size of the leaflet embed in px on your screen  
width: 95% ### Size of the leaflet embed in your note  
lat: 1787 ### To center the map, make this half of the map height.  
long: 2273 ### To center the map, make this half of the map width.  
minZoom: -2.5 ### Controls how far away from the map you can zoom out. Hover over the target icon to see the current level.  
maxZoom: 1 ### Controls how far towards the map you can zoom in. Hover over the target icon to see the current level.  
defaultZoom: -1 ### Sets the default zoom level when the map loads. Hover over the target icon to see the current level.  
zoomDelta: 0.5 ### Adjust how much the zoom changes when you zoom in or out.  
unit: mi ### The value displayed when measuring so you know what type of unit is being measure.  
scale: 0.09328358208955223 ### Real units/px (resolution) of your map  
recenter: false  
darkmode: false ### markermarker: default,2587.3416917297072,1201.564620185205,Gefängniss und Stadtwache,Gefängniss und Stadtwache,,

```


1 Stadttor
2 Kaserne / Gefängnis / Anschlagbrett für Aufträge
3 Taverne zur Strohziege, gut besucht, rustikal
4 Haus von Eliander Feuernborn, Kommandant Stadtwache
5 Haus von Zwergen?
6 Turm Keledek der Unerwähnte
7 Handelshaus
8 Taverne Das Leere Netz, rege besucht, vorwiegend Seeleute, Creb Shenker
9 Grüner Markt
10 Brücke, älter als Saltmarsh
11 Kesters Lederwarenladen
12 Hoolblickturm, HQ Stadtwache,
13 Taverne zur reissenden Leine, working class, gutbürgerlich, Zimmer, Hanna Rist
14 Rathaus
15 Markt
16 Anwesen Gelen Erstwasser, Reeder, Fischer
17 Schmiede zum Zwergenamboss
18 Fischverarbeitung
19 Anwesen von Eda Oveland, Ratsmitglied
20 Anwesen der Solmos
21 Gildenhaus der Seefahrer
22 Ingo der Viehtreiber (x)
23 Gildenhaus der Zimmerleute (Kila Kanklesten, Gnomin, Gildenfrau, ev. Arbeit )
24 Krebsfischerbucht
25 Weg Richtung Seaton und Minen (von Zwergen betrieben)
X) Haus ohne Nummer, aber mit Dachboden, gehört Eufenia Waterbeaver
26 Tempel von Prokan, Priester, ehemaliger Seemann (?) mit Holzbein, Vellgar Laugenhand.
27 Friedhof, Friedofswärter ist Krag, ein Halbork
28 Winstons Gemischtwarenladen, Halbling, ev. Arbeit und gute Waren
29 Obad-Hai‘s Hain

---
#### NPCs
```dataview
TABLE WITHOUT ID file.link AS "Character Name", upper(status) AS "Current Status", job-title AS "Role", groups AS "Affiliations"
FROM outgoing([[]])
WHERE type = "character" & is-npc
```

>[!TIP] Erscheint in
 >```dataview
TABLE WITHOUT ID file.link AS "Session", session-title AS "Title", date
FROM -"_resources/page_templates" AND [[#]]
WHERE type = "page-session"
SORT session-num asc


