---
hruid: org_dwengo_gripit_linkage_gripper_mechanica
version: 1
language: nl
title: "De parallellogram-grijper"
description: "Hoe werkt de mechanica van de parallellogram-grijper?"
keywords: ["fiche", "gripit", "parallellogram-grijper", "mechanica", "grijper"]
educational_goals: [
    {source: Source, id: id}
]
copyright: dwengo
licence: dwengo
content_type: text/markdown
available: true
target_ages: [14, 15, 16, 17, 18]
difficulty: 1
estimated_time: 45
skos_concepts: [
    'http://ilearn.ilabt.imec.be/vocab/curr1/s-computers-en-systemen'
]
teacher_exclusive: false
---

# De parallellogram-grijper

## Hoe werkt de parallellogram-grijper?

### De parallellogram-grijper

De parallellogram-grijper gebruikt een eenvoudig parallellogrammechanisme om de draaiende beweging van de motor om te zetten in een beweging van de vingers. Wanneer de motor draait, beweegt de koppeling de vingers naar elkaar toe of van elkaar weg. Door de vorm van het parallellogram blijven de vingers tijdens die beweging evenwijdig, zodat de grijper een voorwerp recht en stevig kan vastnemen.

![Render van de parallellogram-grijper](img/linkage_gripper3_scaled_for_web.png "Parallellogram-grijper")

### Onderdelen

Hieronder zie je de onderdelen die nodig zijn om één vinger te bouwen. Je kiest zelf of je grijper 2 vingers (180° uit elkaar) of 3 vingers (120° uit elkaar) krijgt. Bouw elke vinger op dezelfde manier (stap 1 tot 3); de connectieplaat heb je maar één keer nodig. De schroefdraadinzetstukken zitten al in de geprinte onderdelen. De kleuren op de afbeeldingen zijn dezelfde als die van de geprinte onderdelen in de kit.

| Onderdeel | Aantal | Stap | Afbeelding |
|---|---:|---:|---|
| Halberd-connectieplaat | 1 | 1 | ![Render van Halberd-connectieplaat](img/connectieplaat.png) |
| Vingerbasis | 1 | 1 | ![Render van vingerbasis](img/vingerbasis.png) |
| MG90s-servo | 1 | 1 | ![Render van MG90s-servo](img/servo_mg90s.png) |
| M3 x 6-inbusbout | 4 | 1 | ![Render van M3 x 6-inbusbout](img/m3x6_inbusbout.png) |
| M2 x 6-inbusbout | 2 | 1 | ![Render van M2 x 6-inbusbout](img/m2x6_inbusbout.png) |
| M2,5 x 6-inbusbout | 1 | 1 | ![Render van M2,5 x 6-inbusbout](img/m2_5x6_inbusbout.png) |
| Tandwiel (d10, Z1, m10) | 1 | 1 | ![Render van tandwiel (d10, Z1, m10)](img/tandwiel_d10.png) |
| Stang met tandwiel | 1 | 2 | ![Render van stang met tandwiel](img/stang_met_tandwiel.png) |
| Stang zonder tandwiel | 1 | 2 | ![Render van stang zonder tandwiel](img/stang_zonder_tandwiel.png) |
| Stang voor de vingerverbinding | 1 | 2 | ![Render van stang voor de vingerverbinding](img/stang_vingerverbinding.png) |
| M3-borgmoer | 4 | 2 | ![Render van M3-borgmoer](img/m3_borgmoer.png) |
| M3 x 4 x 18-pasbout | 4 | 2 | ![Render van M3 x 4 x 18-pasbout](img/m3x4x18_pasbout.png) |
| Vingertop-zwaluwstaartverbinding | 1 | 3 | ![Render van vingertop-zwaluwstaartverbinding](img/zwaluwstaartverbinding.png) |
| Vingertop | 1 | 3 | ![Render van vingertop](img/vingertop.png) |
| Sensormodule (optioneel) | 1 | 3 | ![Render van sensormodule (optioneel)](img/sensormodule.png) |
| M5 x 8-inbusbout | 1 | 3 | ![Render van M5 x 8-inbusbout](img/m5x8_inbusbout.png) |

### Interactieve 3D-bouwinstructie

Klik stap voor stap door de montage, net zoals in een LEGO-bouwboekje. In elke stap zie je welke onderdelen je nodig hebt en waar ze komen. Je kunt het model draaien, inzoomen en de onderdelen die al gemonteerd zijn in 3D bekijken.

