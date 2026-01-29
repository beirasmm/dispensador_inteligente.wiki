# Hardware

## Descripción general
En esta sección se documenta el diseño, construcción y puesta en funcionamiento
del hardware de los nodos IoT del proyecto.  
Se incluyen los modelos realizados con **Fritzing**, la construcción física de los nodos,
la conexión mediante **MQTT** con **Node-RED en FlowFuse** y el control de actuadores
desde un dashboard remoto.


## 1. Diseño de los nodos IoT con Fritzing

### Nodo IoT 1
**Componentes principales:**
- ESP32-S3 Firebeetle 2
- ALS Proximity Sensor
- Passive Buzzer
- LED integrado

**Esquemas de Fritzing**

![Breadboard-nodo1](resources/breadboard-nodo1.png)

![Schematics-nodo1](resources/schematics-nodo1.png)

![PCB-nodo1](resources/pcb-nodo1.png)

### Nodo IoT 2
* ESP32-S3 Firebeetle 2
* Infrared Obstacle Avoidance Sensor
* 9G Servo Motor (SG90)


**Esquemas de Fritzing**

<img width="1500" height="650" alt="Placa_pruebas" src="https://github.com/user-attachments/assets/71a8529b-a14b-4859-b65e-ca40fa840f43" />

![Untitled Sketch_esquemático](https://github.com/user-attachments/assets/46a8b813-e4c4-4100-b22b-d00d2ee8e353)

![Untitled Sketch_pcb](https://github.com/user-attachments/assets/5404b8e3-eb01-49ae-bd1d-6840ece7d3c7)

### Nodo IoT 3
* ESP32-S3 Firebeetle 2
* LM35 Linear Temperature Sensor
* Keyestudio 0802 LCD module

**Esquemas de Fritzing**

<img width="1486" height="824" alt="febded793819c0a298f31e95c686759c" src="https://github.com/user-attachments/assets/278dda05-587d-4c5d-a620-32146ca20e02" />
<img width="1530" height="759" alt="8ab134e549173240ac025bc121f4e5da" src="https://github.com/user-attachments/assets/9c9c7f3f-fd7b-4af9-99eb-a477b6a5fe14" />
<img width="1915" height="1054" alt="598505bc346eea2097a7fae313858754" src="https://github.com/user-attachments/assets/b79ba741-341e-49e7-96f2-a35729d7fdeb" />



## 2. Montaje del hardware
El montaje se realizó siguiendo los esquemas diseñados en Fritzing.

![Construcción Nodo IoT1](resources/montaje_water_proximity.jpg)

![Construccion Nodo IoT2](https://github.com/user-attachments/assets/5f1d6a51-a370-4811-920f-c11e68456535)



## 3. Conexión de los nodos IoT con Node-RED mediante MQTT
![Flujo de NODE-RED Nodo IoT1](resources/flow_water_proximity.png)
<img width="1587" height="784" alt="image" src="https://github.com/user-attachments/assets/d553ef58-4620-41d8-8912-385c048dd36e" />

<img width="936" height="512" alt="image" src="https://github.com/user-attachments/assets/e0c38aea-1cee-4f1f-bd5b-840bb8a4372a" />

