---
hruid: org_dwengo_gripit_vingertop_sensor_module
version: 1
language: en
title: "Fingertip sensor module"
description: "Information about the fingertip sensor module of a Gripit gripper."
keywords: ["fiche", "gripit", "gripper", "sensor", "fingertip", "electronics"]
educational_goals: [
    {source: Source, id: id}
]
copyright: dwengo
licence: dwengo
content_type: text/markdown
available: true
target_ages: [14, 15, 16, 17, 18]
difficulty: 1
estimated_time: 30
skos_concepts: [
    'http://ilearn.ilabt.imec.be/vocab/curr1/s-computers-en-systemen'
]
teacher_exclusive: false
---

<div class="dwengo_content">
    <h1 class="title">Fingertip sensor module</h1>
        <h2 class="subtitle">Measure force and distance with your robot finger</h2>
                <div style="font-size: 0;">
                        <div style="display: inline-block; width: calc(50% - 1rem); margin-right: 2rem; vertical-align: top; font-size: initial;">
                                <div class="info_item item">
                        <h3 class="info_item_title">The sensor module</h3>
                        <p class="info_item_content">
                                The fingertip sensor module contains a pressure sensor and a VL53L4CD time-of-flight distance sensor. The pressure sensor measures the force on the sensor surface. The distance sensor measures the distance to an object. This way, your gripper can feel when it grabs an object and how far away that object still is.
                        </p>
                        <img src="img/sensor_with_labels.png" alt="Top and bottom view of the fingertip sensor module with the pressure sensor, distance sensor and connector pins." title="Parts and connector pins of the fingertip sensor module"></img>
                        <img src="img/sensor_assembly_exploded_Beauty.png" alt="Exploded view of the fingertip sensor module in a fingertip casing." title="Structure of the fingertip sensor module"></img>
                                </div>
                                <div class="info_item item">
                        <h3 class="info_item_title">New casing with TPU cover</h3>
                        <p class="info_item_content">
                                From kit v1.1 onwards, the sensor board sits in a new casing (sensor casing v4). You print the casing in PLA (in the kit: maroon red). Over the pressure sensor, you click a soft, black cover that you print in TPU (Polymaker TPU90). The flexible cover protects the pressure sensor and spreads the force of the object over the sensor surface. The soft material also gives more grip.
                        </p>
                        <ol class="info_item_content">
                                <li>Slide the sensor board into the PLA sensor casing.</li>
                                <li>Click the TPU cover over the pressure sensor on the casing.</li>
                                <li>Attach the sensor module to the fingertip.</li>
                        </ol>
                        <img src="img/sensormodule_explosie.png" alt="Exploded view of the sensor module: TPU cover, PLA sensor casing and sensor board." title="Sensor module with TPU cover (kit v1.1)" width="300"></img>
                        <p class="info_item_content">
                                Design files:
                        </p>
                        <ul class="info_item_content">
                                <li>Sensor casing v4 (PLA): <a href="PLACEHOLDER/Kit_v1.1/06_vingertopsensor/STL/sensor_sleeve_v4.stl" target="_blank" rel="noopener noreferrer">STL</a> | <a href="PLACEHOLDER/Kit_v1.1/06_vingertopsensor/STEP/sensor_sleeve_v4.STEP" target="_blank" rel="noopener noreferrer">STEP</a> | <a href="PLACEHOLDER/Kit_v1.1/06_vingertopsensor/SLDPRT/sensor_sleeve_v4.SLDPRT" target="_blank" rel="noopener noreferrer">SolidWorks</a></li>
                                <li>TPU cover (TPU): <a href="PLACEHOLDER/Kit_v1.1/06_vingertopsensor/STL/sensor_sleeve_v4_tpu_cover.stl" target="_blank" rel="noopener noreferrer">STL</a> | <a href="PLACEHOLDER/Kit_v1.1/06_vingertopsensor/STEP/sensor_sleeve_v4_tpu_cover.STEP" target="_blank" rel="noopener noreferrer">STEP</a></li>
                        </ul>
                        <p class="info_item_content"><a href="https://dwengo.org/assemblyviewer/#linkage/10" target="_blank" rel="noopener noreferrer">View the assembly of the sensor module in the interactive 3D assembly instructions</a></p>
                                </div>
                        </div>
                        <div style="display: inline-block; width: calc(50% - 1rem); vertical-align: top; font-size: initial;">
                                <div class="info_item item">
                        <h3 class="info_item_title">Connect the sensor module</h3>
                        <p class="info_item_content">
                                Connect the sensor module to the Halberd according to the table below. The distance sensor uses the I2C connection via SDA and SCL. The pressure sensor sends its measured value through an analog input.
                        </p>
                        <div class="dwengo_content table_container">
                                <table>
                                        <tr>
                                                <th>Pin on the sensor module</th>
                                                <th>Pin on the Halberd</th>
                                                <th>Function</th>
                                        </tr>
                                        <tr><td>3.3V</td><td>3.3V</td><td>Power supply</td></tr>
                                        <tr><td>GND</td><td>GND</td><td>Ground</td></tr>
                                        <tr><td>SDA</td><td>D16</td><td>I2C data for the distance sensor</td></tr>
                                        <tr><td>SCL</td><td>D15</td><td>I2C clock for the distance sensor</td></tr>
                                        <tr><td>Pres_out</td><td>A0</td><td>Analog measured value of the pressure sensor</td></tr>
                                </table>
                        </div>
                                </div>
                        </div>
                        <img src="img/halberd_board_top_connector.png" alt="Connectors on the Halberd board" title="Connectors on the Halberd board"></img>
                </div>
        <div class="info_item item">
                        <h3 class="info_item_title">Reading the measured values</h3>
                        <p class="info_item_content">
                                The program reads the voltage of the pressure sensor and the distance from the VL53L4CD sensor in millimetres. Then, in every loop, it sends both values to the computer through the serial connection. Each line contains the values separated by a semicolon: first the pressure measurement, then the distance.
                        </p>
                        <div class="dwengo-content dwengo-code-simulator">
                                <pre>
