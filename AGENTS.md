# AGENTS.md

Guía para agentes de IA (y personas) que trabajen en este repositorio.

## Qué es

**MOUNTAIN IN THE POCKET**: dispositivo portátil para montañeros con ESP32, sensor de temperatura y humedad, barómetro, LDR, 4 displays de 7 segmentos, dos pulsadores y buzzer. Es un proyecto de clase (asignatura EMC, máster). La documentación se escribe en español.

## Regla principal: no tocar los archivos de la PCB

La placa es el trabajo que se entrega. Salvo petición expresa de Diego:

- **No modificar, mover, renombrar ni borrar nada dentro de `PCB_V01/`**, incluidos los `.kicad_*`, las tablas de librerías, `componentes/`, `jlcpcb/` y los backups.
- No abrir y guardar los archivos con otra versión de KiCad: se reescriben enteros. El proyecto es de **KiCad 10**.
- Para renders, exportaciones o DRC, trabajar **sobre una copia** fuera del repositorio.
- No regenerar los gerbers ni los archivos de producción de `jlcpcb/`.
- Si se detecta un error en el diseño, avisar y proponer el cambio. No aplicarlo.
- No hacer commit ni push sin que se pida.

## Estructura

| Ruta | Contenido | ¿Editable? |
|---|---|---|
| `PCB_V01/MOUNTAIN_IN_THE_POCKET/` | Proyecto KiCad: esquema, layout, reglas y librerías | **No** |
| `PCB_V01/.../componentes/` | Símbolos, huellas y modelos 3D de fabricantes | **No** |
| `PCB_V01/.../jlcpcb/` | Gerbers, BOM y CPL de fabricación | **No** |
| `doc/` | BOM, datasheets, planos y diagrama de bloques | Solo si se pide |
| `img/` | Renders, layout y esquema en PNG | Sí, generado |
| `3d/` | Ensamblaje completo, placa, carcasa para imprimir, tornillería usada y renders. Ver `3d/README.md` | Sí, generado |
| `doc/planos/` | Planos de la placa en PDF: esquema, cotas, montaje, capas y taladros. Ver `doc/planos/README.md` | Sí, generado |

## Hardware

- PCB de 2 capas, 1,6 mm, reglas de JLCPCB en el `.kicad_dru`. Plano de GND en la cara inferior, que no cubre la zona del filtro de entrada.
- Alimentación: J1 → filtro EMI (L3, L2 y condensadores CX, con jumpers JP3 a JP9 para puentear etapas) → interruptor S3 y MOSFET Q1 → buck MCP16311 (U3) a 5 V → LDO AZ1117 (IC1) a 3,3 V.
- Displays D5 a D8 controlados por AS1115 (U2) por I²C.
- R9 y R10 (pull-ups de I²C) y C8 están marcados como DNP.

| Señal | GPIO del ESP32 |
|---|---|
| SDA / SCL (barómetro SEN0251 y AS1115) | 21 / 22 |
| Sensor de temperatura y humedad SEN0137 | 23 |
| Pulsador 1 / Pulsador 2 | 19 / 18 |
| Buzzer (a través de Q2) | 17 |
| LDR | 33 |

## Datos para la carcasa

La carcasa usa la placa con el buzzer por debajo, en STEP y GLB:

- `3d/ensamblaje/MOUNTAIN_IN_THE_POCKET_montado.glb`: placa y carcasa montadas, con sus colores.
- `3d/pcb/MOUNTAIN_IN_THE_POCKET_buzzer_abajo`: buzzer soldado por la cara inferior, en los mismos agujeros y con el + en el mismo pad. No requiere cambios en la PCB.

Unidades en mm. El origen es la esquina inferior izquierda del rectángulo que envuelve la placa, con Z = 0 en la cara inferior e Y hacia arriba.

- Contorno: 112,15 × 70,8. No es un rectángulo: la zona de los displays sobresale por arriba y por abajo.
- Altura máxima: Z = 18,6 (choque L3). Le siguen el conector J1 (15,4), el buzzer (11,0), los jumpers (10,1) y L2 (10,0). La cara de los displays está a 9,4, **más baja que todos ellos**.
- Con el buzzer abajo, este baja hasta Z = -9,5 (separadores de 10 como mínimo) y sus pines asoman 2,9 por la cara superior. El grosor total pasa de 23,5 a 28,1, porque la altura máxima la sigue marcando L3.
- El USB-C del ESP32 queda centrado en X = 43,0, con la boca en Y = 13,4 y entre Z = 5,1 y 8,5. Está 13,4 por dentro del borde de la placa.
- Pulsadores SW1 y SW2: hasta Z = 5,4. Necesitan prolongador para accionarse desde fuera.
- Por debajo, con el buzzer arriba: los pines del ESP32 bajan hasta Z = -4,9. Dejar al menos 5,5 bajo la placa.
- La palanca de S3 sobresale 1,9 por el lado izquierdo (X = -1,9).
- **S1 y S2 no tienen modelo 3D**: los módulos SEN0137 y SEN0251 no aparecen en el STEP. Hay que medirlos y reservarles espacio y ventilación.
- El barómetro y el sensor de humedad necesitan aberturas, y la LDR, entrada de luz. No poner metal junto a la antena del ESP32.

