# Actividad de Refuerzo - Conectividad IoT

## Descripción general del diseño

El sistema IoT desarrollado y simulado en la aplicación _Packet Tracer_ está aplicado para un contexto de un invernadero que requiere la medición de ciertas variables como la humedad del suelo, la temperatura y la calidad del aire para activar ciertos actuadores como ventiladores y aspersores para regular las condiciones, para así lograr un ambiente óptimo en el invernadero. Teniendo en cuenta el contexto dado, se ha diseñado la estructura de la red para simularla en la aplicación de _Packet Tracer_, de forma que se ha automatizado el proceso de ventilación y riego de cultivos dentro del invernadero.

## Descripción del Diseño

### Selección de actuadores y sensores

Después de haber analizado todos los dispositivos disponibles en el simulador, se llegó a la conclusión de que el monitor de humedad, el detector de dióxido de carbono, termostato, el ventilador de techo y el aspersor eran los dispositivos más similares a los sensores necesarios para el sistema IoT.

### Selección de componentes de red

- **Home Gateway (DLC100):** Es el dispositivo encargado de gestionar la comunicación entre los dispositivos IoT.

- **Server MQTT:** Actúa como el Broker o Agente MQTT del sistema, es decir, que maneja la comunicación entre dispositivos IoT mediante el modelo de publicación y suscripción.
- **Laptop:** Se encarga de monitorear los dispositivos IoT, además de contener la configuración para encender o apagar los actuadores en función de los valores de los sensores.

### Direccionamiento IP

Para la configuración de las direcciones IP se ha utilizado el servicio DHCP ofrecido por el Home Gateway, de esta forma se asignaron de manera automática las direcciones IP de los dispositivos IoT y de la laptop. Para el servidor MQTT se ha decidido no utilizar el servicio DHCP con el fin de mantener una IP estática para el mismo, esto con el objetivo de realizar la configuración de clientes MQTT de forma sencilla, pues la próxima vez que se abriera la aplicación de Packet Tracer podría tener una dirección IP diferente, teniendo así que configurar la dirección del MQTT Broker desde cada "cliente" con una dirección distinta. 

Además, se realizó una configuración del protocolo MQTT, permitiendo explorar su funcionamiento entre los dispositivos IoT. Esto brinda una perspectiva sobre su posible aplicación en el desarrollo del sistema IoT de invernadero, donde su modelo de comunicación basado en publish-subscribe podría aportar beneficios en la gestión y transmisión de datos entre dispositivos.

### Condiciones para la activación de actuadores

Las condiciones de encendido y apagado de los actuadores se han realizado desde la aplicación _IoT Monitor_ de la laptop colocando valores experimentales de los sensores, es decir, que los valores observados en la siguiente imagen no representan los estándares apropiados para el crecimiento de cultivos en un invernadero. Para modificar los valores detectados por los sensores, se ha utilizado el apartado "Environment" del simulador para observar el comportamiento de los actuadores con los cambios de temperatura y de nivel de dióxido de carbono y de humedad.

