# Arquitectura de Cloud Computing

_Práctica 1_

## Diagrama de la arquitectura
<img width="722" height="1000# " alt="Smartrefill drawio" src="https://github.com/user-attachments/assets/79e14035-7764-446b-a065-2d5fe52da2d0" />


## Descripción de la arquitectura

La arquitectura propuesta, esta organizada en varias capas y componentes trabajando de manera coordinada para poner a disposición un sistema IoT, capaz de captar información del entorno, procesarla en la nube y controlarla y visualizarla en tiempo real. Esta infraestructura se organiza de la siguiente manera

### 1.Capa IoT
En esta capa se encuentran todos los elementos físicos del sistema, encargados de capturar los datos y parte de la respuesta al entorno.

**Microcontrolador:** encargado de coordinar la lectura de sensores y el control de los actuadores, el microcontrolador FireBeetle ESP32-S3, es un microcontrolador de bajo consumo y conectividad Wi-Fi. El cual posee diferentes opciones entre las que se encuentran:
* Obtener datos de los sensores conectados.
* Procesar y enviar información hacia la nube.
* Recibir comandos desde la nube para controlar actuadores.
* Gestionar la lógica local del dispensador.

**Sensores:** para monitorizar el funcionamiento del Smartrefill, se intregran los siguientes sensores:
* Sensor de agua (Water Sensor): mide el nivel o presencia de líquido, útil para detectar cantidad restante u evitar derrames.
* Sensor infrarrojo para detección de obstáculos: implementado para detectar la  útil para presencia de manos o recipientes.
* Sensor de temperatura lineal: se propone dentro de la estructura para controlar la temperatura del agua a servir.
* Sensor óptico de proximidad: detecta objetos cercanos mediante luz infrarroja que posee.

**Actuadores:** se propone el uso de una serie de actuadores, mencionados a continuación a fin de ejecutar acciones físicas, generalmente como respuesta a la lógica del sistema:
* RGB LED Module: proporciona señales luminosas para indicar el estado del dispensador.
* Pantalla LCD: muestra al usuario final la temperatura del agua, disponibilidad del vital liquido y temperatura ambiente, estado del dispensador, en modo ahorro o si esta en servicio de mantenimiento.
* Servo Motor: permite accionar mecanismos físicos del dispensador, en este caso en especifico la apertura y cierre del flujo de agua.
* Zumbador pasivo: genera alertas acústicas, por ejemplo al servir el agua, al finalizar, si ocurre algún error.

### 2. Gateway de Comunicación
El microcontrolador se comunica mediante Wi-Fi con un router que actúa como gateway hacia Internet. Su función es:
* Permitir que el ESP32-S3 transmita datos hacia la nube.
* Recibir desde la nube instrucciones destinadas al hardware.
Es el punto de enlace entre la red local del dispositivo y los servicios remotos.

### 3. Internet
La red de Internet actúa como medio de transporte para los datos enviados desde los nodos IoT hacia la plataforma en la nube, y para devolver comandos desde la nube hacia los dispositivos.

### 4. Capa Cloud
Representa el entorno donde se ejecutan los servicios de procesamiento, integración y visualización del sistema IoT.
Los servicios principales son:

**IoT Services**
* Gestión de telemetría recibida desde los sensores.
* Integración con servicios externos como APIs.
* Servicios de control hacia los actuadores.

**Manage Software**
Encargado de:
* Almacenamiento de datos.
* Lógica de control y automatización.
* Interfaces de usuario, dashboards.

**Integración con servicios externos**
La arquitectura contempla la conexión con OpenWeather API para obtener datos meteorológicos. Esta información puede emplearse para complementar la lógica del sistema (por ejemplo, modo ahorro, previsión de temperatura, etc.).

### 5. Usuarios finales
Los usuarios acceden al sistema desde dispositivos como smartphones, tablets u ordenadores portátiles. A través de interfaces gráficas construidas pueden:

* Visualizar niveles de agua, alertas, temperatura u otros parámetros.
* Controlar el dispensador de manera remota.
* Consultar historial de datos o estadísticas.

El flujo de comunicación usuario → nube → microcontrolador → sensores/actuadores permite una interacción completa y bidireccional.

