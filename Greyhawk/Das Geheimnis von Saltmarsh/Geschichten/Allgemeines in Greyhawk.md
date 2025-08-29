---
type: page-story
dg_campaign: saltmarsh
story-title: Allgemeines in der Welt
tags:
  - Greyhawk
  - Allgemeines
---

# `= this.story-title`

-

#### Währungen

| Währung:<br> |       |                        |
| ------------ | ----- | ---------------------- |
| Platin       | Greif | 5 Gold                 |
| Gold         | Löwe  | 2 Elektrum - 10 Silber |
| Elektrum     | Adler | 5 Silber               |
| Silber       | Falke | 10 Kupfer              |
| Kupfer       | Spatz |                        |
#### Jahreszeiten

| Month                                                                               | Common                                                                          | Elven       | Nomads   | Season                                                                           |
| ----------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- | ----------- | -------- | -------------------------------------------------------------------------------- |
| [Needfest (Midwinter)](https://greyhawkonline.com/greyhawkwiki/Needfest "Needfest") |                                                                                 |             |          |                                                                                  |
| 1                                                                                   | [Fireseek](https://greyhawkonline.com/greyhawkwiki/Fireseek "Fireseek")         | Diamondice  | Tiger    | [Winter](https://greyhawkonline.com/greyhawkwiki/Winter "Winter")                |
| 2                                                                                   | [Readying](https://greyhawkonline.com/greyhawkwiki/Readying "Readying")         | Yellowillow | Bear     | [Spring](https://greyhawkonline.com/greyhawkwiki/Spring "Spring")                |
| 3                                                                                   | [Coldeven](https://greyhawkonline.com/greyhawkwiki/Coldeven "Coldeven")         | Snowflowers | Lion     | [Spring](https://greyhawkonline.com/greyhawkwiki/Spring "Spring")                |
| [Growfest](https://greyhawkonline.com/greyhawkwiki/Growfest "Growfest")             |                                                                                 |             |          |                                                                                  |
| 4                                                                                   | [Planting](https://greyhawkonline.com/greyhawkwiki/Planting "Planting")         | Blossoms    | Frog     | [Low summer](https://greyhawkonline.com/greyhawkwiki/Low_summer "Low summer")    |
| 5                                                                                   | [Flocktime](https://greyhawkonline.com/greyhawkwiki/Flocktime "Flocktime")      | Violets     | Turtle   | [Low summer](https://greyhawkonline.com/greyhawkwiki/Low_summer "Low summer")    |
| 6                                                                                   | [Wealsun](https://greyhawkonline.com/greyhawkwiki/Wealsun "Wealsun")            | Berrytime   | Fox      | [Low summer](https://greyhawkonline.com/greyhawkwiki/Low_summer "Low summer")    |
| [Richfest (Midsummer)](https://greyhawkonline.com/greyhawkwiki/Richfest "Richfest") |                                                                                 |             |          |                                                                                  |
| 7                                                                                   | [Reaping](https://greyhawkonline.com/greyhawkwiki/Reaping "Reaping")            | Goldfields  | Snake    | [High summer](https://greyhawkonline.com/greyhawkwiki/High_summer "High summer") |
| 8                                                                                   | [Goodmonth](https://greyhawkonline.com/greyhawkwiki/Goodmonth "Goodmonth")      | Sunflowers  | Boar     | [High summer](https://greyhawkonline.com/greyhawkwiki/High_summer "High summer") |
| 9                                                                                   | [Harvester](https://greyhawkonline.com/greyhawkwiki/Harvester "Harvester")      | Fruitfall   | Squirrel | [High summer](https://greyhawkonline.com/greyhawkwiki/High_summer "High summer") |
| [Brewfest](https://greyhawkonline.com/greyhawkwiki/Brewfest "Brewfest")             |                                                                                 |             |          |                                                                                  |
| 10                                                                                  | [Patchwall](https://greyhawkonline.com/greyhawkwiki/Patchwall "Patchwall")      | Brightleaf  | Hare     | [Autumn](https://greyhawkonline.com/greyhawkwiki/Autumn "Autumn")                |
| 11                                                                                  | [Ready'reat](https://greyhawkonline.com/greyhawkwiki/Ready%27reat "Ready'reat") | Tinklingice | Hawk     | [Autumn](https://greyhawkonline.com/greyhawkwiki/Autumn "Autumn")                |
| 12                                                                                  | [Sunsebb](https://greyhawkonline.com/greyhawkwiki/Sunsebb "Sunsebb")            | Lacysnows   | Wolf     | [Winter](https://greyhawkonline.com/greyhawkwiki/Winter "Winter")                |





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