<code class="language-cpp" data-filename="vingertop_sensor_module.cpp">

/*
With this example, you can read the sensors on the Halberd fingertip sensor module:
- force on the sensor surface (an analog value between 0 and 1024), and
- the measurement of the VL53L4CD time-of-flight distance sensor.

Wiring:
- Sensor module SDA -> Halberd SDA (pin D16).
- Sensor module SCL -> Halberd SCL (pin D15).
- Force sensor output (Pres_out) -> Halberd A0.
The data is sent to the computer via serial communication (baud rate = 9600)
 */


#include <HalberdGripperSensor.h>
#include <Arduino.h>



HalberdGripperSensor sensorsWire(PIN_A0, Wire);
HalberdGripperSensor* sensors = nullptr;



const char* activeBusName = "none";
const bool kEnableSensorDebug = false;



void setup() {

        // Set the LED pins as outputs.
        pinMode(LED_GREEN, OUTPUT);
        pinMode(LED_RED, OUTPUT);
        pinMode(LED_BLUE, OUTPUT);

        // Start serial communication.
        Serial.begin(9600);

        // Turn the LEDs off.
        digitalWrite(LED_GREEN, LOW);
        digitalWrite(LED_RED, LOW);
        digitalWrite(LED_BLUE, LOW);

        while (!Serial) {
            delay(10);
            // Blink the red LED as long as there is no connection.
            digitalWrite(LED_RED, millis() % 500 < 250 ? HIGH : LOW);
        }

        sensorsWire.setDebugOutput(kEnableSensorDebug);
        // Optional tuning APIs:
        sensorsWire.setRangeTimingMs(10, 0);   // faster updates, less averaging
        // sensorsWire.setDistanceOffsetMm(-3);    // close-range calibration offset

        if (sensorsWire.begin()) {
            sensors = &sensorsWire;
        }

        // Check whether the sensor was found.
        if (sensors == nullptr) {
            digitalWrite(LED_GREEN, LOW);
            digitalWrite(LED_RED, HIGH);
            digitalWrite(LED_BLUE, LOW);
            Serial.println("VL53L4CD time-of-flight sensor not found, check wiring!");
        } else {
            digitalWrite(LED_GREEN, HIGH);
            digitalWrite(LED_RED, LOW);
            digitalWrite(LED_BLUE, LOW);
            Serial.print("VL53L4CD detected on ");
            Serial.println(".");
        }
}


void loop() {

        if (sensors == nullptr) {
            delay(250);
            return;
        }

        // Read the force on the pressure sensor.
        float pressureVolts = sensors->readPressureVoltage();

        // Read the distance from the ToF sensor.
        uint16_t distanceMm;
        if (!sensors->readDistance(distanceMm)) {
            distanceMm = -1;
        }

        // Send the values to the computer.
        Serial.print(pressureVolts, 3);
        Serial.print(";");
        Serial.println(distanceMm);

        // Blink the blue LED.
        digitalWrite(LED_BLUE, HIGH);
        delay(100);
        digitalWrite(LED_BLUE, LOW);
        delay(100);

        delay(10);
}


</code>
                                </pre>
                        </div>
                </div>
        <div class="items">
                <div class="info_item item">
                        <h3 class="info_item_title">View the values in the serial monitor</h3>
                        <p class="info_item_content">
                                Upload the program and open <a href="https://serialmonitor.org/" target="_blank" rel="noopener noreferrer">serialmonitor.org</a>. When connecting, choose the device <strong>TinyUSB Serial Device</strong> and set the baud rate to 9600. After connecting, the pressure and distance values appear in the serial monitor.
                        </p>
                </div>
        </div>
</div>