Para el estudio y comprensión de cómo funciona el modelo descentralizado de **fog computing**, se llevaron a cabo los siguientes pasos:
Se utilizó una Raspberry Pi 5 , en la cual se instalaron Mosquitto y Node-RED, para que la Raspberry ejerciera de intermediario local entre los sensores que conforman el SmartRefill y la infraestructura en el Cloudlet. Infraestructura: Se instalaron Mosquitto y Node-RED directamente en la Raspberry Pi 5.

 El nodo Fog gestiona la recepción de mensajes MQTT de los sensores de SmartRefill, se añade una interfaz para el control de la válvula y las alertas sonoras, si se da el caso del desbordamiento del sensor del agua.  No obstante, se configura la redundancia y la tolerancia a fallos al implementar una jerarquía de comunicación, en la que en el caso de que la Rasperry Pi no se encuentra disponible, los datos de igual manera se remitirán al CLoudlet, es decir que estos no se perderán.

Para ello se configuraría la Raspberry Pi con una IP Fija brindada por el hotspot y se determinó que el cloudlet tendría la IP proporcionada por el router del hogar y se procedió a comprobar que al apagar la Raspberry Pi, la gestión de los datos pasa a manos del Cloudlet, brindando la tolerancia a fallos y la pérdida de información



### Nodo IoT 1

### Nodo IoT 2
<img width="1640" height="700" alt="image" src="https://github.com/user-attachments/assets/b3965bfc-405c-4e75-b389-a10c092d7f67" />
<img width="1098" height="623" alt="image" src="https://github.com/user-attachments/assets/3354f2a9-98aa-48fe-81a3-d2260491019a" />


### Nodo IoT 3