### Orientación de los displays

Se leen con la placa en vertical, con el conector J1 y el interruptor S3 arriba y los displays abajo (girar 90° en sentido horario la vista superior de KiCad). De izquierda a derecha: D5 (DIG0), D7 (DIG1), D6 (DIG2) y D8 (DIG3), con el punto decimal abajo a la derecha. Ver `img/orientacion-displays.png`.

### Agujeros de montaje

Los cuatro son de 3,2 sin metalizar, el paso ajustado normal para M3.

| Agujero | X | Y |
|---|---|---|
| H1 | 108,15 | 4,20 |
| H2 | 102,15 | 59,00 |
| H3 | 23,35 | 60,80 |
| H4 | 22,25 | 33,30 |

- La cabeza del tornillo (Ø 5,5 a 5,7) y la tuerca (6,35 entre vértices) caben en las dos caras.
- Separadores por la cara superior: Ø 7,4 como máximo (el límite es C14, junto a H2). Por la inferior, Ø 8 es válido.
- En la cara inferior, el plano de GND llega hasta 0,25 del borde de H1 y H2. Una tuerca o cabeza metálica ahí queda sobre GND, separada solo por la máscara de soldadura. Con separadores de plástico no hay contacto.

### Tornillería

- Tornillos DIN 912 M3 A2-70 de 6, 8, 10, 12, 16, 18, 20, 25, 30, 35 y 40. Cabeza de 3 de alto, llave Allen de 2,5.
- Tuercas hexagonales M3: 5,5 entre caras, 2,4 de alto.
- Insertos de calor de latón YAMXIN M3 × 4 (largo) × 4,5 (Ø exterior).
- **PCB atornillada a un inserto: M3x6.** Atraviesa 1,6 de placa y entra 4,4, así que usa los 4 del inserto. El alojamiento debe tener al menos 5 de profundidad. Con M3x8 debe tener al menos 7.
- Tapa u otras piezas: largo ≈ grosor atravesado + 4.
- Agujero en el plástico para el inserto: empezar por Ø 4,0 y pared de 2. Es una estimación, porque el vendedor no lo especifica. Imprimir antes una prueba.

Los modelos usan medidas normalizadas (tornillos y tuercas) y las cotas del anuncio (inserto). El moleteado del inserto es aproximado.

## Cómo regenerar los archivos

Con `kicad-cli` de KiCad 10 (también en la imagen Docker `kicad/kicad:10.0-full`), sobre una copia del proyecto:

```sh
kicad-cli pcb render --side top --perspective --rotate 310,0,30 --zoom 0.8 \
  --floor --quality high --background transparent -w 2800 -h 2100 \
  -o perspectiva.png MOUNTAIN_IN_THE_POCKET.kicad_pcb
# perspectiva-trasera: --rotate 320,0,200

# No lanzar dos exportaciones STEP a la vez en la misma carpeta: comparten archivo temporal
kicad-cli pcb export step --user-origin 58.25x99mm --no-dnp \
  --include-pads --include-silkscreen --include-soldermask \
  -o MOUNTAIN_IN_THE_POCKET.step MOUNTAIN_IN_THE_POCKET.kicad_pcb
```

Estilo de los renders: el de los proyectos de diegolop.es, con raytracing de KiCad, fondo transparente y sombra.

Antes de exportar, corregir **en la copia** estos modelos 3D:

- IC1 y LS1: copiar `AZ1117CH-3.3TRG1.stp` y `CEM-1205-IC.stp` desde `componentes/` a la raíz del proyecto.
- UC1: `ESP32Wroom4.STEP` lleva micro USB y la placa real es USB-C. Quitar el componente `Micro_USB-B_Female_5Pin_SMD` y añadir `Connector_USB.3dshapes/USB_C_Receptacle_GCT_USB4105-xx-A_16P_TopMnt_Horizontal.step` a la huella, con offset (0,04, 5,08, 3,55). Es un conector genérico.
- SW1 y SW2: `TL3305AF160QG.stp` contiene otra pieza, un interruptor deslizante mucho mayor. Usar `${KICAD10_3DMODEL_DIR}/Button_Switch_SMD.3dshapes/SW_SPST_TL3305A.step`.

## Discrepancias conocidas (sin corregir)

- D2 (LED verde) y R7 (3k) están en el esquema y en la BOM, pero no en la PCB.
- R11 es de 27k en el esquema y de 25,5k en `doc/boom/BOOM7.csv`.
- LS1 es CEM-1205-IC en la PCB y MCKPX-G1205A-3700 en la BOM. El modelo 3D es el del CEM-1205-IC (Ø 12 × 9,5). Los dos son de Ø 12, pero falta confirmar la altura del MCKPX.
- DRC: sin errores ni conexiones pendientes. Hay avisos, sobre todo de librerías y serigrafía.
