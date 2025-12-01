# Arquitectura de Cloud Computing

_Práctica 1_

## Diagrama de la arquitectura
![Diagrama del sistema](resources/Smartrefill.drawio.png)

## Descripción de la arquitectura

La arquitectura propuesta, esta organizada en varias capas y componentes trabajando de manera coordinada para poner a disposición un sistema IoT, capaz de captar información del entorno, procesarla en la nube y controlarla y visualizarla en tiempo real. Esta infraestructura se organiza de la siguiente manera

### 1.Capa IoT

En esta capa se encuentran todos los elementos físicos del sistema, encargados de capturar los datos y parte de la respuesta al entorno.

**Microcontrolador**
Encargado de coordinar la lectura de sensores y el control de los actuadores, el microcontrolador FireBeetle ESP32-S3, es un microcontrolador de bajo consumo y conectividad Wi-Fi. El cual posee diferentes opciones entre las que se encuentran:
* Obtener datos de los sensores conectados.
* Procesar y enviar información hacia la nube.
* Recibir comandos desde la nube para controlar actuadores.
* Gestionar la lógica local del dispensador.

**Sensores**
Para monitorizar el funcionamiento del Smartrefill, se intregran los siguientes sensores:
* Sensor de agua (Water Sensor): mide el nivel o presencia de líquido, útil para detectar cantidad restante u evitar derrames.
* Sensor infrarrojo para detección de obstáculos: implementado para detectar la  útil para presencia de manos o recipientes.
* Sensor de temperatura lineal: se propone dentro de la estructura para controlar la temperatura del agua a servir.
* Sensor óptico de proximidad: detecta objetos cercanos mediante luz infrarroja que posee.

**Actuadores**
Se propone el uso de una serie de actuadores, mencionados a continuación a fin de ejecutar acciones físicas, generalmente como respuesta a la lógica del sistema:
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