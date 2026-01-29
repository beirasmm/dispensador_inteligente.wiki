En esta práctica se trasladó la arquitectura, a fin de reducir la dependencia de la nube pública a través del broker Mosquitto QTT (test.mosquitto.org) y se procedió a implementar un Cloudlet local a partir de la arquitectura planteada en la práctica anterior. 

Se desplegó un servidor  Mosquitto, en nuestro equipo local y se configuró para aceptar las conexiones externas por medio de un archivo _mosquitto.conf_ donde se define que el broker ignore la configuración por defecto y ejecutará los parámetros definidos en el archivo.  Adicionalmente se instaló una instancia local de Node-RED a la cual se trasladó la lógica previamente desarrollada de FlowFuse. Para ello, fue necesario modificar todos los mqtt in de cada uno de los nodos utilizados para la construcción del Smart Refill, ya que debía configurarse la dirección del broker que estaría recibiendo los mensajes, que en este caso seria la direccion IP de nuestros teléfonos celulares, aunque para las pruebas también funcionaba la red de internet del hogar. Es importante destacar, que fue necesario inhabilitar el Firewall de los equipos, ya que en algunos casos éste impedía la transmisión de los mensajes.

### Nodo IoT 1
![Flujo de NODE-RED Nodo IoT1](resources/flow_water_proximity.png)
![Dashboard de NODE-RED Nodo IoT1](resources/dashboard-nodo1.png)

### Nodo IoT 2
<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/a24fbabd-4cef-4671-82cb-54f25c198e1c" />
<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/c27a99b8-5314-4656-a245-868689c52b2f" />


### Nodo IoT 3
<img width="1225" height="755" alt="image" src="https://github.com/user-attachments/assets/b0f4c904-c0d1-4b49-8897-d1cf4d193f59" />
<img width="380" height="180" alt="image" src="https://github.com/user-attachments/assets/8e4a7d03-f3a2-43e3-9341-6818821845bb" />