## Implementación de la arquitectura
Se implementa una arquitectura donde se integra la capa de los sensores y actuadores con la capa de Cloud, mediante el uso de un broker MQTT público, donde adicionalmente se pone a disposición un dashboard y se integran los datos obtenidos a través del uso de la api Open Weather Map.

<img width="1100" height="500" alt="flowfuse" src="https://github.com/user-attachments/assets/1eda8ab9-8325-4cfd-a291-9474568a1437" />

### Capa de Nodos IoT y Conexión 
La capa de los sensores se simuló utilizando cuatro flujos principales, que representan sensores configurados para publicar datos. Aunque el requisito original indicaba simulación con MyDevices, se procedieron a crear los flujos (nombrados Water Sensor, Proximity, Obstacle, Temperature) usando nodos inject y  function para simular la publicación de datos.

La clave de la arquitectura es la conexión a un Broker MQTT, cuya configuración se llevo a cabo a través de los nodos de simulación de sensores:

* Sensores Virtuales: Se utilizaron flujos para simular los sensores de _Agua_, _Proximidad_, _Obstáculo_ y _Temperatura_. Los datos generados se envían a nodos de procesamiento o visualización.

  * Flujos de Inyección: Los nodos de la izquierda (Water Sensor timestamp, Proximity timestamp, Obstacle timestamp, Temperature timestamp) actúan como el disparador (inject node) para simular la periodicidad de las lecturas.

  * Procesamiento/Simulación: Los nodos Sim Water, Sim ALS Proximity, Sim Obstacle, y Sim Temperature actúan como nodos de función (function node) que generan o dan formato a los datos, simulando un payload de MQTT y los publican en topics internos.


* Integración entre Capas (MQTT): Los flujos _metrics/WaterSensor_, _metrics/Proximity_, _metrics/Obstacle_, y _metrics/Temperature_ son nodos de entrada que se suscriben a los topics definidos por los sensores virtuales, representando la recepción de datos desde el Broker MQTT público  y conectados a una salida que construye los dashboards.
    * Topic Único: Se utilizan topics específicos para cada sensor (e.g., metrics/WaterSensor) para garantizar el aislamiento de datos.

### Integración de Datos de Open Weather Map 
Se integró un servicio externo de API, para obtener datos meteorológicos llamada Open Weather Map.

* Recepción de Datos: el flujo comienza con el nodo Santiago de Compostela, el cual ha sido configurado con dicha ubicación.
* Procesamiento: El nodo _Format Weather_, que es un nodo función configurado para gestionar los datos obtenidos por medio de la respuesta JSON de la API (temperatura, humedad, cielo/clima) para prepararlos para la visualización.
* Salida: Los datos limpios se distribuyen a los nodos de Dashboard (text nodes) etiquetados como Temperatura (°C), Humedad (%), y Cielo.

### Visualización y Dashboard 
Se creó un Dashboard funcional utilizando los nodos de Dashboard 2.0 para la visualización de los datos de los sensores y la API externa.

* Configuración del Dashboard: El panel lateral derecho muestra la estructura del Dashboard, organizada en una sola página (Home) con múltiples Grupos, estos grupos de definieron para cada uno de los sensores a fin de mantener la organización

* Visualización de Sensores (Gráficos):
Los cuatro flujos de sensores principales (Water, Proximity, Obstacle, Temperature) están conectados a Gráficos (chart nodes) para mostrar el historial de lecturas en tiempo real. Obteniendo como resultado un dashboard así:

<img width="1916" height="800" alt="dashboard-flowfuse" src="https://github.com/user-attachments/assets/1609af79-d5ee-4dfc-b9f7-50be617059c5" />

* Water Sensor: Un gráfico de línea con lecturas variables.
* Proximity Sensor: Un gráfico de línea con datos de proximidad.
* Obstacle Detection Sensor: Un gráfico de barras binario (0 o 1) para indicar la detección de un obstáculo.
* Temperature Sensor: Un gráfico de línea que muestra las fluctuaciones de temperatura.

**Visualización de Open Weather Map:**
Los datos meteorológicos procesados se muestran en un Grupo separado (Tiempo en Santiago de Compostela), que se observa en el dasboard como una sección horizontal separada que muestra la temperatura, estado del cielo y humedad actual de Santiago de Compostela.




