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

<div class="dwengo_content fiche">
    <h1 class="title">De parallellogram-grijper</h1>
    <h2 class="subtitle">Hoe werkt de parallellogram-grijper?</h2>
    <div class="items">
        <div class="info_item item">
            <h3 class="info_item_title">De parallellogram-grijper</h3>
            <p class="info_item_content">
                De parallellogram-grijper gebruikt een eenvoudig parallellogrammechanisme om de draaiende beweging van de motor om te zetten in een beweging van de vingers. Wanneer de motor draait, beweegt de koppeling de vingers naar elkaar toe of van elkaar weg. Door de vorm van het parallellogram blijven de vingers tijdens die beweging evenwijdig, zodat de grijper een voorwerp recht en stevig kan vastnemen.
            </p>
            <img src="img/linkage_gripper3_scaled_for_web.png" alt="Render van de parallellogram-grijper" title="Parallellogram-grijper"></img>
        </div>
        <div class="info_item item">
            <h3 class="info_item_title">Onderdelen</h3>
            <div class="dwengo_content table_container">
            Hieronder zie je de onderdelen die nodig zijn om één vinger te bouwen. Je kiest zelf of je grijper 2 vingers (180° uit elkaar) of 3 vingers (120° uit elkaar) krijgt. Bouw elke vinger op dezelfde manier (stap 1 tot 3); de connectieplaat heb je maar één keer nodig. De schroefdraadinzetstukken zitten al in de geprinte onderdelen. De kleuren op de afbeeldingen zijn dezelfde als die van de geprinte onderdelen in de kit.
                <table>
                    <tr>
                        <th>Onderdeel</th>
                        <th>Aantal</th>
                        <th>Stap</th>
                        <th>Afbeelding</th>
                    </tr>
                    <tr><td>Halberd-connectieplaat</td><td>1</td><td>1</td><td><img src="img/connectieplaat.png" alt="Render van Halberd-connectieplaat" width="100"></img></td></tr>
                    <tr><td>Vingerbasis</td><td>1</td><td>1</td><td><img src="img/vingerbasis.png" alt="Render van vingerbasis" width="100"></img></td></tr>
                    <tr><td>MG90s-servo</td><td>1</td><td>1</td><td><img src="img/servo_mg90s.png" alt="Render van MG90s-servo" width="100"></img></td></tr>
                    <tr><td>M3 x 6-inbusbout</td><td>4</td><td>1</td><td><img src="img/m3x6_inbusbout.png" alt="Render van M3 x 6-inbusbout" width="100"></img></td></tr>
                    <tr><td>M2 x 6-inbusbout</td><td>2</td><td>1</td><td><img src="img/m2x6_inbusbout.png" alt="Render van M2 x 6-inbusbout" width="100"></img></td></tr>
                    <tr><td>M2,5 x 6-inbusbout</td><td>1</td><td>1</td><td><img src="img/m2_5x6_inbusbout.png" alt="Render van M2,5 x 6-inbusbout" width="100"></img></td></tr>
                    <tr><td>Tandwiel (d10, Z1, m10)</td><td>1</td><td>1</td><td><img src="img/tandwiel_d10.png" alt="Render van tandwiel (d10, Z1, m10)" width="100"></img></td></tr>
                    <tr><td>Stang met tandwiel</td><td>1</td><td>2</td><td><img src="img/stang_met_tandwiel.png" alt="Render van stang met tandwiel" width="100"></img></td></tr>
                    <tr><td>Stang zonder tandwiel</td><td>1</td><td>2</td><td><img src="img/stang_zonder_tandwiel.png" alt="Render van stang zonder tandwiel" width="100"></img></td></tr>
                    <tr><td>Stang voor de vingerverbinding</td><td>1</td><td>2</td><td><img src="img/stang_vingerverbinding.png" alt="Render van stang voor de vingerverbinding" width="100"></img></td></tr>
                    <tr><td>M3-borgmoer</td><td>4</td><td>2</td><td><img src="img/m3_borgmoer.png" alt="Render van M3-borgmoer" width="100"></img></td></tr>
                    <tr><td>M3 x 4 x 18-pasbout</td><td>4</td><td>2</td><td><img src="img/m3x4x18_pasbout.png" alt="Render van M3 x 4 x 18-pasbout" width="100"></img></td></tr>
                    <tr><td>Vingertop-zwaluwstaartverbinding</td><td>1</td><td>3</td><td><img src="img/zwaluwstaartverbinding.png" alt="Render van vingertop-zwaluwstaartverbinding" width="100"></img></td></tr>
                    <tr><td>Vingertop</td><td>1</td><td>3</td><td><img src="img/vingertop.png" alt="Render van vingertop" width="100"></img></td></tr>
                    <tr><td>Sensormodule (optioneel)</td><td>1</td><td>3</td><td><img src="img/sensormodule.png" alt="Render van sensormodule (optioneel)" width="100"></img></td></tr>
                    <tr><td>M5 x 8-inbusbout</td><td>1</td><td>3</td><td><img src="img/m5x8_inbusbout.png" alt="Render van M5 x 8-inbusbout" width="100"></img></td></tr>
                </table>
            </div>
        </div>
        <div class="info_item item">
            <h3 class="info_item_title">Interactieve 3D-bouwinstructie</h3>
            <p class="info_item_content">
                Klik stap voor stap door de montage, net zoals in een LEGO-bouwboekje. In elke stap zie je welke onderdelen je nodig hebt en waar ze komen. Je kunt het model draaien, inzoomen en de onderdelen die al gemonteerd zijn in 3D bekijken.
            </p>
            <p class="info_item_content"><a href="https://dwengo.org/assemblyviewer/#linkage/1" target="_blank" rel="noopener noreferrer">Open de 3D-bouwinstructie</a></p>
        </div>
        <div class="info_item item">
            <h3 class="info_item_title">Ontwerpbestanden</h3>
            <p class="info_item_content">
                Download hieronder de nieuwste 3D-printbestanden (Kit v1.1). Print met STL of 3MF; gebruik STEP of SolidWorks als je het ontwerp wilt aanpassen. Alle bestanden samen vind je in de <a href="PLACEHOLDER/Kit_v1.1/" target="_blank" rel="noopener noreferrer">volledige kitmap</a>.
            </p>
            <ul class="info_item_content">
                <li>Halberd-connectieplaat: <a href="PLACEHOLDER/Kit_v1.1/01_pols/STL/bayonet_screw_connector_with_set_screw_gripper_connection.stl" target="_blank" rel="noopener noreferrer">STL</a> | <a href="PLACEHOLDER/Kit_v1.1/01_pols/STEP/bayonet_screw_connector_with_set_screw_gripper_connection.STEP" target="_blank" rel="noopener noreferrer">STEP</a> | <a href="PLACEHOLDER/Kit_v1.1/01_pols/SLDPRT/bayonet_screw_connector_with_set_screw_gripper_connection.SLDPRT" target="_blank" rel="noopener noreferrer">SolidWorks</a></li>
                <li>Vingerbasis: <a href="PLACEHOLDER/Kit_v1.1/02_gedeeld/STL/base_v5.stl" target="_blank" rel="noopener noreferrer">STL</a> | <a href="PLACEHOLDER/Kit_v1.1/02_gedeeld/STEP/base_v5.STEP" target="_blank" rel="noopener noreferrer">STEP</a> | <a href="PLACEHOLDER/Kit_v1.1/02_gedeeld/3mf/base_v5.3mf" target="_blank" rel="noopener noreferrer">3MF</a> | <a href="PLACEHOLDER/Kit_v1.1/02_gedeeld/SLDPRT/base_v5.SLDPRT" target="_blank" rel="noopener noreferrer">SolidWorks</a></li>
                <li>Vingertop-zwaluwstaartverbinding: <a href="PLACEHOLDER/Kit_v1.1/02_gedeeld/STL/finger-v1-dovetail-connector.stl" target="_blank" rel="noopener noreferrer">STL</a> | <a href="PLACEHOLDER/Kit_v1.1/02_gedeeld/STEP/finger-v1-dovetail-connector.STEP" target="_blank" rel="noopener noreferrer">STEP</a> | <a href="PLACEHOLDER/Kit_v1.1/02_gedeeld/SLDPRT/finger-v1-dovetail-connector.SLDPRT" target="_blank" rel="noopener noreferrer">SolidWorks</a></li>
                <li>Stang met tandwiel: <a href="PLACEHOLDER/Kit_v1.1/03_parallellogramgrijper/STL/geared_arm.stl" target="_blank" rel="noopener noreferrer">STL</a> | <a href="PLACEHOLDER/Kit_v1.1/03_parallellogramgrijper/STEP/geared_arm.STEP" target="_blank" rel="noopener noreferrer">STEP</a> | <a href="PLACEHOLDER/Kit_v1.1/03_parallellogramgrijper/SLDPRT/geared_arm.SLDPRT" target="_blank" rel="noopener noreferrer">SolidWorks</a></li>
                <li>Stang zonder tandwiel: <a href="PLACEHOLDER/Kit_v1.1/03_parallellogramgrijper/STL/non_geared_link.stl" target="_blank" rel="noopener noreferrer">STL</a> | <a href="PLACEHOLDER/Kit_v1.1/03_parallellogramgrijper/STEP/non_geared_link.STEP" target="_blank" rel="noopener noreferrer">STEP</a> | <a href="PLACEHOLDER/Kit_v1.1/03_parallellogramgrijper/SLDPRT/non_geared_link.SLDPRT" target="_blank" rel="noopener noreferrer">SolidWorks</a></li>
                <li>Stang voor de vingerverbinding: <a href="PLACEHOLDER/Kit_v1.1/03_parallellogramgrijper/STL/finger_link_v3.stl" target="_blank" rel="noopener noreferrer">STL</a> | <a href="PLACEHOLDER/Kit_v1.1/03_parallellogramgrijper/STEP/finger_link_v3.STEP" target="_blank" rel="noopener noreferrer">STEP</a> | <a href="PLACEHOLDER/Kit_v1.1/03_parallellogramgrijper/3mf/finger_link_v3.3mf" target="_blank" rel="noopener noreferrer">3MF</a> | <a href="PLACEHOLDER/Kit_v1.1/03_parallellogramgrijper/SLDPRT/finger_link_v3.SLDPRT" target="_blank" rel="noopener noreferrer">SolidWorks</a></li>
                <li>Tandwiel (d10, Z1, m10): <a href="PLACEHOLDER/Kit_v1.1/03_parallellogramgrijper/STL/spur_gear_large_d10_m1_z10.stl" target="_blank" rel="noopener noreferrer">STL</a> | <a href="PLACEHOLDER/Kit_v1.1/03_parallellogramgrijper/STEP/spur_gear_large_d10_m1_z10.STEP" target="_blank" rel="noopener noreferrer">STEP</a> | <a href="PLACEHOLDER/Kit_v1.1/03_parallellogramgrijper/SLDPRT/spur_gear_large_d10_m1_z10.SLDPRT" target="_blank" rel="noopener noreferrer">SolidWorks</a></li>
                <li>Vingertop: <a href="PLACEHOLDER/Kit_v1.1/03_parallellogramgrijper/STL/finger_extension_v3.stl" target="_blank" rel="noopener noreferrer">STL</a> | <a href="PLACEHOLDER/Kit_v1.1/03_parallellogramgrijper/STEP/finger_extension_v3.STEP" target="_blank" rel="noopener noreferrer">STEP</a> | <a href="PLACEHOLDER/Kit_v1.1/03_parallellogramgrijper/SLDPRT/finger_extension_v3.SLDPRT" target="_blank" rel="noopener noreferrer">SolidWorks</a></li>
                <li>Sensorbehuizing v4 (PLA): <a href="PLACEHOLDER/Kit_v1.1/06_vingertopsensor/STL/sensor_sleeve_v4.stl" target="_blank" rel="noopener noreferrer">STL</a> | <a href="PLACEHOLDER/Kit_v1.1/06_vingertopsensor/STEP/sensor_sleeve_v4.STEP" target="_blank" rel="noopener noreferrer">STEP</a> | <a href="PLACEHOLDER/Kit_v1.1/06_vingertopsensor/SLDPRT/sensor_sleeve_v4.SLDPRT" target="_blank" rel="noopener noreferrer">SolidWorks</a></li>
                <li>TPU-kapje voor de sensorbehuizing (TPU): <a href="PLACEHOLDER/Kit_v1.1/06_vingertopsensor/STL/sensor_sleeve_v4_tpu_cover.stl" target="_blank" rel="noopener noreferrer">STL</a> | <a href="PLACEHOLDER/Kit_v1.1/06_vingertopsensor/STEP/sensor_sleeve_v4_tpu_cover.STEP" target="_blank" rel="noopener noreferrer">STEP</a></li>
            </ul>
        </div>
        <div class="info_item item">
            <h3 class="info_item_title">Stap 1: Monteer de basis van de vinger</h3>
            <p class="info_item_content">
                In deze eerste stap monteer je de basis van de vinger. Hiervoor heb je de volgende onderdelen nodig:
            </p>
            <ul class="info_item_content">
                <li>De Halberd-connectieplaat</li>
                <li>De vingerbasis</li>
                <li>De MG90s-servo</li>
                <li>4 M3 x 6-inbusbouten</li>
                <li>2 M2 x 6-inbusbouten</li>
                <li>1 M2,5 x 6-inbusbout</li>
                <li>Tandwiel (d10, Z1, m10)</li>
            </ul>
            <p class="info_item_content">
                Gebruik de vier M3 x 6-inbusbouten om de vingerbasis aan de Halberd-connectieplaat te bevestigen. Bevestig de MG90s-servo met de twee M2 x 6-inbusbouten.
            </p>
            <p class="info_item_content">
                Bevestig vervolgens het tandwiel aan de servo met de M2,5 x 6-inbusbout. De eerste keer dat je het tandwiel op de servo schroeft, kan dat vrij stroef gaan. Een 3D-printer kan de fijne vorm van de servohoorn niet volledig afdrukken. Daarom wordt de vorm van de servohoorn bij de eerste montage vast in het tandwiel gedrukt. Je kunt eventueel een M2,5-rondel gebruiken om de druk op het tandwiel beter te verdelen bij het vastschroeven.
            </p>
            <p class="info_item_content"><a href="https://dwengo.org/assemblyviewer/#linkage/1" target="_blank" rel="noopener noreferrer">Bekijk deze stap in de interactieve 3D-bouwinstructie</a></p>
            <div class="iframe-container iframe-16-9">
                <iframe width="560" height="315" src="https://www.youtube.com/embed/CiEqf8ez72c" title="Montage van de basis van de vinger" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
            </div>
        </div>
        <div class="info_item item">
            <h3 class="info_item_title">Stap 2: Monteer de koppeling</h3>
            <p class="info_item_content">
                Monteer de koppeling zoals getoond in de video. Hiervoor heb je de volgende onderdelen nodig:
            </p>
            <ul class="info_item_content">
                <li>De stang met tandwiel</li>
                <li>De stang zonder tandwiel</li>
                <li>De stang voor de vingerverbinding</li>
                <li>4 M3-borgmoeren</li>
                <li>4 M3 x 4 x 18-pasbouten</li>
            </ul>
            <p class="info_item_content"><a href="https://dwengo.org/assemblyviewer/#linkage/5" target="_blank" rel="noopener noreferrer">Bekijk deze stap in de interactieve 3D-bouwinstructie</a></p>
            <div class="iframe-container iframe-16-9">
                <iframe width="560" height="315" src="https://www.youtube.com/embed/A24OUgLWUS8" title="Montage van de koppeling" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
            </div>
        </div>
        <div class="info_item item">
            <h3 class="info_item_title">Stap 3: Monteer de vingertop</h3>
            <p class="info_item_content">
                Bevestig de vingertop aan de vinger zoals getoond in de video. Hiervoor heb je de volgende onderdelen nodig:
            </p>
            <ul class="info_item_content">
                <li>De vingertop-zwaluwstaartverbinding</li>
                <li>De vingertop</li>
                <li>De sensormodule (optioneel): sensorprint in de PLA-sensorbehuizing v4 met het TPU-kapje over de druksensor (zie de fiche over de vingertopsensormodule)</li>
                <li>Een M5 x 8-inbusbout</li>
            </ul>
            <p class="info_item_content"><a href="https://dwengo.org/assemblyviewer/#linkage/8" target="_blank" rel="noopener noreferrer">Bekijk deze stap in de interactieve 3D-bouwinstructie</a></p>
            <div class="iframe-container iframe-16-9">
                <iframe width="560" height="315" src="https://www.youtube.com/embed/uiA6OOejIwo" title="Montage van de vingertop" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
            </div>
        </div>
        <div class="info_item item">
            <h3 class="info_item_title">Werking</h3>
            <p class="info_item_content">
                De MG90s-servo draait het tandwiel. Via de vingerbasis wordt deze draaiende beweging doorgegeven aan de koppelingen van het parallellogram. Daardoor bewegen de vingers gelijktijdig naar binnen om een voorwerp vast te nemen, of naar buiten om het weer los te laten. De koppelingen zorgen ervoor dat de vingers tijdens het openen en sluiten evenwijdig blijven.
            </p>
        </div>
    </div>
</div>