[Open de 3D-bouwinstructie](https://dwengo.org/static/assembly_viewer/#linkage/1)

<iframe src="https://dwengo.org/static/assembly_viewer/#linkage/1" title="Interactieve 3D-bouwinstructie" width="100%" height="650" style="border: 1px solid #dee2e6; max-width: 100%;" loading="lazy" allowfullscreen></iframe>

### Ontwerpbestanden

Download hieronder de nieuwste 3D-printbestanden (Kit v1.1). Print met STL of 3MF; gebruik STEP of SolidWorks als je het ontwerp wilt aanpassen. Alle bestanden samen vind je als zip-bestand in de fiche *Bouw je eigen grijper*.

- Halberd-connectieplaat: [STL](./final_designs/bayonet_screw_connector_with_set_screw_gripper_connection.stl) | [STEP](./final_designs/bayonet_screw_connector_with_set_screw_gripper_connection.STEP) | [SolidWorks](./final_designs/bayonet_screw_connector_with_set_screw_gripper_connection.SLDPRT)
- Vingerbasis: [STL](./final_designs/base_v5.stl) | [STEP](./final_designs/base_v5.STEP) | [3MF](./final_designs/base_v5.3mf) | [SolidWorks](./final_designs/base_v5.SLDPRT)
- Vingertop-zwaluwstaartverbinding: [STL](./final_designs/finger-v1-dovetail-connector.stl) | [STEP](./final_designs/finger-v1-dovetail-connector.STEP) | [SolidWorks](./final_designs/finger-v1-dovetail-connector.SLDPRT)
- Stang met tandwiel: [STL](./final_designs/geared_arm.stl) | [STEP](./final_designs/geared_arm.STEP) | [SolidWorks](./final_designs/geared_arm.SLDPRT)
- Stang zonder tandwiel: [STL](./final_designs/non_geared_link.stl) | [STEP](./final_designs/non_geared_link.STEP) | [SolidWorks](./final_designs/non_geared_link.SLDPRT)
- Stang voor de vingerverbinding: [STL](./final_designs/finger_link_v3.stl) | [STEP](./final_designs/finger_link_v3.STEP) | [3MF](./final_designs/finger_link_v3.3mf) | [SolidWorks](./final_designs/finger_link_v3.SLDPRT)
- Tandwiel (d10, Z1, m10): [STL](./final_designs/spur_gear_large_d10_m1_z10.stl) | [STEP](./final_designs/spur_gear_large_d10_m1_z10.STEP) | [SolidWorks](./final_designs/spur_gear_large_d10_m1_z10.SLDPRT)
- Vingertop: [STL](./final_designs/finger_extension_v3.stl) | [STEP](./final_designs/finger_extension_v3.STEP) | [SolidWorks](./final_designs/finger_extension_v3.SLDPRT)
- Sensorbehuizing v4 (PLA): [STL](./final_designs/sensor_sleeve_v4.stl) | [STEP](./final_designs/sensor_sleeve_v4.STEP) | [SolidWorks](./final_designs/sensor_sleeve_v4.SLDPRT)
- TPU-kapje voor de sensorbehuizing (TPU): [STL](./final_designs/sensor_sleeve_v4_tpu_cover.stl) | [STEP](./final_designs/sensor_sleeve_v4_tpu_cover.STEP)

### Stap 1: Monteer de basis van de vinger

In deze eerste stap monteer je de basis van de vinger. Hiervoor heb je de volgende onderdelen nodig:

- De Halberd-connectieplaat
- De vingerbasis
- De MG90s-servo
- 4 M3 x 6-inbusbouten
- 2 M2 x 6-inbusbouten
- 1 M2,5 x 6-inbusbout
- Tandwiel (d10, Z1, m10)

Gebruik de vier M3 x 6-inbusbouten om de vingerbasis aan de Halberd-connectieplaat te bevestigen. Bevestig de MG90s-servo met de twee M2 x 6-inbusbouten.

Bevestig vervolgens het tandwiel aan de servo met de M2,5 x 6-inbusbout. De eerste keer dat je het tandwiel op de servo schroeft, kan dat vrij stroef gaan. Een 3D-printer kan de fijne vorm van de servohoorn niet volledig afdrukken. Daarom wordt de vorm van de servohoorn bij de eerste montage vast in het tandwiel gedrukt. Je kunt eventueel een M2,5-rondel gebruiken om de druk op het tandwiel beter te verdelen bij het vastschroeven.

[Bekijk deze stap in de interactieve 3D-bouwinstructie](https://dwengo.org/static/assembly_viewer/#linkage/1)

[Bekijk de montage van de basis van de vinger op YouTube](https://www.youtube.com/watch?v=CiEqf8ez72c)

### Stap 2: Monteer de koppeling

Monteer de koppeling zoals getoond in de video. Hiervoor heb je de volgende onderdelen nodig:

- De stang met tandwiel
- De stang zonder tandwiel
- De stang voor de vingerverbinding
- 4 M3-borgmoeren
- 4 M3 x 4 x 18-pasbouten

[Bekijk deze stap in de interactieve 3D-bouwinstructie](https://dwengo.org/static/assembly_viewer/#linkage/5)

[Bekijk de montage van de koppeling op YouTube](https://www.youtube.com/watch?v=A24OUgLWUS8)

### Stap 3: Monteer de vingertop

Bevestig de vingertop aan de vinger zoals getoond in de video. Hiervoor heb je de volgende onderdelen nodig:

- De vingertop-zwaluwstaartverbinding
- De vingertop
- De sensormodule (optioneel): sensorprint in de PLA-sensorbehuizing v4 met het TPU-kapje over de druksensor (zie de fiche over de vingertopsensormodule)
- Een M5 x 8-inbusbout

[Bekijk deze stap in de interactieve 3D-bouwinstructie](https://dwengo.org/static/assembly_viewer/#linkage/8)

[Bekijk de montage van de vingertop op YouTube](https://www.youtube.com/watch?v=uiA6OOejIwo)

### Werking

De MG90s-servo draait het tandwiel. Via de vingerbasis wordt deze draaiende beweging doorgegeven aan de koppelingen van het parallellogram. Daardoor bewegen de vingers gelijktijdig naar binnen om een voorwerp vast te nemen, of naar buiten om het weer los te laten. De koppelingen zorgen ervoor dat de vingers tijdens het openen en sluiten evenwijdig blijven.