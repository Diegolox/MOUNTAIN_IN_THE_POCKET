# Modelo 3D de MOUNTAIN IN THE POCKET

| Carpeta | Contenido |
|---|---|
| `ensamblaje/` | Todo montado y con sus colores (GLB). Los displays marcan 3126 |
| `pcb/` | Placa con componentes y el buzzer por debajo, como la usa la carcasa (STEP y GLB), y 4 fotos de la placa |
| `carcasa/montana/` | Versión montaña: las 8 piezas en STL y 3 placas para la Bambu Lab P1S. `soporte_ldr_pinza.stl` es un soporte alternativo, atornillado y sin pegamento |
| `carcasa/montana-cuadrada/` | Versión montaña con contorno cuadrado y puerta para el USB: STL, 3 placas y su propio README |
| `carcasa/mochila/` | Versión mochila: STL, 4 placas de un color, etiqueta de rescate y su propio README |
| `tornilleria/` | Solo lo que lleva el montaje: M3x6, M3x8 e inserto M3 |
| `renders/` | Imágenes de la carcasa |

## Versión montaña: piezas y colores

| Pieza | Color | Archivo STL |
|---|---|---|
| Montaña (tapa) | Rojo JEZERO, `#9C3B1F` | `tapa` |
| Base con asa, patines y pata | Blanco | `base`, `patin_izq`, `patin_der`, `pata` |
| Botones y soporte de la LDR | Gris, `#85888B` | `piedra_izq`, `piedra_der`, `soporte_ldr` |

El rojo está ajustado a la foto de la maqueta de JEZERO de diegolop.es, así que es aproximado.

## Tornillería

- 4 tornillos DIN 912 M3x6 y 4 insertos para sujetar la placa a la base.
- 5 tornillos DIN 912 M3x8 y 5 insertos para cerrar la carcasa por detrás.
- Con el soporte de la LDR atornillado (mochila, o `soporte_ldr_pinza` en la montaña), uno de los M3x6 de la placa pasa a ser M3x8.

## Versión montaña: impresión

Bambu Lab P1S, boquilla de 0,4, perfil "0.20mm Standard". Los 3MF solo llevan las piezas ya colocadas: el color y los ajustes se ponen a mano.

| Ajuste | 1. Tapa | 2. Base, patines y pata | 3. Botones y soporte de la LDR |
|---|---|---|---|
| Filamento | PLA rojo | PETG blanco | PLA gris |
| Paredes | 4 | 4 | 4 |
| Relleno | 30 % giroide | 30 % giroide | 30 % giroide |
| Soportes | Sí, árbol (auto), 30° | No | No |
| Borde (brim) | No | No | Sí, 4 mm |
| Puerta y tapa de la P1S | Quitar el cristal o abrir la puerta | Cerradas | Quitar el cristal o abrir la puerta |

- Los patines y la pata se pegan a la base por sus pivotes.
- Que alguien con experiencia revise el diseño antes de colgarlo de la mochila.
