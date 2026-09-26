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

### 4.2 Decisión del tipo de red

