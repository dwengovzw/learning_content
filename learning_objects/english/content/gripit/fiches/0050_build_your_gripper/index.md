---
hruid: org_dwengo_gripit_eigen_grijper_bouwen
version: 1
language: en
title: "Build your own gripper"
description: "Design your own Gripit gripper, finger or fingertip."
keywords: ["fiche", "gripit", "gripper", "design", "robotics", "3D printing"]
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
    <h1 class="title">Build your own gripper</h1>
    <h2 class="subtitle">Design a gripper that fits your learning context</h2>
    <div class="items">
        <div class="info_item item">
            <h3 class="info_item_title">Choose your starting point</h3>
            <p class="info_item_content">
                With the Halberd platform, you can design a robot gripper completely by yourself. You can also start from an existing mechanism and add your own fingers or fingertips to it. You choose the approach that best fits your learning context, on your own or together with your teacher.
            </p>
        </div>
        <div class="info_item item">
            <h3 class="info_item_title">1. Build from scratch</h3>
            <p class="info_item_content">
                Do you want to build a gripper that is completely your own? Go ahead! When your design is ready, attach it to the robot wrist with the Halberd microcontroller. The wrist has a connection plate with 12 x 2 radially placed M3 threaded inserts, as you can see in the image below. You can screw your gripper onto it. You can also easily connect electronics through the connectors on the Halberd board.
            </p>
                <img src="img/halberd_screw_connector_plate_Beauty.png" alt="The Halberd wrist with the connection plate on which a gripper can be mounted." title="Halberd connection plate on the Halberd wrist"></img>
        </div>
        <div class="info_item item">
            <h3 class="info_item_title">2. Build your own finger(s)</h3>
            <p class="info_item_content">
                You do not have to start from scratch. You can start from an existing drive mechanism, such as the linkage gripper or the rotational gripper. Then design your own robot fingers and attach them to the gripper with the dovetail connector.
            </p>
            <img src="img/finger_dovetail_Beauty.png" alt="Dovetail connector used to attach a robot finger to the gripper." title="Dovetail connector for a robot finger"></img>
            <p class="info_item_content" style="text-align: center;"><i>Dovetail connector</i></p>
            <img src="img/finger_build_plate_for_dovetail_Beauty.png" alt="Finger extension with build plate that fits on the dovetail connector." title="Finger extension with build plate"></img>
            <p class="info_item_content" style="text-align: center;"><i>Base plate to build your finger on</i></p>
            <p class="info_item_content">
                You decide how many fingers your gripper gets. The Halberd connection plate supports two to four fingers. The base plate is a good starting point for your own finger, which you can easily attach to the dovetail connector.
            </p>
        </div>
        <div class="info_item item">
            <h3 class="info_item_title">3. Build your own fingertips</h3>
            <p class="info_item_content">
                Do you want to keep the existing fingers? Then experiment with your own fingertips that you attach to an existing finger. For example, try materials with more or less friction, or design a fingertip with complex sensors inside.
            </p>
            <img src="img/sensor_assembly_exploded_Beauty.png" alt="Example of a fingertip with a sensor module in an exploded view." title="Example of a fingertip with sensor module"></img>
            <p class="info_item_content">
                The newest sensor module (kit v1.1) has a PLA casing with a soft TPU cover that you click over the pressure sensor. You can also adapt that cover yourself, for example with a different shape or texture.
            </p>
            <img src="img/sensormodule_explosie.png" alt="Exploded view of the sensor module: TPU cover, PLA sensor casing and sensor board." title="Sensor module with TPU cover (kit v1.1)" width="300"></img>
        </div>
        <div class="info_item item">
            <h3 class="info_item_title">Design files</h3>
            <p class="info_item_content">
                Start from the newest design files (kit v1.1). Use STEP or SolidWorks to modify a design and STL or 3MF to print. You can find all files together in the <a href="PLACEHOLDER/Kit_v1.1/" target="_blank" rel="noopener noreferrer">complete kit folder</a>.
            </p>
            <ul class="info_item_content">
                <li>Halberd connection plate: <a href="PLACEHOLDER/Kit_v1.1/01_pols/STL/bayonet_screw_connector_with_set_screw_gripper_connection.stl" target="_blank" rel="noopener noreferrer">STL</a> | <a href="PLACEHOLDER/Kit_v1.1/01_pols/STEP/bayonet_screw_connector_with_set_screw_gripper_connection.STEP" target="_blank" rel="noopener noreferrer">STEP</a> | <a href="PLACEHOLDER/Kit_v1.1/01_pols/SLDPRT/bayonet_screw_connector_with_set_screw_gripper_connection.SLDPRT" target="_blank" rel="noopener noreferrer">SolidWorks</a></li>
                <li>Dovetail connector: <a href="PLACEHOLDER/Kit_v1.1/02_gedeeld/STL/finger-v1-dovetail-connector.stl" target="_blank" rel="noopener noreferrer">STL</a> | <a href="PLACEHOLDER/Kit_v1.1/02_gedeeld/STEP/finger-v1-dovetail-connector.STEP" target="_blank" rel="noopener noreferrer">STEP</a> | <a href="PLACEHOLDER/Kit_v1.1/02_gedeeld/SLDPRT/finger-v1-dovetail-connector.SLDPRT" target="_blank" rel="noopener noreferrer">SolidWorks</a></li>
                <li>Base plate for your own finger: <a href="PLACEHOLDER/Kit_v1.1/05_vingers_bouwen/STL/finger_extension_build_connection.stl" target="_blank" rel="noopener noreferrer">STL</a> | <a href="PLACEHOLDER/Kit_v1.1/05_vingers_bouwen/STEP/finger_extension_build_connection.STEP" target="_blank" rel="noopener noreferrer">STEP</a> | <a href="PLACEHOLDER/Kit_v1.1/05_vingers_bouwen/3mf/finger_extension_build_connection.3mf" target="_blank" rel="noopener noreferrer">3MF</a> | <a href="PLACEHOLDER/Kit_v1.1/05_vingers_bouwen/SLDPRT/finger_extension_build_connection.SLDPRT" target="_blank" rel="noopener noreferrer">SolidWorks</a></li>
                <li>Sensor casing v4 (PLA): <a href="PLACEHOLDER/Kit_v1.1/06_vingertopsensor/STL/sensor_sleeve_v4.stl" target="_blank" rel="noopener noreferrer">STL</a> | <a href="PLACEHOLDER/Kit_v1.1/06_vingertopsensor/STEP/sensor_sleeve_v4.STEP" target="_blank" rel="noopener noreferrer">STEP</a> | <a href="PLACEHOLDER/Kit_v1.1/06_vingertopsensor/SLDPRT/sensor_sleeve_v4.SLDPRT" target="_blank" rel="noopener noreferrer">SolidWorks</a></li>
                <li>TPU cover for the sensor casing (TPU): <a href="PLACEHOLDER/Kit_v1.1/06_vingertopsensor/STL/sensor_sleeve_v4_tpu_cover.stl" target="_blank" rel="noopener noreferrer">STL</a> | <a href="PLACEHOLDER/Kit_v1.1/06_vingertopsensor/STEP/sensor_sleeve_v4_tpu_cover.STEP" target="_blank" rel="noopener noreferrer">STEP</a></li>
                <li>Adapter for the SO-101 robot arm (optional): <a href="PLACEHOLDER/Kit_v1.1/07_optioneel/STL/halberd_SO-101_connector.stl" target="_blank" rel="noopener noreferrer">STL</a> | <a href="PLACEHOLDER/Kit_v1.1/07_optioneel/STEP/halberd_SO-101_connector.STEP" target="_blank" rel="noopener noreferrer">STEP</a> | <a href="PLACEHOLDER/Kit_v1.1/07_optioneel/SLDPRT/halberd_SO-101_connector.SLDPRT" target="_blank" rel="noopener noreferrer">SolidWorks</a></li>
                <li>Adapter plate for the AmazingHand (optional): <a href="PLACEHOLDER/Kit_v1.1/07_optioneel/STL/amazing_hand_adapter_plate.stl" target="_blank" rel="noopener noreferrer">STL</a> | <a href="PLACEHOLDER/Kit_v1.1/07_optioneel/STEP/amazing_hand_adapter_plate.STEP" target="_blank" rel="noopener noreferrer">STEP</a> | <a href="PLACEHOLDER/Kit_v1.1/07_optioneel/SLDPRT/amazing_hand_adapter_plate.SLDPRT" target="_blank" rel="noopener noreferrer">SolidWorks</a></li>
            </ul>
            <p class="info_item_content">
                Do you first want to see how an existing gripper is put together? Take a look at the <a href="https://dwengo.org/assemblyviewer/" target="_blank" rel="noopener noreferrer">interactive 3D assembly instructions</a>.
            </p>
        </div>
        <div class="info_item item">
            <h3 class="info_item_title">Use the following fiches as a reference</h3>
            <p class="info_item_content">
                In the next fiches, you will find information about the different subcomponents, such as drive mechanisms, programming, construction and sensors. Use these fiches as a reference while you build your gripper.
            </p>
        </div>
    </div>
</div>
