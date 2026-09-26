# Validación en Cisco Packet Tracer
 
**Contenido**
1. [Entorno de simulación](#1-entorno-de-simulación)
2. [Correspondencia entre el diseño y la simulación](#2-correspondencia-entre-el-diseño-y-la-simulación)
3. [Topología](#3-topología)
4. [Plan de direccionamiento](#4-plan-de-direccionamiento)
5. [Configuración](#5-configuración)
6. [Implementación de MQTT](#6-implementación-de-mqtt)
7. [Pruebas y resultados](#7-pruebas-y-resultados)
8. [Retos y soluciones](#8-retos-y-soluciones)
9. [Limitaciones de la simulación](#9-limitaciones-de-la-simulación)
## 1. Entorno de simulación
 
La validación se realizó en Cisco Packet Tracer 9.0. El archivo de la simulación (`.pkt`) y los scripts utilizados se encuentran en el repositorio del proyecto *[agregar enlace]*.
 
El objetivo fue comprobar que el ecosistema diseñado funciona de extremo a extremo: que los nodos de los tres embalses llegan a la nube, que publican por MQTT, que la plataforma recibe y procesa los datos, y que el usuario final puede consultar el sistema.
 
## 2. Correspondencia entre el diseño y la simulación
 
Packet Tracer no cuenta con todos los elementos del diseño, por lo que cada componente se representó con el equivalente más cercano:
 
| Componente del diseño | Representación en Packet Tracer |
|---|---|
| Nodo ESP32 con LoRa | SBC-PT con módulo inalámbrico |
| Enlace LoRa nodo–gateway | Wi-Fi 802.11 con WPA2-PSK (una red por embalse) |
| Gateway SBC en la presa | Home Gateway |
| Salida a Internet por 4G o fibra | Switch "WAN" y router "ISP" |
| Plataforma IoT en la nube | Router "NUBE", SBC con el broker MQTT, SBC con el script de la plataforma y un servidor con DNS, HTTP e IoT |
| Usuario final | PC conectado al router ISP |
 
## 3. Topología
 
<img width="1028" height="680" alt="image" src="https://github.com/user-attachments/assets/e38179fa-cd46-4e09-85c9-0ab96bb5060a" />
 
| Zona | Dispositivos |
|---|---|
| Campo | 3 Home Gateways (uno por embalse) y 6 SBC-PT (presa y cola en cada embalse) |
| Internet | Switch SW-WAN y router 2911 "ISP" |
| Nube | Router 1941 "NUBE", switch SW-NUBE, SBC "Broker", SBC "Plataforma" y servidor "Server-Plataforma" |
| Usuario | PC-Usuario |
 
## 4. Plan de direccionamiento
 
| Dispositivo | Interfaz | IP / Máscara | Gateway |
|---|---|---|---|
| ISP | G0/0 (hacia SW-WAN) | 10.0.0.1 / 24 | — |
| ISP | G0/1 (hacia NUBE) | 10.0.1.1 / 30 | — |
| ISP | G0/2 (hacia PC-Usuario) | 192.168.50.1 / 24 | — |
| NUBE | G0/0 (hacia ISP) | 10.0.1.2 / 30 | — |
| NUBE | G0/1 (hacia SW-NUBE) | 172.16.0.1 / 24 | — |
| HG-Neusa / HG-Sisga / HG-Tomine | Internet | 10.0.0.2 / 10.0.0.3 / 10.0.0.4 (/24) | 10.0.0.1 |
| Home Gateways | LAN | 192.168.25.1 / 24 | — |
| Nodo cola (cada embalse) | Inalámbrica | 192.168.25.10 / 24 | 192.168.25.1 |
| Nodo presa (cada embalse) | Inalámbrica | 192.168.25.11 / 24 | 192.168.25.1 |
| Broker | FastEthernet0 | 172.16.0.10 / 24 | 172.16.0.1 |
| Plataforma | FastEthernet0 | 172.16.0.11 / 24 | 172.16.0.1 |
| Server-Plataforma | FastEthernet0 | 172.16.0.20 / 24 | 172.16.0.1 |
| PC-Usuario | FastEthernet0 | 192.168.50.10 / 24 | 192.168.50.1 |
 
Los tres Home Gateways usan la misma red interna (192.168.25.0/24) y sus nodos repiten las direcciones .10 y .11. Esto no genera conflicto, puesto que cada gateway hace NAT y sus redes quedan separadas.
 
Los nodos usan direccionamiento estático. En un principio se planteó DHCP, pero en esta versión de Packet Tracer el DHCP del Home Gateway dejaba de responder (ver sección 8.3). En un despliegue real, el direccionamiento estático también es común en nodos de campo, puesto que su dirección queda fija y predecible.
 
## 5. Configuración
 
### 5.1 Routers
 
Entre los routers se usaron rutas estáticas. El ISP conoce la red de la nube y el router NUBE envía todo lo demás hacia el ISP:
 
```
! Router ISP
ip route 172.16.0.0 255.255.255.0 10.0.1.2
 
! Router NUBE
ip route 0.0.0.0 0.0.0.0 10.0.1.1
```
 
No hace falta una ruta hacia las redes internas de los embalses, puesto que los Home Gateways hacen NAT.

<img width="589" height="384" alt="image" src="https://github.com/user-attachments/assets/488a1079-aed9-4c46-9d23-5444a1e107a0" />
<img width="590" height="338" alt="image" src="https://github.com/user-attachments/assets/1a368d66-61d9-4f9e-a659-c265dad55475" />

 
### 5.2 Home Gateways
 
Cada Home Gateway se conectó al switch WAN por su puerto Internet, con dirección estática y gateway 10.0.0.1. Su red inalámbrica usa un SSID distinto por embalse (`Neusa-IoT`, `Sisga-IoT`, `Tomine-IoT`), con WPA2-PSK y cifrado AES, para que cada nodo se asocie al gateway de su propio embalse.
 
### 5.3 Nodos
 
Los nodos son SBC-PT, que ya traen un módulo inalámbrico. Cada uno se configuró con el SSID y la clave de su embalse, su dirección estática y el gateway 192.168.25.1.
 
### 5.4 Nube
 
- **Broker:** SBC con un módulo FastEthernet (PT-IOT-NM-1CFE), sobre el que se instaló el broker MQTT a partir de la plantilla *MQTT Broker (Python)* de Packet Tracer.
- **Plataforma:** SBC con módulo FastEthernet que ejecuta el script suscriptor.
- **Server-Plataforma:** servidor con los servicios DNS (registro `plataforma.aguasabana.co`), HTTP e IoT (registration server para el dashboard).
## 6. Implementación de MQTT
 
Se desarrollaron dos scripts en Python sobre la librería `mqttclient` que incluye Packet Tracer:
 
- **`nodo_mqtt.py`:** es el mismo programa en todos los nodos; solo cambian las variables `EMBALSE` y `NODO`. El nodo de presa publica el nivel del embalse y el caudal de captación, y alerta por nivel bajo. El nodo de cola publica el caudal afluente y alerta por caudal bajo. La alerta se publica con QoS 1 y solo cuando cambia el estado.
- **`plataforma_mqtt.py`:** se suscribe a `sabanacentro/agua/#`, muestra la telemetría, resalta las alertas y calcula el balance hídrico de cada embalse (caudal de entrada en la cola menos caudal de salida en la presa).
Los valores de los sensores son simulados. El nivel y el caudal descienden de forma gradual para que, en pocos segundos, se observen los tres estados de alerta (NORMAL, ADVERTENCIA y CRÍTICO).
 
*[Enlace a los scripts en el repositorio]*
 
## 7. Pruebas y resultados
 
| # | Prueba | Resultado esperado | Resultado |
|---|---|---|---|
| 1 | Nodo → su gateway (`ping 192.168.25.1`) | Respuestas | Correcto |
| 2 | Nodo → router ISP (`ping 10.0.0.1`) | Respuestas | Correcto |
| 3 | Nodo → broker (`ping 172.16.0.10`) | Respuestas | Correcto |
| 4 | PC-Usuario → plataforma por nombre (`ping plataforma.aguasabana.co`) | Resolución DNS y respuestas | *[completar]* |
| 5 | Conexión de los nodos al broker | Los 6 nodos y la plataforma listados en el broker | Correcto |
| 6 | Recepción en la plataforma | Mensajes de los tres embalses | Correcto |
| 7 | Alertas | Cambio a ADVERTENCIA y CRÍTICO | Correcto |
| 8 | Balance hídrico | Cálculo con los dos caudales de cada embalse | Correcto |
| 9 | Dashboard HTTP | Nodos visibles en el navegador del usuario | *[completar]* |
| 10 | Recorrido de un mensaje en modo simulación | PUBLISH del nodo al broker, salto por salto | *[completar]* |
 
<img width="436" height="549" alt="image" src="https://github.com/user-attachments/assets/f0fd4ba6-8c34-4d3a-bff5-f9d7b0ea7ab5" />
<img width="617" height="561" alt="image" src="https://github.com/user-attachments/assets/8962414e-07a4-4c1e-8cbd-c89ad4a727b6" />
<img width="696" height="704" alt="image" src="https://github.com/user-attachments/assets/2c15e45e-a0e8-4846-a2f6-1b9a5299e5ad" />

 
## 8. Retos y soluciones
 
Durante la validación se encontraron varios problemas. En la mayoría se aplicó el mismo método: probar la conectividad salto por salto y cambiar un solo parámetro a la vez, para ubicar el punto exacto de la falla.
 
### 8.1 El SBC no tenía puerto Ethernet
 
- **Problema:** al cablear el broker al switch, el SBC solo mostraba puertos USB y pines D0–D9.
- **Causa:** el SBC-PT no trae un módulo de red cableado; trae uno inalámbrico por defecto, y por eso el broker se había asociado por Wi-Fi a un Home Gateway.
- **Solución:** desde la pestaña *Physical*, con el SBC apagado, se reemplazó su módulo por el PT-IOT-NM-1CFE (FastEthernet). Se hizo lo mismo en el SBC de la plataforma.
### 8.2 Módulo inalámbrico en los nodos
 
- **Problema:** al intentar instalar el módulo inalámbrico en los nodos, Packet Tracer indicaba que no se admite más de un módulo wireless por dispositivo, y la interfaz aparecía como *Wireless3*.
- **Causa:** los nodos ya traían el módulo inalámbrico instalado; el número de la interfaz solo depende de la ranura.
- **Solución:** no se agregó ningún módulo; se configuró directamente la interfaz existente.
### 8.3 Los nodos recibían direcciones 169.254.x.x
 
- **Problema:** todos los nodos, de los tres embalses, quedaban con una dirección 169.254.x.x (APIPA), es decir, no recibían respuesta del DHCP del Home Gateway.
- **Diagnóstico:**
  1. Se descartó la configuración de los nodos: SSID, clave y cifrado coincidían, y un smartphone de prueba tampoco obtenía dirección.
  2. Se montó un Home Gateway nuevo con un smartphone nuevo y se configuró de a un paso, probando el DHCP después de cada cambio. Funcionó con el SSID y con la seguridad WPA2, y dejó de funcionar al conectar su puerto Internet al switch.
  3. Separando ese último paso, el DHCP seguía funcionando con el cable conectado y fallaba al asignar una IP al puerto Internet, tanto estática como entregada por DHCP desde el router ISP.
- **Causa:** en esta versión de Packet Tracer, el DHCP del Home Gateway deja de responder cuando su interfaz Internet tiene una dirección.
- **Solución:** se asignaron direcciones estáticas a los nodos.
### 8.4 Los nodos llegaban al ISP, pero no más allá
 
- **Problema:** desde un nodo respondía `ping 10.0.0.1` (router ISP), pero no `ping 10.0.1.2` (router NUBE).
- **Causa:** al Home Gateway le faltaba el gateway por defecto en su interfaz Internet. El ISP respondía porque está en la misma red, pero el tráfico hacia otras redes se descartaba.
- **Solución:** se configuró el gateway 10.0.0.1 en los tres Home Gateways.
### 8.5 El router NUBE alcanzaba el broker, pero los nodos no
 
- **Problema:** después de corregir lo anterior, los nodos llegaban hasta el router NUBE, pero no al broker. Sin embargo, el ping desde el router NUBE al broker sí funcionaba.
- **Causa:** al broker le faltaba el gateway por defecto. Respondía al router NUBE porque está en su misma red, pero no sabía cómo devolver las respuestas a los nodos, que están en otra red.
- **Solución:** se configuró el gateway 172.16.0.1 en el broker, la plataforma y el servidor.
### 8.6 El gateway de Tominé no tenía salida
 
- **Problema:** desde los nodos de Tominé, el ping a 10.0.0.1 devolvía *Destination host unreachable* desde 192.168.25.1.
- **Causa:** la interfaz Internet del gateway de Tominé había quedado en DHCP durante las pruebas de la sección 8.3 y no tenía dirección.
- **Solución:** se configuró de nuevo con su dirección estática 10.0.0.4 y el gateway 10.0.0.1.
### 8.7 Dirección IP repetida
 
- **Problema:** en Tominé, uno de los dos nodos no alcanzaba ni siquiera a su gateway.
- **Causa:** los dos nodos tenían la misma dirección (192.168.25.10).
- **Solución:** se asignó la .10 a la cola y la .11 a la presa, y se reiniciaron los scripts, puesto que sus conexiones con el broker se habían creado con la dirección anterior.
### 8.8 Error en el código del broker de Packet Tracer
 
- **Problema:** el broker se detenía con el error *RuntimeError: dict changed size during iteration*. Como consecuencia, los nodos no podían conectarse (*Connection change type: 4*).
- **Causa:** el código del broker que incluye Packet Tracer recorre su diccionario de clientes y, dentro del mismo ciclo, elimina clientes. Esto falla cuando varios clientes se conectan o desconectan a la vez.
- **Solución:** en la librería del broker se modificaron tres ciclos para que recorran una copia de los datos:
```python
for client in list(clients):                  # en on_connection_change
for temp_client in list(temp_clients):        # en on_connection_change
for client in list(temp_clients):             # en el bloque DISCONNECT
```
 
Además, los clientes se arrancan de uno en uno, esperando a que cada nodo confirme su conexión antes de iniciar el siguiente.
 
### 8.9 Solo un nodo por gateway lograba conectarse en Neusa y Sisga
 
- **Problema:** en Neusa y Sisga solo uno de los dos nodos se conectaba al broker; el otro recibía *Connection change type: 1*, a pesar de que los pings hacia el broker funcionaban.
- **Diagnóstico:**
  1. Se verificó que las direcciones, el gateway y la red inalámbrica del nodo que fallaba fueran correctos.
  2. Se reemplazó el nodo por una copia del que sí funcionaba. La copia se conectó, pero entonces el nodo original dejó de conectarse: siempre lograba conectarse solo el primero en llegar.
  3. Se reinició el Home Gateway para limpiar su tabla de NAT.
  4. Se probó reemplazar los Home Gateways por Access Points, que no hacen NAT, pero los nodos no lograron conectarse con ellos, por lo que se regresó a los Home Gateways.
- **Solución:** al reconstruir la configuración con los Home Gateways, reiniciar el broker y arrancar los nodos de uno en uno (en cada embalse, primero la presa y luego la cola, esperando la confirmación de conexión de cada uno), los seis nodos quedaron conectados.
- **Causa probable:** no se pudo determinar con certeza. Lo más probable es que conexiones y entradas de NAT que quedaron de las pruebas anteriores, sumadas a arranques simultáneos de varios clientes, impidieran establecer la segunda conexión detrás de un mismo gateway. Por eso se adoptó como procedimiento reiniciar el broker y arrancar los nodos de forma escalonada.
## 9. Limitaciones de la simulación
 
- **Wi-Fi en lugar de LoRa:** Packet Tracer no simula LoRa, por lo que el enlace nodo–gateway se modeló con Wi-Fi.
- **Valores simulados:** los datos de los sensores se generan en los scripts; no provienen de sensores reales.
- **Direccionamiento estático:** por la falla del DHCP del Home Gateway descrita en la sección 8.3.
- **Arranque escalonado:** los nodos deben iniciarse de uno en uno para que todos logren conectarse al broker (sección 8.9).
- **Cliente MQTT de Packet Tracer:** su librería envía todos los mensajes sin retención, no configura Last Will y se suscribe siempre con QoS 0. Por eso, el estado retenido y la detección de caídas por Last Will planteados en el diseño no se pueden demostrar en la simulación.