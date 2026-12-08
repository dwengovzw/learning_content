---
hruid: org_dwengo_gripit_vingertop_sensor_module
version: 1
language: nl
title: "Vingertopsensormodule"
description: "Informatie over de vingertopsensormodule van een Gripit-grijper."
keywords: ["fiche", "gripit", "grijper", "sensor", "vingertop", "elektronica"]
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
    <h1 class="title">Vingertopsensormodule</h1>
        <h2 class="subtitle">Meet kracht en afstand met je robotvinger</h2>
                <div style="font-size: 0;">
                        <div style="display: inline-block; width: calc(50% - 1rem); margin-right: 2rem; vertical-align: top; font-size: initial;">
                                <div class="info_item item">
                        <h3 class="info_item_title">De sensormodule</h3>
                        <p class="info_item_content">
                                De vingertopsensormodule bevat een druksensor en een VL53L4CD time-of-flight-afstandssensor. De druksensor meet de kracht op het sensoroppervlak. De afstandssensor meet de afstand tot een voorwerp. Zo kan je grijper voelen wanneer hij een voorwerp vastneemt en hoe ver dat voorwerp nog verwijderd is.
                        </p>
                        <img src="img/sensor_with_labels.png" alt="Boven- en onderaanzicht van de vingertopsensormodule met de druksensor, afstandssensor en connectorpinnen." title="Onderdelen en connectorpinnen van de vingertopsensormodule"></img>
                        <img src="img/sensor_assembly_exploded_Beauty.png" alt="Explosietekening van de vingertopsensormodule in een vingertopbehuizing." title="Opbouw van de vingertopsensormodule"></img>
                                </div>
                                <div class="info_item item">
                        <h3 class="info_item_title">Nieuwe behuizing met TPU-kapje</h3>
                        <p class="info_item_content">
                                Vanaf kit v1.1 zit de sensorprint in een nieuwe behuizing (sensorbehuizing v4). De behuizing print je in PLA (in de kit: bordeauxrood). Over de druksensor klik je een zacht, zwart kapje dat je in TPU print (Polymaker TPU90). Het flexibele kapje beschermt de druksensor en verdeelt de kracht van het voorwerp over het sensoroppervlak. Bovendien zorgt het zachte materiaal voor meer grip.
                        </p>
                        <ol class="info_item_content">
                                <li>Schuif de sensorprint in de PLA-sensorbehuizing.</li>
                                <li>Klik het TPU-kapje over de druksensor op de behuizing.</li>
                                <li>Bevestig de sensormodule op de vingertop.</li>
                        </ol>
                        <img src="img/sensormodule_explosie.png" alt="Uit elkaar getoonde sensormodule: TPU-kapje, PLA-sensorbehuizing en sensorprint." title="Sensormodule met TPU-kapje (kit v1.1)" width="300"></img>
                        <p class="info_item_content">
                                Ontwerpbestanden:
                        </p>
                        <ul class="info_item_content">
                                <li>Sensorbehuizing v4 (PLA): <a href="PLACEHOLDER/Kit_v1.1/06_vingertopsensor/STL/sensor_sleeve_v4.stl" target="_blank" rel="noopener noreferrer">STL</a> | <a href="PLACEHOLDER/Kit_v1.1/06_vingertopsensor/STEP/sensor_sleeve_v4.STEP" target="_blank" rel="noopener noreferrer">STEP</a> | <a href="PLACEHOLDER/Kit_v1.1/06_vingertopsensor/SLDPRT/sensor_sleeve_v4.SLDPRT" target="_blank" rel="noopener noreferrer">SolidWorks</a></li>
                                <li>TPU-kapje (TPU): <a href="PLACEHOLDER/Kit_v1.1/06_vingertopsensor/STL/sensor_sleeve_v4_tpu_cover.stl" target="_blank" rel="noopener noreferrer">STL</a> | <a href="PLACEHOLDER/Kit_v1.1/06_vingertopsensor/STEP/sensor_sleeve_v4_tpu_cover.STEP" target="_blank" rel="noopener noreferrer">STEP</a></li>
                        </ul>
                        <p class="info_item_content"><a href="https://dwengo.org/assemblyviewer/#linkage/10" target="_blank" rel="noopener noreferrer">Bekijk de montage van de sensormodule in de interactieve 3D-bouwinstructie</a></p>
                                </div>
                        </div>
                        <div style="display: inline-block; width: calc(50% - 1rem); vertical-align: top; font-size: initial;">
                                <div class="info_item item">
                        <h3 class="info_item_title">Sluit de sensormodule aan</h3>
                        <p class="info_item_content">
                                Verbind de sensormodule met de Halberd volgens onderstaande tabel. De afstandssensor gebruikt de I2C-verbinding via SDA en SCL. De druksensor geeft zijn meetwaarde door via een analoge ingang.
                        </p>
                        <div class="dwengo_content table_container">
                                <table>
                                        <tr>
                                                <th>Pin op de sensormodule</th>
                                                <th>Pin op de Halberd</th>
                                                <th>Functie</th>
                                        </tr>
                                        <tr><td>3.3V</td><td>3.3V</td><td>Voeding</td></tr>
                                        <tr><td>GND</td><td>GND</td><td>Massa</td></tr>
                                        <tr><td>SDA</td><td>D16</td><td>I2C-data voor de afstandssensor</td></tr>
                                        <tr><td>SCL</td><td>D15</td><td>I2C-klok voor de afstandssensor</td></tr>
                                        <tr><td>Pres_out</td><td>A0</td><td>Analoge meetwaarde van de druksensor</td></tr>
                                </table>
                        </div>
                                </div>
                        </div>
                        <img src="img/halberd_board_top_connector.png" alt="Connectoren op het Halberd bord" title="Connectoren op het Halberd bord"></img>
                </div>
        <div class="info_item item">
                        <h3 class="info_item_title">Meetwaarden uitlezen</h3>
                        <p class="info_item_content">
                                Het programma leest de spanning van de druksensor en de afstand van de VL53L4CD-sensor in millimeters. Daarna stuurt het beide waarden in elke lus via de seriële verbinding naar de computer. De waarden staan op elke regel, gescheiden door een puntkomma: eerst de drukmeting, daarna de afstand.
                        </p>
                        <div class="dwengo-content dwengo-code-simulator">
                                <pre>
