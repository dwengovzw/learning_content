---
hruid: org_dwengo_gripit_linkage_gripper_mechanica
version: 1
language: en
title: "The linkage gripper"
description: "How do the mechanics of the linkage gripper work?"
keywords: ["fiche", "gripit", "linkage gripper", "mechanics", "gripper"]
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
    <h1 class="title">The linkage gripper</h1>
    <h2 class="subtitle">How does the linkage gripper work?</h2>
    <div class="items">
        <div class="info_item item">
            <h3 class="info_item_title">The linkage gripper</h3>
            <p class="info_item_content">
                The linkage gripper uses a simple parallelogram mechanism to turn the rotating movement of the motor into a movement of the fingers. When the motor turns, the linkage moves the fingers towards each other or away from each other. Because of the parallelogram shape, the fingers stay parallel during this movement, so the gripper can hold an object straight and firmly.
            </p>
            <img src="img/linkage_gripper3_scaled_for_web.png" alt="Render of the linkage gripper" title="Linkage gripper"></img>
        </div>
        <div class="info_item item">
            <h3 class="info_item_title">Parts</h3>
            <div class="dwengo_content table_container">
            Below you can see the parts you need to build one finger. You choose whether your gripper gets 2 fingers (180° apart) or 3 fingers (120° apart). Build each finger in the same way (steps 1 to 3); you only need the connection plate once. The threaded inserts are already in the printed parts. The colours in the images are the same as those of the printed parts in the kit.
                <table>
                    <tr>
                        <th>Part</th>
                        <th>Quantity</th>
                        <th>Step</th>
                        <th>Image</th>
                    </tr>
                    <tr><td>Halberd connection plate</td><td>1</td><td>1</td><td><img src="img/connectieplaat.png" alt="Render of the Halberd connection plate" width="100"></img></td></tr>
                    <tr><td>Finger base</td><td>1</td><td>1</td><td><img src="img/vingerbasis.png" alt="Render of the finger base" width="100"></img></td></tr>
                    <tr><td>MG90s servo</td><td>1</td><td>1</td><td><img src="img/servo_mg90s.png" alt="Render of the MG90s servo" width="100"></img></td></tr>
                    <tr><td>M3 x 6 socket head cap screw</td><td>4</td><td>1</td><td><img src="img/m3x6_inbusbout.png" alt="Render of an M3 x 6 socket head cap screw" width="100"></img></td></tr>
                    <tr><td>M2 x 6 socket head cap screw</td><td>2</td><td>1</td><td><img src="img/m2x6_inbusbout.png" alt="Render of an M2 x 6 socket head cap screw" width="100"></img></td></tr>
                    <tr><td>M2.5 x 6 socket head cap screw</td><td>1</td><td>1</td><td><img src="img/m2_5x6_inbusbout.png" alt="Render of an M2.5 x 6 socket head cap screw" width="100"></img></td></tr>
                    <tr><td>Gear (d10, Z1, m10)</td><td>1</td><td>1</td><td><img src="img/tandwiel_d10.png" alt="Render of the gear (d10, Z1, m10)" width="100"></img></td></tr>
                    <tr><td>Geared link</td><td>1</td><td>2</td><td><img src="img/stang_met_tandwiel.png" alt="Render of the geared link" width="100"></img></td></tr>
                    <tr><td>Non-geared link</td><td>1</td><td>2</td><td><img src="img/stang_zonder_tandwiel.png" alt="Render of the non-geared link" width="100"></img></td></tr>
                    <tr><td>Finger link</td><td>1</td><td>2</td><td><img src="img/stang_vingerverbinding.png" alt="Render of the finger link" width="100"></img></td></tr>
                    <tr><td>M3 lock nut</td><td>4</td><td>2</td><td><img src="img/m3_borgmoer.png" alt="Render of an M3 lock nut" width="100"></img></td></tr>
                    <tr><td>M3 x 4 x 18 shoulder bolt</td><td>4</td><td>2</td><td><img src="img/m3x4x18_pasbout.png" alt="Render of an M3 x 4 x 18 shoulder bolt" width="100"></img></td></tr>
                    <tr><td>Fingertip dovetail connector</td><td>1</td><td>3</td><td><img src="img/zwaluwstaartverbinding.png" alt="Render of the fingertip dovetail connector" width="100"></img></td></tr>
                    <tr><td>Fingertip</td><td>1</td><td>3</td><td><img src="img/vingertop.png" alt="Render of the fingertip" width="100"></img></td></tr>
                    <tr><td>Sensor module (optional)</td><td>1</td><td>3</td><td><img src="img/sensormodule.png" alt="Render of the sensor module (optional)" width="100"></img></td></tr>
                    <tr><td>M5 x 8 socket head cap screw</td><td>1</td><td>3</td><td><img src="img/m5x8_inbusbout.png" alt="Render of an M5 x 8 socket head cap screw" width="100"></img></td></tr>
                </table>
            </div>
        </div>
        <div class="info_item item">
            <h3 class="info_item_title">Interactive 3D assembly instructions</h3>
            <p class="info_item_content">
                Click through the assembly step by step, just like in a LEGO instruction booklet. In each step you can see which parts you need and where they go. You can rotate the model, zoom in and view the parts that are already assembled in 3D.
            </p>
            <p class="info_item_content"><a href="https://dwengo.org/assemblyviewer/#linkage/1" target="_blank" rel="noopener noreferrer">Open the 3D assembly instructions</a></p>
        </div>
        <div class="info_item item">
            <h3 class="info_item_title">Design files</h3>
            <p class="info_item_content">
                Download the latest 3D print files (Kit v1.1) below. Print with STL or 3MF; use STEP or SolidWorks if you want to modify the design. You can find all files together in the <a href="PLACEHOLDER/Kit_v1.1/" target="_blank" rel="noopener noreferrer">complete kit folder</a>.
            </p>
            <ul class="info_item_content">
                <li>Halberd connection plate: <a href="PLACEHOLDER/Kit_v1.1/01_pols/STL/bayonet_screw_connector_with_set_screw_gripper_connection.stl" target="_blank" rel="noopener noreferrer">STL</a> | <a href="PLACEHOLDER/Kit_v1.1/01_pols/STEP/bayonet_screw_connector_with_set_screw_gripper_connection.STEP" target="_blank" rel="noopener noreferrer">STEP</a> | <a href="PLACEHOLDER/Kit_v1.1/01_pols/SLDPRT/bayonet_screw_connector_with_set_screw_gripper_connection.SLDPRT" target="_blank" rel="noopener noreferrer">SolidWorks</a></li>
                <li>Finger base: <a href="PLACEHOLDER/Kit_v1.1/02_gedeeld/STL/base_v5.stl" target="_blank" rel="noopener noreferrer">STL</a> | <a href="PLACEHOLDER/Kit_v1.1/02_gedeeld/STEP/base_v5.STEP" target="_blank" rel="noopener noreferrer">STEP</a> | <a href="PLACEHOLDER/Kit_v1.1/02_gedeeld/3mf/base_v5.3mf" target="_blank" rel="noopener noreferrer">3MF</a> | <a href="PLACEHOLDER/Kit_v1.1/02_gedeeld/SLDPRT/base_v5.SLDPRT" target="_blank" rel="noopener noreferrer">SolidWorks</a></li>
                <li>Fingertip dovetail connector: <a href="PLACEHOLDER/Kit_v1.1/02_gedeeld/STL/finger-v1-dovetail-connector.stl" target="_blank" rel="noopener noreferrer">STL</a> | <a href="PLACEHOLDER/Kit_v1.1/02_gedeeld/STEP/finger-v1-dovetail-connector.STEP" target="_blank" rel="noopener noreferrer">STEP</a> | <a href="PLACEHOLDER/Kit_v1.1/02_gedeeld/SLDPRT/finger-v1-dovetail-connector.SLDPRT" target="_blank" rel="noopener noreferrer">SolidWorks</a></li>
                <li>Geared link: <a href="PLACEHOLDER/Kit_v1.1/03_parallellogramgrijper/STL/geared_arm.stl" target="_blank" rel="noopener noreferrer">STL</a> | <a href="PLACEHOLDER/Kit_v1.1/03_parallellogramgrijper/STEP/geared_arm.STEP" target="_blank" rel="noopener noreferrer">STEP</a> | <a href="PLACEHOLDER/Kit_v1.1/03_parallellogramgrijper/SLDPRT/geared_arm.SLDPRT" target="_blank" rel="noopener noreferrer">SolidWorks</a></li>
                <li>Non-geared link: <a href="PLACEHOLDER/Kit_v1.1/03_parallellogramgrijper/STL/non_geared_link.stl" target="_blank" rel="noopener noreferrer">STL</a> | <a href="PLACEHOLDER/Kit_v1.1/03_parallellogramgrijper/STEP/non_geared_link.STEP" target="_blank" rel="noopener noreferrer">STEP</a> | <a href="PLACEHOLDER/Kit_v1.1/03_parallellogramgrijper/SLDPRT/non_geared_link.SLDPRT" target="_blank" rel="noopener noreferrer">SolidWorks</a></li>
                <li>Finger link: <a href="PLACEHOLDER/Kit_v1.1/03_parallellogramgrijper/STL/finger_link_v3.stl" target="_blank" rel="noopener noreferrer">STL</a> | <a href="PLACEHOLDER/Kit_v1.1/03_parallellogramgrijper/STEP/finger_link_v3.STEP" target="_blank" rel="noopener noreferrer">STEP</a> | <a href="PLACEHOLDER/Kit_v1.1/03_parallellogramgrijper/3mf/finger_link_v3.3mf" target="_blank" rel="noopener noreferrer">3MF</a> | <a href="PLACEHOLDER/Kit_v1.1/03_parallellogramgrijper/SLDPRT/finger_link_v3.SLDPRT" target="_blank" rel="noopener noreferrer">SolidWorks</a></li>
                <li>Gear (d10, Z1, m10): <a href="PLACEHOLDER/Kit_v1.1/03_parallellogramgrijper/STL/spur_gear_large_d10_m1_z10.stl" target="_blank" rel="noopener noreferrer">STL</a> | <a href="PLACEHOLDER/Kit_v1.1/03_parallellogramgrijper/STEP/spur_gear_large_d10_m1_z10.STEP" target="_blank" rel="noopener noreferrer">STEP</a> | <a href="PLACEHOLDER/Kit_v1.1/03_parallellogramgrijper/SLDPRT/spur_gear_large_d10_m1_z10.SLDPRT" target="_blank" rel="noopener noreferrer">SolidWorks</a></li>
                <li>Fingertip: <a href="PLACEHOLDER/Kit_v1.1/03_parallellogramgrijper/STL/finger_extension_v3.stl" target="_blank" rel="noopener noreferrer">STL</a> | <a href="PLACEHOLDER/Kit_v1.1/03_parallellogramgrijper/STEP/finger_extension_v3.STEP" target="_blank" rel="noopener noreferrer">STEP</a> | <a href="PLACEHOLDER/Kit_v1.1/03_parallellogramgrijper/SLDPRT/finger_extension_v3.SLDPRT" target="_blank" rel="noopener noreferrer">SolidWorks</a></li>
                <li>Sensor casing v4 (PLA): <a href="PLACEHOLDER/Kit_v1.1/06_vingertopsensor/STL/sensor_sleeve_v4.stl" target="_blank" rel="noopener noreferrer">STL</a> | <a href="PLACEHOLDER/Kit_v1.1/06_vingertopsensor/STEP/sensor_sleeve_v4.STEP" target="_blank" rel="noopener noreferrer">STEP</a> | <a href="PLACEHOLDER/Kit_v1.1/06_vingertopsensor/SLDPRT/sensor_sleeve_v4.SLDPRT" target="_blank" rel="noopener noreferrer">SolidWorks</a></li>
                <li>TPU cover for the sensor casing (TPU): <a href="PLACEHOLDER/Kit_v1.1/06_vingertopsensor/STL/sensor_sleeve_v4_tpu_cover.stl" target="_blank" rel="noopener noreferrer">STL</a> | <a href="PLACEHOLDER/Kit_v1.1/06_vingertopsensor/STEP/sensor_sleeve_v4_tpu_cover.STEP" target="_blank" rel="noopener noreferrer">STEP</a></li>
            </ul>
        </div>
        <div class="info_item item">
            <h3 class="info_item_title">Step 1: Assemble the base of the finger</h3>
            <p class="info_item_content">
                In this first step you assemble the base of the finger. For this you need the following parts:
            </p>
            <ul class="info_item_content">
                <li>The Halberd connection plate</li>
                <li>The finger base</li>
                <li>The MG90s servo</li>
                <li>4 M3 x 6 socket head cap screws</li>
                <li>2 M2 x 6 socket head cap screws</li>
                <li>1 M2.5 x 6 socket head cap screw</li>
                <li>Gear (d10, Z1, m10)</li>
            </ul>
            <p class="info_item_content">
                Use the four M3 x 6 socket head cap screws to attach the finger base to the Halberd connection plate. Attach the MG90s servo with the two M2 x 6 socket head cap screws.
            </p>
            <p class="info_item_content">
                Then attach the gear to the servo with the M2.5 x 6 socket head cap screw. The first time you screw the gear onto the servo, it can feel quite stiff. A 3D printer cannot fully print the fine shape of the servo horn. That is why the shape of the servo horn is pressed into the gear during the first assembly. If you like, you can use an M2.5 washer to spread the pressure on the gear better while tightening the screw.
            </p>
            <p class="info_item_content"><a href="https://dwengo.org/assemblyviewer/#linkage/1" target="_blank" rel="noopener noreferrer">View this step in the interactive 3D assembly instructions</a></p>
            <div class="iframe-container iframe-16-9">
                <iframe width="560" height="315" src="https://www.youtube.com/embed/CiEqf8ez72c" title="Assembling the base of the finger" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
            </div>
        </div>
        <div class="info_item item">
            <h3 class="info_item_title">Step 2: Assemble the linkage</h3>
            <p class="info_item_content">
                Assemble the linkage as shown in the video. For this you need the following parts:
            </p>
            <ul class="info_item_content">
                <li>The geared link</li>
                <li>The non-geared link</li>
                <li>The finger link</li>
                <li>4 M3 lock nuts</li>
                <li>4 M3 x 4 x 18 shoulder bolts</li>
            </ul>
            <p class="info_item_content"><a href="https://dwengo.org/assemblyviewer/#linkage/5" target="_blank" rel="noopener noreferrer">View this step in the interactive 3D assembly instructions</a></p>
            <div class="iframe-container iframe-16-9">
                <iframe width="560" height="315" src="https://www.youtube.com/embed/A24OUgLWUS8" title="Assembling the linkage" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
            </div>
        </div>
        <div class="info_item item">
            <h3 class="info_item_title">Step 3: Assemble the fingertip</h3>
            <p class="info_item_content">
                Attach the fingertip to the finger as shown in the video. For this you need the following parts:
            </p>
            <ul class="info_item_content">
                <li>The fingertip dovetail connector</li>
                <li>The fingertip</li>
                <li>The sensor module (optional): sensor board in the PLA sensor casing v4 with the TPU cover over the pressure sensor (see the fiche about the fingertip sensor module)</li>
                <li>An M5 x 8 socket head cap screw</li>
            </ul>
            <p class="info_item_content"><a href="https://dwengo.org/assemblyviewer/#linkage/8" target="_blank" rel="noopener noreferrer">View this step in the interactive 3D assembly instructions</a></p>
            <div class="iframe-container iframe-16-9">
                <iframe width="560" height="315" src="https://www.youtube.com/embed/uiA6OOejIwo" title="Assembling the fingertip" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
            </div>
        </div>
        <div class="info_item item">
            <h3 class="info_item_title">How it works</h3>
            <p class="info_item_content">
                The MG90s servo turns the gear. Through the finger base, this rotating movement is passed on to the links of the parallelogram. As a result, the fingers move inwards at the same time to grab an object, or outwards to release it again. The links make sure that the fingers stay parallel while opening and closing.
            </p>
        </div>
    </div>
</div>