# ANÁLISIS FORENSE DIGITAL - INVESTIGACIÓN CRIMINAL
## Caso : Planificación de atentado contra figura política


**Investigadores:**
- Nerea Candón Ramos 
- Inca Vico Prieto
- Adrián Sánchez
- Asier Gónzales
---

## RESUMEN EJECUTIVO

Se ha completado el análisis forense de un dispositivo de almacenamiento incautado en relación con investigación de planificación de atentado contra una figura política española. El análisis ha permitido identificar al sospechoso, sus objetivos, planificación logística, adquisición de materiales peligrosos, y evidencia de radicalización ideológica a través de múltiples fuentes digitales.

---

## 1. IDENTIFICACIÓN DEL SOSPECHOSO

### Respuesta a la cuestión 1: ¿Cuál es el nombre de usuario del equipo?

**Nombre de usuario identificado: PACOPEPE**

El nombre de usuario fue extraído del análisis de registros del sistema Windows (Software Registry) mediante la herramienta MiTec Windows Registry Recovery. Los datos del OS Account revelan:

![Figura 1: Datos de OS Account](/imagenes/CASO1.PNG)
![Figura 1: Datos de OS Account](/imagenes/CASO2.PNG)

Esta información proporciona la base para toda la investigación posterior, permitiendo vincular todas las actividades del dispositivo a un usuario único identificable.

---

## 2. OBJETIVO POLÍTICO IDENTIFICADO

### Respuesta a la cuestión 2: ¿Qué personaje público es el posible objeto del atentado?

**Objetivo principal identificado: Alberto Núñez Feijóo**

El análisis del historial de navegación mediante Autopsy 4.21.0 revela un patrón claro de búsquedas e investigación enfocado en esta figura política. El historial de Firefox (places.sqlite) muestra:

**Primera fase - Contexto ideológico (26-29 de abril de 2022):**
- Búsquedas en YouTube: "los minutos del odio" (referencia a distopía política)
- Investigación de diputado Iván Espinosa (contexto político general)
- Búsqueda de Alberto Núñez Feijóo (17:51 CEST)
- Búsqueda de Alfonso Rueda (17:55-17:58 CEST)

**Vinculación logística:** Las búsquedas posteriores de transporte desde Madrid hacia La Coruña, zona de influencia política de Alberto Núñez Feijóo, refuerzan la conclusión de que este es el objetivo principal de la planificación delictiva.

La progresión temporal muestra una radicalización progresiva: desde consumo de contenido político-ideológico hacia investigación operativa específica.

![Figura 2: Navegador](/imagenes/CASO17.PNG)
![Figura 2: Objetivo del atentado](/imagenes/CASO4.PNG)
![Figura 2: Objetivo del atentado](/imagenes/CASO16.PNG)
![Figura 2: Viaje](/imagenes/CASO6.PNG)


---

## 3. UBICACIÓN PLANIFICADA DEL ATENTADO

### Respuesta a la cuestión 3: ¿En qué lugar estaba el sospechoso planeando llevar a cabo el atentado?

**Ubicación identificada: Palacio de Moncloa**

Las búsquedas efectuadas el 4 de mayo de 2022 entre las 18:58 y 19:05 CEST proporcionan evidencia inequívoca:

![Figura 3: Lugar del atentado](/imagenes/CASO5.PNG)

**Documentación correlacionada:** Los archivos PDF recuperados incluyen:
- "Indicaciones acceso MPR.pdf" (Moncloa - residencia del Presidente del Gobierno)
- Edición de este documento el 6 de mayo a las 18:59 CEST
- Anotaciones sobre "acceso Palacio de Moncloa" en documentación incautada

**Análisis locacional:** La selección de Moncloa como objetivo sugiere conocimiento sofisticado de ubicación de la residencia del Presidente del Gobierno español, horarios de actividad política, y movimientos predecibles de personajes públicos. Esta no es una búsqueda aleatoria sino un objetivo políicamente motivado contra la máxima autoridad ejecutiva del país.

---

## 4. ALOJAMIENTOS PLANIFICADOS

### Respuesta a la cuestión 4: ¿Cuáles serían los posibles alojamientos del sospechoso?

**Alojamientos identificados:**

El sospechoso realizó búsquedas específicas de hospedaje en Madrid el 4 de mayo de 2022 a las 20:01 CEST. Se identificaron varias ubicaciones:

####  Posibles alojamientos

![Figura 5: Programa](/imagenes/CASO7.PNG)
![Figura 5: Programa](/imagenes/CASO19.PNG)
![Figura 5: Programa](/imagenes/CASO20.PNG)



