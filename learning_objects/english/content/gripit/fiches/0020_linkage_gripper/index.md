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

# The linkage gripper

## How does the linkage gripper work?

### The linkage gripper

The linkage gripper uses a simple parallelogram mechanism to turn the rotating movement of the motor into a movement of the fingers. When the motor turns, the linkage moves the fingers towards each other or away from each other. Because of the parallelogram shape, the fingers stay parallel during this movement, so the gripper can hold an object straight and firmly.

![Render of the linkage gripper](img/linkage_gripper3_scaled_for_web.png "Linkage gripper")

### Parts

Below you can see the parts you need to build one finger. You choose whether your gripper gets 2 fingers (180° apart) or 3 fingers (120° apart). Build each finger in the same way (steps 1 to 3); you only need the connection plate once. The threaded inserts are already in the printed parts. The colours in the images are the same as those of the printed parts in the kit.

| Part | Quantity | Step | Image |
|---|---:|---:|---|
| Halberd connection plate | 1 | 1 | ![Render of the Halberd connection plate](img/connectieplaat.png) |
| Finger base | 1 | 1 | ![Render of the finger base](img/vingerbasis.png) |
| MG90s servo | 1 | 1 | ![Render of the MG90s servo](img/servo_mg90s.png) |
| M3 x 6 socket head cap screw | 4 | 1 | ![Render of an M3 x 6 socket head cap screw](img/m3x6_inbusbout.png) |
| M2 x 6 socket head cap screw | 2 | 1 | ![Render of an M2 x 6 socket head cap screw](img/m2x6_inbusbout.png) |
| M2.5 x 6 socket head cap screw | 1 | 1 | ![Render of an M2.5 x 6 socket head cap screw](img/m2_5x6_inbusbout.png) |
| Gear (d10, Z1, m10) | 1 | 1 | ![Render of the gear (d10, Z1, m10)](img/tandwiel_d10.png) |
| Geared link | 1 | 2 | ![Render of the geared link](img/stang_met_tandwiel.png) |
| Non-geared link | 1 | 2 | ![Render of the non-geared link](img/stang_zonder_tandwiel.png) |
| Finger link | 1 | 2 | ![Render of the finger link](img/stang_vingerverbinding.png) |
| M3 lock nut | 4 | 2 | ![Render of an M3 lock nut](img/m3_borgmoer.png) |
| M3 x 4 x 18 shoulder bolt | 4 | 2 | ![Render of an M3 x 4 x 18 shoulder bolt](img/m3x4x18_pasbout.png) |
| Fingertip dovetail connector | 1 | 3 | ![Render of the fingertip dovetail connector](img/zwaluwstaartverbinding.png) |
| Fingertip | 1 | 3 | ![Render of the fingertip](img/vingertop.png) |
| Sensor module (optional) | 1 | 3 | ![Render of the sensor module (optional)](img/sensormodule.png) |
| M5 x 8 socket head cap screw | 1 | 3 | ![Render of an M5 x 8 socket head cap screw](img/m5x8_inbusbout.png) |

### Interactive 3D assembly instructions

Click through the assembly step by step, just like in a LEGO instruction booklet. In each step you can see which parts you need and where they go. You can rotate the model, zoom in and view the parts that are already assembled in 3D.

