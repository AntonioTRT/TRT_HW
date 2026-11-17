# BLOSS Hub - Proyecto KiCad

Estructura del proyecto de hardware para BLOSS Hub con configuración jerárquica de esquemas.

## Abrir Este Archivo

Para revisar el avance en KiCad, abre primero:

```text
hw/kicad/bloss_hub.kicad_pro
```

Después, dentro del proyecto, revisa directamente:

```text
hw/kicad/sheets/battery_block.kicad_sch
```

Ese archivo ya usa símbolos del fabricante para:

- `DF65-4P-1.7V(21)`
- `BM28B0.6-10DP/2-0.35V(53)`

El conector BM28 está marcado como `DNP` por defecto para que el bloque base monte primero la opción DF65.

## 📁 Estructura de Carpetas

```
kicad/
├── bloss_hub.kicad_pro              ← Proyecto principal (crear en KiCad)
├── sheets/                          ← Esquemas jerárquicos
│   ├── bloss_hub_main.kicad_sch     ← Esquema principal (8 instancias)
│   └── battery_block.kicad_sch      ← Bloque de batería (reutilizable)
├── pcb/                             ← Layouts PCB
│   └── bloss_hub.kicad_pcb          ← Archivo PCB
├── symbols/                         ← Símbolos personalizados
│   └── .gitkeep
├── footprints/                      ← Footprints personalizados
│   └── .gitkeep
├── 3d_models/                       ← Modelos 3D de componentes
│   └── .gitkeep
├── libraries/                       ← Librerías personalizadas
│   ├── kicad_sym/                   ← Símbolos .kicad_sym
│   └── kicad_mod/                   ← Footprints .kicad_mod
├── docs/                            ← Documentación
│   ├── design_notes.md              ← Notas de diseño
│   └── bom_instructions.md          ← Instrucciones de BOM
├── outputs/                         ← Archivos generados
│   ├── gerbers/                     ← Archivos Gerber
│   ├── drill/                       ← Archivos de taladro
│   ├── netlist/                     ← Netlists
│   └── bom/                         ← Bill of Materials
└── README.md                        ← Este archivo
```

## 🎯 Descripción por Carpeta

| Carpeta | Propósito |
|---------|-----------|
| **sheets/** | Esquemas jerárquicos del proyecto |
| **pcb/** | Layouts y diseño de PCB |
| **symbols/** | Símbolos personalizados (si necesitas crear los tuyos) |
| **footprints/** | Footprints personalizados (soldaduras de componentes) |
| **3d_models/** | Modelos 3D para visualización y verificación de altura |
| **libraries/** | Librerías compartidas (símbolos y footprints .kicad_sym/.kicad_mod) |
| **docs/** | Documentación técnica del proyecto |
| **outputs/** | Archivos generados (Gerber, BOM, Netlists) para fabricación |

## 🚀 Primeros Pasos

### 1. Crear el Proyecto KiCad
```powershell
cd hw/kicad
# En KiCad: File → New Project → bloss_hub.kicad_pro
```

### 2. Crear Esquemas
1. Crear `sheets/battery_block.kicad_sch` (bloque reutilizable)
2. Crear `sheets/bloss_hub_main.kicad_sch` (esquema principal con 8 instancias)

### 3. Componentes por Bloque de Batería
- J1_DFx / J2_BMx: Conectores de batería (HRS DF65-4P-1.7V(21) O BM28B0P6-10DP2-0P35V53)
- Fx: Fusible (en serie en el tramo pre-fusible de la red SENSE, no en una red "BATT+" separada)
- RNTCx: Resistor NTC (sensor temperatura)
- JXx / JPRx: Header de prueba + jumper opcional (abierto por defecto) en el nodo "BAT+" propio
  de cada conector — no forma parte de la ruta de carga/descarga

### 4. Esquema Principal
- Conecta los 8 bloques (BAT_1 a BAT_8)
- GND (referencia de medición NTC/DAQ) y VREF en común — GND NO es el retorno de batería
- V- (retorno real de batería, con plano dedicado In1.Cu) es una red separada de GND
- J_NTC_VREF_GND (2x5): NTC de las 8 baterías + VREF/GND comunes, hacia el DAQ
- J_SENSE_A / J_SENSE_B (1x4 c/u): rama de medición Kelvin post-fusible de BAT_1-4 y BAT_5-8, hacia el DAQ
- V+_A / V+_B (1x4 c/u): salida de potencia post-fusible de BAT_1-4 y BAT_5-8, hacia PSU
- J_VMINUS: retorno común (V-) de todos los canales, hacia PSU/matriz de relés

**Ver detalle completo y verificado (topología de red, ancho de pista, DNP) en [`docs/PINOUT.md`](docs/PINOUT.md).**

## ⚙️ Configuración de Librerías en KiCad

El proyecto ya incluye tablas locales de librerías:

```text
hw/kicad/sym-lib-table
hw/kicad/fp-lib-table
```

Estas apuntan a:

```text
${KIPRJMOD}/libraries/kicad_sym/bloss_connectors.kicad_sym
${KIPRJMOD}/libraries/kicad_mod/bloss_connectors.pretty
```

Si KiCad no las toma automáticamente al abrir el proyecto, importa esas tablas desde `Preferences > Manage Symbol Libraries` y `Preferences > Manage Footprint Libraries`.

Nota: los footprints incluidos para los conectores obligatorios son placeholders verificables dentro del repo. El de BM28 requiere confirmación final contra dibujo del fabricante antes de fabricación.

## 📋 Especificaciones del Proyecto

- **Objetivo:** PCB con 8 conexiones de batería intercambiables
- **Tipos de Conector:** 2 opciones (se monta una u otra)
- **Capas PCB:** 4
- **Tamaño:** 200mm x 100mm
- **Agujeros Montaje:** 6
- **Corriente Máxima:** 1A

## 🔧 Exportación para Fabricación

### Generación de Gerbers (desde KiCad)
```
File → Plot → Gerber
Carpeta: outputs/gerbers/
```

### Generación de BOM
```
Tools → Generate Bill of Materials
Carpeta: outputs/bom/
```

### Generación de Netlists
```
Tools → Generate Netlists
Carpeta: outputs/netlist/
```

## 📊 Diseño Jerárquico

```
bloss_hub_main.kicad_sch
├─ battery_block.kicad_sch (Instancia BAT_1)
│  ├─ R1 (NTC)
│  ├─ F1 (Fusible)
│  └─ J1 (Conector)
├─ battery_block.kicad_sch (Instancia BAT_2)
│  ├─ R2 (NTC)
│  ├─ F2 (Fusible)
│  └─ J2 (Conector)
... y así hasta BAT_8
```

**Ventaja:** Edita `battery_block.kicad_sch` UNA VEZ = Cambios en todos los 8 bloques automáticamente.

## 📝 Notas

- Los conectores de batería incluyen AMBAS opciones en el esquema
- Solo se monta UNO de los dos en fabricación (especificar en orden)
- Cada bloque tiene fusible independiente
- Sensor NTC por batería para monitoreo de temperatura

## 🔗 Referencias

- [KiCad Documentation - Hierarchical Schematics](https://docs.kicad.org/)
- Especificaciones conectores:
  - Hirose DF65-4P-1.7V(21)
  - BM28B0P6-10DP2-0P35V53

---

**Última actualización:** 2026-06-25
**Proyecto:** BLOSS Battery Hub