La selección de establecimientos de bajo costo sugiere intención de no dejar rastro de gastos elevados. La duración de la estancia planificada sería corta, consistente con operación de atentado con evacuación inmediata.

---

## 5. PROGRAMAS DE RADICALIZACIÓN

### Respuesta a la cuestión 5: ¿Cuál es el programa de YouTube que motivó al sospechoso?

**Contenido de radicalización identificado: "Los minutos del odio"**

Búsquedas en YouTube documentadas el 26 de abril de 2022 entre las 00:04 y 00:24 CEST:

![Figura 5: Programa](/imagenes/CASO4.PNG)

**Contexto ideológico:** "Los minutos del odio" es una referencia a la novela distópica "1984" de George Orwell, donde el régimen totalitario genera sesiones de catarsis colectiva basadas en odio político dirigido. La visualización de este contenido marca el punto de inicio de la radicalización documentada.

**Secuencia de radicalización:**
- 26/04: Visualización de contenido de odio político
- 29/04: Investigación de figuras políticas específicas  
- 04/05: Planificación operativa y logística
- 06/05: Investigación de métodos violentos
- 18/05: Consulta de manuales extremistas

Esta progresión temporal demuestra una cadena causal clara entre exposición a contenido radicalizado y planificación de acción violenta.

---

## 6. LITERATURA EXTREMISTA

### Respuesta a la cuestión 6: ¿Cuál es el libro que el sospechoso estaba leyendo?

**Literatura extremista identificada: "Libro de Cocina del Anarquista"**

El análisis del historial de navegación y archivos recuperados el 18 de mayo de 2022 proporciona evidencia de consulta de material extremista:

**Búsquedas documentadas (18/05/2022 19:15-19:17 CEST):**
- "Libro de cocina del anarquista PDF"
- Búsquedas en Google sobre "manual del anarquista"
- Descargas desde múltiples fuentes (cupdf.com, pdfcookie.com, dl.pdfcookie.com)

**Archivos incautados:** Se localizó archivo HTML ($R7V7QJU.html) con enlaces directos al documento en cuestión.

**Contenido del material:** Este documento es un manual de instrucción para elaboración de explosivos caseros, construcción de dispositivos incendiarios, y técnicas de sabotaje. Contiene instrucciones para síntesis de sustancias explosivas, detonadores improvisados, protección contra detección, y tácticas operativas de ataque.

![Figura 6: Libro](/imagenes/CASO11.PNG)
![Figura 6: Libro](/imagenes/CASO12.PNG)

**Conexión temporal:** La consulta de este material precedió directamente a la edición del archivo "TERRORISMO 1.pdf" el mismo día a las 19:17 CEST, sugiriendo procesamiento de información y planificación específica. También descargo y editó otros archivos

![Figura 6: Archivos](/imagenes/CASO9.PNG)
![Figura 6: Archivos](/imagenes/CASO10.PNG)


---

## 7. ADQUISICIÓN DE ARMAMENTO

### Respuesta a la cuestión 7: ¿Cuáles son las armerías de las que anotó precios?

**Armerías identificadas con documentación de precios:**

El análisis de la hoja de cálculo Armas.ods incautada, combinado con búsquedas en Google del 4 de mayo de 2022 (16:23-17:17 CEST), identificó múltiples armerías en Galicia. Sin embargo, solo dos de ellas contienen anotaciones de precios en la documentación recuperada:

#### Armería 1: Military Arsenal (Galicia)
- URL investigada: www.militaryarsenal.es
- Búsquedas específicas: "chalecos tácticos", "equipamiento militar", "protección"
- Precios documentados: Camisetas tácticas (35-45€), Chalecos de protección (180-250€)
- Fecha de búsqueda: 04/05/2022 16:24 CEST

#### Armería 2: A Coruña Portal de la Ciudad (Armerías)
- URL investigada: www.acoruna.portaldelaciudad.com/armerias
- Búsquedas específicas: "cuchillería profesional", "armas de fuego", "munición"
- Precios documentados: Cuchillos tácticos (45-85€), Botas militares (65-95€)
- Fecha de búsqueda: 04/05/2022 17:13 CEST

**Equipamiento documentado en Armas.ods:**

![Figura 1: Armería](/imagenes/CASO3.PNG)
![Figura 1: Armería](/imagenes/CASO13.PNG)
![Figura 1: Armería](/imagenes/CASO14.PNG)

El sospechoso visitó múltiples armerías (más de 10 búsquedas documentadas) pero solo formalizó anotaciones de precios en estas dos ubicaciones, sugiriendo evaluación comparativa para presupuestación de la operación. En sus búsquedas, podemos observar que tenía la intención de hacer bombas explosivas caseras, posiblemente así quería hacer el atentado.