[Open the 3D assembly instructions](https://dwengo.org/static/assembly_viewer/#linkage/1)

<iframe src="https://dwengo.org/static/assembly_viewer/#linkage/1" title="Interactive 3D assembly instructions" width="100%" height="650" style="border: 1px solid #dee2e6; max-width: 100%;" loading="lazy" allowfullscreen></iframe>

### Design files

Download the latest 3D print files (Kit v1.1) below. Print with STL or 3MF; use STEP or SolidWorks if you want to modify the design. You can find all files together as a zip file in the fiche *Build your own gripper*.

- Halberd connection plate: [STL](final_designs/bayonet_screw_connector_with_set_screw_gripper_connection.stl) | [STEP](final_designs/bayonet_screw_connector_with_set_screw_gripper_connection.STEP) | [SolidWorks](final_designs/bayonet_screw_connector_with_set_screw_gripper_connection.SLDPRT)
- Finger base: [STL](final_designs/base_v5.stl) | [STEP](final_designs/base_v5.STEP) | [3MF](final_designs/base_v5.3mf) | [SolidWorks](final_designs/base_v5.SLDPRT)
- Fingertip dovetail connector: [STL](final_designs/finger-v1-dovetail-connector.stl) | [STEP](final_designs/finger-v1-dovetail-connector.STEP) | [SolidWorks](final_designs/finger-v1-dovetail-connector.SLDPRT)
- Geared link: [STL](final_designs/geared_arm.stl) | [STEP](final_designs/geared_arm.STEP) | [SolidWorks](final_designs/geared_arm.SLDPRT)
- Non-geared link: [STL](final_designs/non_geared_link.stl) | [STEP](final_designs/non_geared_link.STEP) | [SolidWorks](final_designs/non_geared_link.SLDPRT)
- Finger link: [STL](final_designs/finger_link_v3.stl) | [STEP](final_designs/finger_link_v3.STEP) | [3MF](final_designs/finger_link_v3.3mf) | [SolidWorks](final_designs/finger_link_v3.SLDPRT)
- Gear (d10, Z1, m10): [STL](final_designs/spur_gear_large_d10_m1_z10.stl) | [STEP](final_designs/spur_gear_large_d10_m1_z10.STEP) | [SolidWorks](final_designs/spur_gear_large_d10_m1_z10.SLDPRT)
- Fingertip: [STL](final_designs/finger_extension_v3.stl) | [STEP](final_designs/finger_extension_v3.STEP) | [SolidWorks](final_designs/finger_extension_v3.SLDPRT)
- Sensor casing v4 (PLA): [STL](final_designs/sensor_sleeve_v4.stl) | [STEP](final_designs/sensor_sleeve_v4.STEP) | [SolidWorks](final_designs/sensor_sleeve_v4.SLDPRT)
- TPU cover for the sensor casing (TPU): [STL](final_designs/sensor_sleeve_v4_tpu_cover.stl) | [STEP](final_designs/sensor_sleeve_v4_tpu_cover.STEP)

### Step 1: Assemble the base of the finger

In this first step you assemble the base of the finger. For this you need the following parts:

- The Halberd connection plate
- The finger base
- The MG90s servo
- 4 M3 x 6 socket head cap screws
- 2 M2 x 6 socket head cap screws
- 1 M2.5 x 6 socket head cap screw
- Gear (d10, Z1, m10)

Use the four M3 x 6 socket head cap screws to attach the finger base to the Halberd connection plate. Attach the MG90s servo with the two M2 x 6 socket head cap screws.

Then attach the gear to the servo with the M2.5 x 6 socket head cap screw. The first time you screw the gear onto the servo, it can feel quite stiff. A 3D printer cannot fully print the fine shape of the servo horn. That is why the shape of the servo horn is pressed into the gear during the first assembly. If you like, you can use an M2.5 washer to spread the pressure on the gear better while tightening the screw.

[View this step in the interactive 3D assembly instructions](https://dwengo.org/static/assembly_viewer/#linkage/1)

<iframe width="560" height="315" src="https://www.youtube.com/embed/CiEqf8ez72c" title="Assembling the base of the finger" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

### Step 2: Assemble the linkage

Assemble the linkage as shown in the video. For this you need the following parts:

- The geared link
- The non-geared link
- The finger link
- 4 M3 lock nuts
- 4 M3 x 4 x 18 shoulder bolts

[View this step in the interactive 3D assembly instructions](https://dwengo.org/static/assembly_viewer/#linkage/5)

<iframe width="560" height="315" src="https://www.youtube.com/embed/A24OUgLWUS8" title="Assembling the linkage" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

### Step 3: Assemble the fingertip

Attach the fingertip to the finger as shown in the video. For this you need the following parts:

- The fingertip dovetail connector
- The fingertip
- The sensor module (optional): sensor board in the PLA sensor casing v4 with the TPU cover over the pressure sensor (see the fiche about the fingertip sensor module)
- An M5 x 8 socket head cap screw

[View this step in the interactive 3D assembly instructions](https://dwengo.org/static/assembly_viewer/#linkage/8)

<iframe width="560" height="315" src="https://www.youtube.com/embed/uiA6OOejIwo" title="Assembling the fingertip" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

### How it works

The MG90s servo turns the gear. Through the finger base, this rotating movement is passed on to the links of the parallelogram. As a result, the fingers move inwards at the same time to grab an object, or outwards to release it again. The links make sure that the fingers stay parallel while opening and closing.