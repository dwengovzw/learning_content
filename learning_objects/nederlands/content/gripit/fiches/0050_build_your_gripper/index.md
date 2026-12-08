---
hruid: org_dwengo_gripit_eigen_grijper_bouwen
version: 1
language: nl
title: "Bouw je eigen grijper"
description: "Ontwerp een eigen Gripit-grijper, vinger of vingertop."
keywords: ["fiche", "gripit", "grijper", "ontwerpen", "robotica", "3D-printen"]
educational_goals: [
    {source: Source, id: id}
]
copyright: dwengo
licence: dwengo
content_type: text/markdown
available: true
target_ages: [14, 15, 16, 17, 18]
difficulty: 2
estimated_time: 15
skos_concepts: [
    'http://ilearn.ilabt.imec.be/vocab/curr1/s-computers-en-systemen'
]
teacher_exclusive: false
---

<div class="dwengo_content fiche">
    <h1 class="title">Bouw je eigen grijper</h1>
    <h2 class="subtitle">Ontwerp een grijper die past bij jouw leercontext</h2>
    <div class="items">
        <div class="info_item item">
            <h3 class="info_item_title">Kies jouw vertrekpunt</h3>
            <p class="info_item_content">
                Met het Halberd-platform kun je een robotgrijper volledig zelf ontwerpen. Je kunt ook vertrekken van een bestaand mechanisme en daar eigen vingers of vingertoppen aan toevoegen. Je kiest zelf, of samen met je leerkracht, de aanpak die het best past bij jouw leercontext.
            </p>
        </div>
        <div class="info_item item">
            <h3 class="info_item_title">1. Bouw vanaf nul</h3>
            <p class="info_item_content">
                Wil je een volledig eigen grijper bouwen? Ga je gang! Wanneer je ontwerp, klaar is, bevestig je het op de robotpols met de Halberd-microcontroller. De pols heeft een connectieplaat met 12 x 2 radiaal geplaatste M3-inzetmoeren, zoals je op de afbeelding hieronder ziet. Daarop kun je jouw grijper vastschroeven. Via de connectoren op het Halberd-bordje kun je ook eenvoudig elektronica aansluiten.
            </p>
                <img src="img/halberd_screw_connector_plate_Beauty.png" alt="De Halberd-pols met de connectieplaat waarop een grijper kan worden bevestigd." title="Connectieplaat op de Halberd-pols"></img>
        </div>
        <div class="info_item item">
            <h3 class="info_item_title">2. Bouw je eigen vinger(s)</h3>
            <p class="info_item_content">
                Je hoeft niet vanaf nul te beginnen. Je kunt vertrekken van een bestaand aandrijfmechanisme, zoals de parallellogram-grijper of de rotatiegrijper. Ontwerp vervolgens je eigen robotvingers en bevestig ze met de zwaluwstaartverbinding aan de grijper.
            </p>
            <img src="img/finger_dovetail_Beauty.png" alt="Zwaluwstaartverbinding waarmee een robotvinger aan de grijper wordt bevestigd." title="Zwaluwstaartverbinding voor een robotvinger"></img>
            <p class="info_item_content" style="text-align: center;"><i>Zwaluwstaartverbinding</i></p>
            <img src="img/finger_build_plate_for_dovetail_Beauty.png" alt="Vingerverlenging met bouwplaat die op de zwaluwstaartverbinding past." title="Vingerverlenging met bouwplaat"></img>
            <p class="info_item_content" style="text-align: center;"><i>Basisplaat om je vinger op te bouwen</i></p>
            <p class="info_item_content">
                Je kiest zelf hoeveel vingers jouw grijper krijgt. De Halberd-connectieplaat ondersteunt twee tot vier vingers. De basisplaat is een goed vertrekpunt voor een eigen vinger die je eenvoudig op de zwaluwstaartverbinding kunt vastmaken.
            </p>
        </div>
        <div class="info_item item">
            <h3 class="info_item_title">3. Bouw je eigen vingertoppen</h3>
            <p class="info_item_content">
                Wil je de bestaande vingers behouden? Experimenteer dan met eigen vingertoppen die je op een bestaande vinger bevestigt. Probeer bijvoorbeeld materialen met meer of minder wrijving, of ontwerp een vingertop met complexe sensoren erin.
            </p>
            <img src="img/sensor_assembly_exploded_Beauty.png" alt="Voorbeeld van een vingertop met een sensormodule in een uit elkaar getoonde montage." title="Voorbeeld van een vingertop met sensormodule"></img>
            <p class="info_item_content">
                De nieuwste sensormodule (kit v1.1) heeft een PLA-behuizing met een zacht TPU-kapje dat je over de druksensor klikt. Ook dat kapje kun je zelf aanpassen, bijvoorbeeld met een andere vorm of textuur.
            </p>
            <img src="img/sensormodule_explosie.png" alt="Uit elkaar getoonde sensormodule: TPU-kapje, PLA-sensorbehuizing en sensorprint." title="Sensormodule met TPU-kapje (kit v1.1)" width="300"></img>
        </div>
        <div class="info_item item">
            <h3 class="info_item_title">Ontwerpbestanden</h3>
            <p class="info_item_content">
                Vertrek van de nieuwste ontwerpbestanden (kit v1.1). Gebruik STEP of SolidWorks om een ontwerp aan te passen en STL of 3MF om te printen. Alle bestanden samen vind je in de <a href="PLACEHOLDER/Kit_v1.1/" target="_blank" rel="noopener noreferrer">volledige kitmap</a>.
            </p>
            <ul class="info_item_content">
                <li>Halberd-connectieplaat: <a href="PLACEHOLDER/Kit_v1.1/01_pols/STL/bayonet_screw_connector_with_set_screw_gripper_connection.stl" target="_blank" rel="noopener noreferrer">STL</a> | <a href="PLACEHOLDER/Kit_v1.1/01_pols/STEP/bayonet_screw_connector_with_set_screw_gripper_connection.STEP" target="_blank" rel="noopener noreferrer">STEP</a> | <a href="PLACEHOLDER/Kit_v1.1/01_pols/SLDPRT/bayonet_screw_connector_with_set_screw_gripper_connection.SLDPRT" target="_blank" rel="noopener noreferrer">SolidWorks</a></li>
                <li>Zwaluwstaartverbinding: <a href="PLACEHOLDER/Kit_v1.1/02_gedeeld/STL/finger-v1-dovetail-connector.stl" target="_blank" rel="noopener noreferrer">STL</a> | <a href="PLACEHOLDER/Kit_v1.1/02_gedeeld/STEP/finger-v1-dovetail-connector.STEP" target="_blank" rel="noopener noreferrer">STEP</a> | <a href="PLACEHOLDER/Kit_v1.1/02_gedeeld/SLDPRT/finger-v1-dovetail-connector.SLDPRT" target="_blank" rel="noopener noreferrer">SolidWorks</a></li>
                <li>Basisplaat voor een eigen vinger: <a href="PLACEHOLDER/Kit_v1.1/05_vingers_bouwen/STL/finger_extension_build_connection.stl" target="_blank" rel="noopener noreferrer">STL</a> | <a href="PLACEHOLDER/Kit_v1.1/05_vingers_bouwen/STEP/finger_extension_build_connection.STEP" target="_blank" rel="noopener noreferrer">STEP</a> | <a href="PLACEHOLDER/Kit_v1.1/05_vingers_bouwen/3mf/finger_extension_build_connection.3mf" target="_blank" rel="noopener noreferrer">3MF</a> | <a href="PLACEHOLDER/Kit_v1.1/05_vingers_bouwen/SLDPRT/finger_extension_build_connection.SLDPRT" target="_blank" rel="noopener noreferrer">SolidWorks</a></li>
                <li>Sensorbehuizing v4 (PLA): <a href="PLACEHOLDER/Kit_v1.1/06_vingertopsensor/STL/sensor_sleeve_v4.stl" target="_blank" rel="noopener noreferrer">STL</a> | <a href="PLACEHOLDER/Kit_v1.1/06_vingertopsensor/STEP/sensor_sleeve_v4.STEP" target="_blank" rel="noopener noreferrer">STEP</a> | <a href="PLACEHOLDER/Kit_v1.1/06_vingertopsensor/SLDPRT/sensor_sleeve_v4.SLDPRT" target="_blank" rel="noopener noreferrer">SolidWorks</a></li>
                <li>TPU-kapje voor de sensorbehuizing (TPU): <a href="PLACEHOLDER/Kit_v1.1/06_vingertopsensor/STL/sensor_sleeve_v4_tpu_cover.stl" target="_blank" rel="noopener noreferrer">STL</a> | <a href="PLACEHOLDER/Kit_v1.1/06_vingertopsensor/STEP/sensor_sleeve_v4_tpu_cover.STEP" target="_blank" rel="noopener noreferrer">STEP</a></li>
                <li>Adapter voor de SO-101-robotarm (optioneel): <a href="PLACEHOLDER/Kit_v1.1/07_optioneel/STL/halberd_SO-101_connector.stl" target="_blank" rel="noopener noreferrer">STL</a> | <a href="PLACEHOLDER/Kit_v1.1/07_optioneel/STEP/halberd_SO-101_connector.STEP" target="_blank" rel="noopener noreferrer">STEP</a> | <a href="PLACEHOLDER/Kit_v1.1/07_optioneel/SLDPRT/halberd_SO-101_connector.SLDPRT" target="_blank" rel="noopener noreferrer">SolidWorks</a></li>
                <li>Adapterplaat voor de AmazingHand (optioneel): <a href="PLACEHOLDER/Kit_v1.1/07_optioneel/STL/amazing_hand_adapter_plate.stl" target="_blank" rel="noopener noreferrer">STL</a> | <a href="PLACEHOLDER/Kit_v1.1/07_optioneel/STEP/amazing_hand_adapter_plate.STEP" target="_blank" rel="noopener noreferrer">STEP</a> | <a href="PLACEHOLDER/Kit_v1.1/07_optioneel/SLDPRT/amazing_hand_adapter_plate.SLDPRT" target="_blank" rel="noopener noreferrer">SolidWorks</a></li>
            </ul>
            <p class="info_item_content">
                Wil je eerst zien hoe een bestaande grijper in elkaar zit? Bekijk de <a href="https://dwengo.org/assemblyviewer/" target="_blank" rel="noopener noreferrer">interactieve 3D-bouwinstructie</a>.
            </p>
        </div>
        <div class="info_item item">
            <h3 class="info_item_title">Gebruik de volgende fiches als referentie</h3>
            <p class="info_item_content">
                In de verdere fiches vind je informatie over de verschillende subcomponenten, zoals aandrijfmechanismen, programmatie, constructie en sensoren. Gebruik deze fiches als referentie terwijl je jouw grijper bouwt.
            </p>
        </div>
    </div>
</div>
