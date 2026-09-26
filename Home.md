# Red de monitoreo del agua en la región Sabana Centro

**Curso:** Internet de las Cosas

## Integrantes

- Santiago Bedoya: Diseño y ayuda en la validación del diseño en Packet Tracer
- Rafael Alejandro Rincón: Validación del diseño en Packet Tracer y ayuda en el diseño
- Tomás Trujillo: Documentación y edición del video

## Contexto

### El fenómeno de El Niño

En 2026, el Gobierno Nacional y el IDEAM confirmaron el inicio anticipado del fenómeno. Para la Sabana de Bogotá y Cundinamarca, esto implica dos efectos que se suman: Menos lluvia en las cuencas altas que abastecen la región y mayor evaporación potencial por el aumento de radiación solar. El resultado de esto es una reducción sostenida del agua disponible en ríos y embalses.

Las autoridades correspondientes ya dimensionaron el riesgo, y es que la CAR identificó 20 municipios de Cundinamarca en riesgo extremo por desabastecimiento hídrico e incendios forestales, por el agotamiento de sus fuentes superficiales y reservorios; de los 16 escenarios de riesgo definidos para la región metropolitana de Bogotá, el de desabastecimiento de agua potable y la caída del nivel de los embalses principales están entre los de mayor impacto; la Gobernación de Cundinamarca activó un plan de contingencia que incluye fortalecer el monitoreo hidrometeorológico continuo.

En la región de Sabana Centro, la situación es grave debido a la alta demanda de agua de la industria y los distritos de riego, que presiona los caudales de los ríos de la provincia.

### Los embalses que abastecen la región de Sabana Centro

El abastecimiento de agua en la región de Sabana Centro depende principalmente de una red combinada que incluye el Sistema Agregado Norte y el Sistema Chingaza de Bogotá, además de fuentes subterráneas locales. Para su abastecimiento de agua potable, la región depende en buena parte del río Bogotá, cuyo caudal se regula por el Sistema Agregado Norte, conformado por los embalses del Neusa, el Sisga y del Tominé. El agua regulada se capta en Tocancipá, en la planta Tibitoc, que abastece municipios como Cajicá, Chía, Cogua, Cota, Sopó, etc.

Con la llegada anticipada del fenómeno de El Niño, la vigilancia y el monitoreo constante de estos embalses se vuelve crítico. En estos casos, no es suficiente con saber que el nivel baja, sino que se debe entender el por qué para anticipar y poder actuar ante desabastecimientos y niveles de riesgo. En este caso, las redes institucionales no siempre cruzan en tiempo real las variables hidráulicas con las meteorológicas, y una red IoT distribuida puede complementarlas.

## Resumen de la solución

- 6 nodos idénticos, dos por embalse:
  - Un nodo en la cola, que mide el agua que entra y el nivel del río
  - Un nodo en la presa, que mide el agua que sale por la captación y el nivel del embalse
- Cada embalse tiene un gateway SBC, que recibe los datos de sus nodos mediante una red LoRa (LPWAN) y los publica por MQTT hacia una plataforma IoT en la nube
- La plataforma centraliza la información de los tres embalses, generando alertas regionales y permitiendo estimar el balance hídrico de cada embalse
- El usuario final consulta todo desde un dashboard web
- Se validó el diseño en Packet Tracer, con broker MQTT, nodos publicadores, plataforma suscriptora y dashboard

## Contenido de la Wiki

1. **[Diseño](Diseño)**: el nodo replicado, la elección de sitios, el tipo de red, los protocolos, la implementación de MQTT y el diagrama del ecosistema IoT.
2. **[Validación](Validación)**: la simulación en Cisco Packet Tracer, las configuraciones, las pruebas de conectividad, los problemas encontrados y cómo los resolvimos.
3. **[Referencias y video](Referencias-y-video)**: las fuentes consultadas y el video de presentación de la solución.

