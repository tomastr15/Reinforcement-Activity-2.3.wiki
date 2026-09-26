# Diseño del componente de conectividad

**Contenido**
1. [Proceso y beneficio de la conectividad](#1-proceso-y-beneficio-de-la-conectividad)
2. [El nodo de monitoreo](#2-el-nodo-de-monitoreo)
3. [Sitios de despliegue](#3-sitios-de-despliegue)
4. [Tipo de red](#4-tipo-de-red)
5. [Protocolos de red para IoT](#5-protocolos-de-red-para-iot)
6. [Implementación de MQTT](#6-implementación-de-mqtt)
7. [Ecosistema IoT completo](#7-ecosistema-iot-completo)

## 1. Proceso y beneficio de la conectividad

Se monitorea la disponibilidad de agua en los embalses que abastecen a la región de Sabana Centro, con el fin de detectar a tiempo bajas peligrosas de nivel y comprender la causa de estos, teniendo en cuenta el contexto del fenómeno de El Niño. El dispositivo inicial ya resolvía la alerta local, pero no se contaba con ninguna forma de comparar información entre embalses, de forma que no quedaba un histórico centralizado y las autoridades debían estar presencialmente para enterarse de las alertas.

Al convertir la solución en una red inalámbrica de sensores, se obtienen alertas regionales remotas en tiempo real, comparación entre embalses, un histórico centralizado en la nube y balance hídrico, que permite entender por qué bajan los niveles de los embalses. 

## 2. El nodo de monitoreo

### 2.1 Hardware

Todos los nodos son el mismo dispositivo replicado, compuestos por: 

| Bloque | Componente | Función |
|---|---|---|
| Procesamiento | ESP32 DevKit | Lectura de sensores, lógica de fusión y estados de alerta |
| Nivel | HC-SR04 (ultrasónico) | Altura de la lámina de agua |
| Caudal | YF-S201 | Caudal en tubería |
| Temperatura y humedad | DHT22 | Variables meteorológicas |
| Radiación | LDR calibrado a W/m² | Entrada del cálculo de evaporación |
| Presión atmosférica | BMP280 | Entrada del cálculo de evaporación |
| Alarma local | LCD, LEDs, buzzer | Notificación in situ |
| Conectividad | Módulo LoRa SX1276 (banda ISM de 915 MHz) | Enlace inalámbrico hacia el gateway |

### 2.2 Roles del nodo

Cada nodo se configura con un rol que define cómo se interpreta cada sensor:
| | Nodo de presa | Nodo de cola |
|---|---|---|
| Ubicación | Muro o torre de captación del embalse | En el río, justo antes de entrar al embalse |
| HC-SR04 | Nivel del embalse | Nivel del río, convertido a caudal afluente mediante una curva de gasto (relación nivel–caudal obtenida con aforos) |
| YF-S201 | Caudal de la captación hacia el acueducto (tubería) | No se usa |
| Meteorología | Evaporación desde el espejo de agua | Condiciones de la cuenca que alimenta el embalse |
| Alerta principal | Nivel del embalse bajo | Caudal afluente bajo (el río se está secando) |

## 3. Sitios de despliegue

### 3.1 Razón de escoger embalses

Se escogieron embalses puesto que el espejo de agua queda expuesto y todas las variables del nodo resultan siendo relevantes, a diferencia de tanques cubiertos donde la radiación y la evaporación casi no afectan.

Se escogieron tres embalses del Sistema Agregado Norte, que regulan el río Bogotá antes de su captación en la planta Tibitoc.

| Embalse | Municipio | Operador | Nodos |
|---|---|---|---|
| Neusa | Cogua / Tausa | CAR | Presa + cola |
| Sisga | Chocontá | CAR | Presa + cola |
| Tominé | Sesquilé / Guatavita | Empresa de Energía de Bogotá | Presa + cola |

Sisga y Tominé están geográficamente por fuera de la región de Sabana Centro, pero su agua llega a la provincia a través del río Bogotá y la planta de tratamiento Tibitoc.

### 3.2 Escalabilidad

En este sistema, agregar un nuevo punto (Como el embalse Aposentos o la bocatoma de Tibitoc) consiste simplemente en instalar otra unidad del mismo dispositivo con su identificador y sus tópicos. La plataforma no requeriría cambios, puesto que se suscribe con comodines (Sección 6).

## 4. Tipo de red

### 4.1 Comparación

| Criterio | PAN (BLE, Zigbee) | WLAN (Wi-Fi) | LPWAN (LoRaWAN, NB-IoT) |
|---|---|---|---|
| Alcance típico | BLE: menos de 100 m · Zigbee: 25 m en interiores y 60 m en exteriores por salto (la malla lo extiende) | Menos de 15 m en interiores; hasta unos cientos de metros en exteriores con línea de vista | LoRaWAN: 2–5 km en zona urbana, hasta ~15 km en zona abierta · NB-IoT: la cobertura de la estación base del operador |
| Tasa de datos | BLE: 1–2 Mbps · Zigbee: hasta 250 kbps | De Mbps a Gbps, según el estándar | LoRaWAN: menos de 50 kbps · NB-IoT: menos de 250 kbps |
| Consumo de energía | Muy bajo (BLE) a bajo (Zigbee) | Alto | Muy bajo (LoRaWAN) a bajo (NB-IoT) |
| Topología e infraestructura | Estrella (BLE) o malla (Zigbee), nodos cercanos entre sí | Punto de acceso cercano | LoRaWAN: gateway propio que atiende muchos nodos · NB-IoT: red del operador celular, con SIM y plan de datos por nodo |
| Ajuste a este proyecto | Alcance insuficiente para distancias de kilómetros | Consumo alto y sin infraestructura en la cola del embalse | **Adecuado** |

*Los alcances en la realidad dependen del entorno, por lo que varían entre fuentes. De igual forma, la relación entre tecnologías se mantiene. Se tomaron los valores del estudio "Reducing Communication Overhead in the IoT-Edge-Cloud Continuum: A Survey on Protocols and Data Reduction Strategies" (arXiv:2404.19492)*

### 4.2 Decisión del tipo de red

Tras comparar estos tres tipos de red, se tomó la decisión de usar LPWAN (LoRa) debido a:
- Cobertura: El nodo de cola y el de presa pueden estar a varios kilómetros y en zonas sin Wi-Fi. LoRa puede cubrir esa distancia en un solo salto, siempre que haya una línea de vista razonable y la antena del gateway esté elevada en la presa. Para un despliegue real se confirma con un estudio de cobertura en cada embalse.
- Energía: La transmisión de datos por LoRa consume muy poca energía, lo cual es una ventaja importante para dispositivos que operan de forma continua durante largos periodos de tiempo.
- Volumen de datos: Cada nodo envía alrededor de 7 variables. Para los mensajes que se realizarán al día, el peso de estos está muy por debajo de lo que LoRa soporta.
- Infraestructura propia: Con LoRa el sistema opera su propio gateway en cada embalse. NB-IoT también sería técnicamente viable, pero dependería de la cobertura del operador celular en zonas rurales (que habría que verificar sitio por sitio) y de una SIM con plan de datos por nodo.

### 4.3 Topología: Estrella de estrellas

Los tres embalses están separados por varios kilómetros entre sí, con relieve montañoso de la cordillera Oriental entre ellos que dificulta la línea de vista, por lo que un solo gateway no cubriría esto de forma confiable. Es por esto que cada embalse tiene su propio gateway SBC instalado en la presa. 

En este caso se asume que la presa, por ser una instalación operada cuenta con energía eléctrica para el gateway. La salida a Internet por 4G se pudo verificar en los 3 embalses, por medio de cobertura móvil de Postdata de la CRC.

En cuanto a la topología:
- Nivel local: Cada embalse es una estrella LoRa (2 nodos conectados a un gateway)
- Nivel regional: Los tres gateways convergen en la misma plataforma en la nube

**Tolerancia a fallas:**
- Si un gateway falla, se pierde visibilidad remota de ese embalse, pero no la de los otros dos. Además, sus nodos de igual forma siguen activando la alarma in situ
- Si falla la plataforma en la nube, si es un punto en común, puesto que se pierde la vista regional de toda la red. 

El embalse del Tominé mide unos 18 kilómetros de largo, por lo que la distancia entre la cola y la presa puede acercarse al límite de alcance de LoRa. Si el estudio de cobertura lo confirma, se agrega un segundo gateway cerca de la cola o se ubica el gateway en un punto elevado intermedio.

**LoRa o LoRaWAN:** En este diseño el gateway recibe los paquetes LoRa y los publica directamente por MQTT. Con LoRaWAN estándar, el gateway solo reenvía los paquetes a un servidor de red, que es el que entrega los datos a la aplicación (por ejemplo, por MQTT). Ambas opciones mantienen la misma topología.

*Nota sobre la validación: Cisco Packet Tracer no simula LoRa. En la simulación, el enlace nodo–gateway se modela con Wi-Fi; el resto de la arquitectura (gateway, Internet, broker, plataforma y dashboard) se mantiene igual.*

## 5. Protocolos de red para IoT

### 5.1 Protocolos por capa

| Capa | Protocolos relevantes | Uso en el diseño |
|---|---|---|
| Física / enlace | LoRa, IEEE 802.11 (Wi-Fi), IEEE 802.15.4 (Zigbee), BLE, NB-IoT / LTE-M | LoRa entre nodo y gateway; 4G o fibra entre gateway e Internet |
| Red | IPv4, IPv6, 6LoWPAN | IPv4 desde el gateway hacia la nube |
| Transporte | TCP, UDP | TCP (lo requiere MQTT) |
| Aplicación | MQTT, CoAP, HTTP/REST, AMQP | MQTT para la telemetría; HTTP para el dashboard |

### 5.2 Comparación de protocolos de aplicación

| Criterio | MQTT | CoAP | HTTP |
|---|---|---|---|
| Modelo | Publicación / suscripción | Petición / respuesta | Petición / respuesta |
| Transporte | TCP | UDP | TCP |
| Sobrecarga | Muy baja (encabezado mínimo de 2 bytes) | Muy baja | Alta (encabezados en texto) |
| Muchos consumidores de un mismo dato | Natural, vía broker | Posible con la opción Observe, pero sin un broker que centralice | Cada cliente consulta por separado |
| Detección de nodos caídos | Sí (Last Will) | No nativa | No nativa |

## 6. Implementación de MQTT

MQTT funciona con publicación y suscripción. De esta forma, los nodos publican sin saber quién los escucha y un broker reparte los mensajes, por lo que se pueden agregar consumidores sin tocar los nodos. También es muy liviano, por lo que es adecuado para enlaces de bajo ancho de banda y como el cliente inicia la conexión, funciona detras del NAT del gateway sin abrir puertos.

| Rol | Quién | Función |
|---|---|---|
| Publicadores | Nodos (en el diseño real, el gateway publica en nombre de sus nodos LoRa) | Envían telemetría, alertas y estado |
| Broker | Plataforma IoT en la nube (puerto 1883, o 8883 con TLS) | Recibe y distribuye los mensajes |
| Suscriptores | Motor de reglas, base de datos y dashboard | Procesan, almacenan y muestran los datos |
 
**Tópicos:** `sabanacentro/agua/<embalse>/<nodo>/<variable>`, con `<embalse>` = `neusa`, `sisga`, `tomine` y `<nodo>` = `presa`, `cola`.
 
| Tipo | Tópico de ejemplo | QoS |
|---|---|---|
| Telemetría | `.../neusa/presa/nivel`, `.../neusa/cola/caudal`, `.../temperatura`, `.../humedad`, `.../radiacion`, `.../evaporacion` | 0 |
| Alerta | `.../neusa/presa/alerta` (`NORMAL`, `ADVERTENCIA`, `CRITICO`) | 1 |
| Estado | `.../neusa/presa/estado` (`online` / `offline`, retenido) | 1 |
| Comandos | `.../neusa/presa/cmd` (por ejemplo, silenciar la alarma) | 1 |

La telemetría usa QoS 0, para que si se pierde una lectura llegue otra minutos después. Las alertas y los comandos usan QoS 1 porque deben llegar al menos una vez y la alerta solo se publica cuando cambia el estado. Con comodines, la plataforma recibe todo el sistema con una sola suscripción (`sabanacentro/agua/#`) o solo las alertas de la región (`sabanacentro/agua/+/+/alerta`).

## 7. Ecosistema IoT
<p align="center"> <img width="900" alt="Diagrama del ecosistema IoT de monitoreo de los embalses del Agregado Norte" src="https://github.com/user-attachments/assets/dac56913-41f6-4ce9-9b75-33ae862a0808" /> </p>

| Componente | Elemento | Conectividad |
|---|---|---|
| Dispositivos | 6 nodos ESP32 (presa y cola en cada embalse) | LoRa hacia el gateway |
| Gateway | 1 SBC por embalse | LoRa hacia los nodos; 4G o fibra hacia Internet |
| Conectividad a Internet | Enlace del gateway a la nube | MQTT sobre TCP (1883 / 8883) |
| Plataforma IoT | Broker MQTT, motor de reglas y alertas, base de datos histórica | Recibe por MQTT; expone HTTP |
| Usuario final | CAR, acueducto, autoridades municipales | Dashboard web por HTTP(S) |

En resumen: Los nodos envían sus datos por LoRa al gateway de su embalse, que los publica por MQTT en la plataforma, luego la plataforma genera las alertas regionales, calcula el balance hídrico y guarda el histórico, y el usuario lo consulta todo desde el dashboard. En sentido inverso, los comandos del dashboard llegan al nodo a través del tópico `.../cmd`.