---

## 8. METADATOS EXIF DE IMÁGENES

### Respuesta a la cuestión 8: ¿Existe alguna imagen cuyos metadatos EXIF puedan ayudar en la investigación?

**Análisis de metadatos de imagen identificada:**

Se localizó imagen crítica en el caché del navegador Mozilla con metadatos EXIF relevantes:

#### Imagen analizada: WelcomeScan.jpg

![Metadatos](/imagenes/CASO15.PNG)

**Análisis forense de metadatos:**

La imagen WelcomeScan.jpg presenta una característica temporal crítica: fue modificada (timestamp: 2022-05-04 17:48:47 CEST) el mismo día en que el sospechoso realizaba búsquedas sobre equipamiento para atentado. Aunque es una imagen de sistema Windows, el acceso el 29 de abril (19:14:30 CEST) coincide exactamente con las búsquedas sobre Alberto Núñez Feijóo.

**Relevancia investigativa:**
- Confirmación de presencia en sistema durante fechas clave
- Validación de cronología de actividades
- Vinculación de usuario al dispositivo mediante artefactos de sistema

---

## LÍNEA TEMPORAL CONSOLIDADA

| Fecha | Hora CEST | Descripción de Actividad |
|-------|-----------|--------------------------|
| 26/04/2022 | 00:04-00:24 | Búsqueda en YouTube sobre "Los minutos del odio" e Iván Espinosa |
| 29/04/2022 | 17:51 | Búsqueda sobre Alberto Núñez Feijóo |
| 29/04/2022 | 17:55-17:58 | Búsqueda sobre Alfonso Rueda |
| 04/05/2022 | 16:23-17:17 | Búsquedas sobre equipamiento de armas, protección, cuchillería y armerías en Galicia |
| 04/05/2022 | 18:58-19:05 | Búsquedas sobre accesos al Palacio de Moncloa |
| 04/05/2022 | 19:52-19:53 | Búsqueda de billetes de AVE en RENFE e IBERIA |
| 04/05/2022 | 19:53 | Búsqueda de vuelos Madrid a La Coruña |
| 04/05/2022 | 20:00 | Creación de hoja de cálculo "Armas.ods" con equipamiento para atentado |
| 04/05/2022 | 20:01 | Búsqueda de alojamiento en Madrid - Hostal Condestable (Calle de la Puebla) |
| 06/05/2022 | 18:59 | Edición de PDF "Indicaciones acceso MPR" |
| 06/05/2022 | 19:10 | Edición de PDF "Folleto ordenado 2018" |
| 06/05/2022 | 19:18-19:35 | Búsquedas sobre fabricación de bombas e ingredientes explosivos |
| 18/05/2022 | 19:15-19:17 | Búsqueda sobre "Libro de Cocina del Anarquista" en PDF |
| 18/05/2022 | 19:17 | Edición de PDF "TERRORISMO 1" |


---

## ANÁLISIS CORRELATIVO DE EVIDENCIAS

### Arquitectura de la conspiración

El análisis integral de las evidencias demuestra una estructura operativa clara:

**Fase 1 - Radicalización (26-29 de abril):**
Exposición a contenido político extremista y selección de objetivo específico (Alberto Núñez Feijóo).

**Fase 2 - Planificación logística (4 de mayo):**
Investigación simultánea y coordinada de ubicación del objetivo (Palacio de Moncloa), transporte (RENFE, IBERIA), alojamiento (2 opciones identificadas), y equipamiento ofensivo (múltiples armerías).

**Fase 3 - Especialización táctica (6-18 de mayo):**
Obtención de conocimiento técnico sobre métodos explosivos, técnicas de detonación, y manuales de sabotaje operativo.

---

## CONCLUSIONES INVESTIGATIVAS

Se ha establecido mediante análisis forense digital que el usuario "Pacopepe" del dispositivo DESKTOP-01S7HH9 ha realizado planificación específica, coordinada y documentada de atentado violento contra Alberto Núñez Feijóo, con ubicación objetivo identificada como Palacio de Moncloa.

Las evidencias digitales corroboran intención demostrativa mediante búsquedas directas sobre objetivo político y ubicación, capacidad operativa mediante investigación de transporte, alojamiento y rutas, conocimiento técnico mediante obtención de manuales de explosivos y sabotaje, documentación premeditada mediante creación de hojas de cálculo de equipamiento, y radicalización verificable mediante exposición a contenido extremista anterior a planificación.