![image](https://github.com/user-attachments/assets/6bb28247-784a-4b90-a36a-e9fc0e69d2fe)


##### **Fig 1.** Pestaña de condicionales de la aplicación _IoT Monitor_

## ¿Qué utilidad se le daría al protocolo MQTT?

El sistema de publicación y suscripción proporciona diversas ventajas en la comunicación del sistema a través de la gestión del tráfico de red, puesto que este protocolo permite crear numerosos "tópicos" en los que sólo se enviarán y recibirán los datos de relevancia, optimizando así el consumo de ancho de banda y reduciendo la carga de procesamiento. En el caso del sistema IoT en el invernadero, el protocolo MQTT se usaría para dividir el tráfico de datos en dos principales tópicos: uno encargado de la gestión de los ventiladores y otro encargado de gestionar los sistemas de riego, de forma que el tópico para los ventiladores sólo recibiría los datos sobre la temperatura y la calidad de aire, mientras que el otro tópico recibiría los datos de humedad del suelo, permitiendo así activar o desactivar los actuadores de forma eficiente.

### Tipo de Red

## Red de Área Local (LAN)

![image](https://github.com/user-attachments/assets/721d2b5c-dfb7-4e94-aee8-f6fe084a58b0)


#### **Fig. 2** Red simulada en Packet Tracer

El tipo de red observado en la anterior se clasifica como una red de área local debido a que todos los dispositivos están conectados a un mismo dispositivo, lo que quiere decir que es una topología en estrella teniendo como nodo central el Home Gateway, por otra parte, todos los dispositivos están conectados a la misma red, cuya dirección es 192.168.25.0/24.

### Protocolos Utilizados

- MQTT: Se define como "[...] _un protocolo de mensajería basado en estándares, o un conjunto de reglas, que se utiliza para la comunicación de un equipo a otro._" [1].
- DHCP: También llamado "[...] _El protocolo dinámico de configuración de host (DHCP) se utiliza para asignar dinámicamente direcciones de protocolo de Internet (IP) a cada host en la red de su organización._" [2].

## Proceso de validación
Para cada fase del desarrollo, como selección de componentes, implementación del protocolo MQTT y la activación de actuadores, se presentaron varios inconvenientes que trajeron consigo el retardo del proceso de desarrollo, para los cuales se les dedicó el tiempo necesario para analizar el origen del problema y las posibles alternativas para dar con un funcionamiento correcto y garantizar la conectividad de cada uno de los dispositivos presentes.

### Desafíos

- Desconocimiento de los componentes necesarios: En un principio es difícil establecer qué componentes son los necesarios para cumplir con un diseño óptimo y claro, teniendo en cuenta que no solo es encontrar aquellos ya establecidos para variables como puede ser la temperatura, sino también determinar aquellos que permitirán la conectividad entre dispositivos de forma correcta. Guías encontradas por medio de videos en la web sirvieron de gran apoyo para determinar los componentes necesarios y la ubicación de cada uno para colocarlos en el tablero de Cisco Packet Tracer y empezar con el proceso de desarrollo.
- Configuración del protocolo MQTT: Se tuvo mucha confusión al principio con la configuración inicial para este protocolo debido a que no ubicaba en qué opción del Home Gateway se encontraba, por lo cual retrasó mucho el desarrollo, teniendo en cuenta que se debía de implementar. Para ello se realizó una investigación para lograr encontrar una guía que nos proporcionara claridad con la implementación del protocolo MQTT, empleando un video tutorial que sirvió de ayuda para lograr esto.
- Problemas con los actuadores: Para el apartado de la conectividad de los actuadores, estos ralentizaron en gran medida el proceso de desarrollo del diseño en Cisco Packet Tracer debido a que no se activaban en ningún momento o presentaban un comportamiento extraño, lo cual en un inicio no implementó completamente, sino parcialmente, ya que el aspersor sí mostraba un funcionamiento óptimo, mientras que el ventilador presentó inconvenientes. Se notó que, al reemplazar los actuadores actuales por unos nuevos, realizando la configuración respectiva, mostraron un funcionamiento óptimo.

## Acta de Responsabilidad
Para la actividad de refuerzo basada en la conectividad IoT por medio de Cisco Packet Tracer, los integrantes del grupo se comprometieron a cumplir con sus respectivas tareas para lograr el desarrollo correcto y efectivo del diseño propuesto.

Por medio de la presente, los integrantes se reunieron para definir e investigar los requerimientos necesarios para el diseño de conectividad IoT basado en el proyecto para la asignatura. Un miembro se encargó de investigar guías o información de ayuda para establecer los componentes necesarios para el diseño, otro se encargó de ir plasmando el diseño en Cisco Packet Tracer mientras que otro integrante registraba la información del proceso de desarrollo. En este caso todos estaban al tanto del trabajo del otro, teniendo en cuenta principalmente que el funcionamiento fuese el deseado, teniendo en cuenta que se presentaron varios inconvenientes que retardaron el desarrollo.

Todos los miembros se comprometieron a realizar su respetiva tarea, así como a colaborar con los demás para estar al tanto de que el diseño realmente fuese correcto, llevando a cabo los ajustes pertinentes y realizando la respetiva redacción del presente informe.

## Referencias de apoyo

[1] "¿Qué es MQTT?", Amazon Web Services. [En línea]. Disponible en: https://aws.amazon.com/es/what-is/mqtt/.

[2] "¿Qué es DHCP? ¿Cómo funciona DHCP? ¿Por qué es importante?", Fortinet. [En línea]. Disponible en: https://www.fortinet.com/lat/resources/cyberglossary/dynamic-host-configuration-protocol-dhcp.