<code class="language-cpp" data-filename="vingertop_sensor_module.cpp">

/*
Met dit voorbeeld kun je de sensoren op de Halberd-vingertopsensormodule uitlezen:
- kracht op het sensoroppervlak (een analoge waarde tussen 0 en 1024), en
- de meting van de VL53L4CD time-of-flight afstandssensor.

Bedrading:
- Sensormodule SDA -> Halberd SDA (pin D16).
- Sensormodule SCL -> Halberd SCL (pin D15).
- Uitvoer krachtsensor (Pres_out) -> Halberd A0.
De gegevens worden via seriële communicatie naar de computer verstuurd (baud rate = 9600)
 */


#include <HalberdGripperSensor.h>
#include <Arduino.h>



HalberdGripperSensor sensorsWire(PIN_A0, Wire);
HalberdGripperSensor* sensors = nullptr;



const char* activeBusName = "none";
const bool kEnableSensorDebug = false;



void setup() {

        // Stel LED pinnen in als uitvoer.
        pinMode(LED_GREEN, OUTPUT);
        pinMode(LED_RED, OUTPUT);
        pinMode(LED_BLUE, OUTPUT);

        // Start de seriële communicatie.
        Serial.begin(9600);

        // Zet leds uit.
        digitalWrite(LED_GREEN, LOW);
        digitalWrite(LED_RED, LOW);
        digitalWrite(LED_BLUE, LOW);

        while (!Serial) {
            delay(10);
            // Knipper de rode led zolang er geen verbinding is.
            digitalWrite(LED_RED, millis() % 500 < 250 ? HIGH : LOW);
        }

        sensorsWire.setDebugOutput(kEnableSensorDebug);
        // Optional tuning APIs:
        sensorsWire.setRangeTimingMs(10, 0);   // faster updates, less averaging
        // sensorsWire.setDistanceOffsetMm(-3);    // close-range calibration offset

        if (sensorsWire.begin()) {
            sensors = &sensorsWire;
        }

        // Controleer of de sensor gevonden is.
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

        // Lees de kracht op de druksensor.
        float pressureVolts = sensors->readPressureVoltage();

        // Lees de afstand van de ToF-sensor.
        uint16_t distanceMm;
        if (!sensors->readDistance(distanceMm)) {
            distanceMm = -1;
        }

        // Stuur de waarden naar de computer.
        Serial.print(pressureVolts, 3);
        Serial.print(";");
        Serial.println(distanceMm);

        // Knipper met de blauwe led.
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
                        <h3 class="info_item_title">Bekijk de waarden in de seriële monitor</h3>
                        <p class="info_item_content">
                                Upload het programma en open <a href="https://serialmonitor.org/" target="_blank" rel="noopener noreferrer">serialmonitor.org</a>. Kies bij het verbinden het apparaat <strong>TinyUSB Serial Device</strong> en stel de baud rate in op 9600. Na het verbinden verschijnen de druk- en afstandswaarden in de seriële monitor.
                        </p>
                </div>
        </div>
</div>