# BLOSS Hub KiCad Project - Setup Instructions

## Status: Proyecto limpio con librerías del fabricante enlazadas

Los archivos del proyecto ya apuntan a las librerías exactas del fabricante para DF65 y BM28. El trabajo pendiente ya no es de librerías, sino de revisión eléctrica y completado del esquemático/PCB.

---

## 📋 PASO 1: Abrir el proyecto en KiCad

```bash
# En la carpeta hw/kicad/, abre:
bloss_hub.kicad_pro
```

KiCad debería abrir y mostrar:
- Proyecto: BLOSS Hub - Battery Test PCB
- Carpetas de esquemas: `sheets/`
- Plantillas creadas

---

## 🔧 PASO 2: Configurar Librerías (CRÍTICO)

### A. Librerías locales del proyecto
Ya quedaron creadas dentro del repo y enlazadas al proyecto:

- `sym-lib-table`
- `fp-lib-table`
- `libraries/kicad_sym/bloss_connectors.kicad_sym`
- `libraries/kicad_mod/bloss_connectors.pretty/`

Si KiCad no las carga al abrir el proyecto:
1. En KiCad: **Preferences > Manage Symbol Libraries**
2. Importar `hw/kicad/sym-lib-table`
3. En **Manage Footprint Libraries** importar `hw/kicad/fp-lib-table`

### B. Librerías estándar KiCad (si no están)
1. **Preferences > Manage Symbol Libraries**
2. Agregar:
   - `Device` (resistores, fusibles, etc.)
   - `Connector` (conectores)

---

## ⚡ PASO 3: Editar `battery_block.kicad_sch` (COMPLETAR ESQUEMA)

### Abre el archivo:
```
sheets/battery_block.kicad_sch
```

### Estructura esperada (1 canal = 1 bloque):
```
BAT+ (entrada conector) 
  ├─ [Fusible 2A] → F1
  └─ [Conector entrada] → J1_BAT
       (Hirose DF65-4P-1.7V O BM28B0P6-10DP2)

BAT- (entrada conector)
  └─ [GND común]

NTC (10k @ 25°C)
  ├─ NTC+ → [Resistor divisor 10k] → R1 → NTC_OUT (al DAQ)
  └─ NTC- → [GND común]

SENSE (Kelvin)
  ├─ SENSE+ → [Hacia salida DAQ]
  └─ SENSE- → [GND común]
```

### ❌ REQUIERE TU ATENCIÓN:

1. **Reemplazar símbolos placeholder por reales:**
   - Busca en Device: `R` (resistor 10k, 1/4W)
   - Busca en Device: `Fuse` (2A THT rearmable o no)
   - Busca en Connector: `Conn_02x01_Pin` para conector BAT

2. **Usar conectores específicos del fabricante ya enlazados:**
   - `HRS_DF65_vendor:DF65-4P-1.7V_21_`
   - `HRS_BM28_vendor:BM28B0.6-10DP_2-0.35V53`

   Notas:
   - DF65 usa símbolo, footprint y STEP del fabricante.
   - BM28 usa símbolo y footprint del fabricante.
   - El pin mapping final sigue necesitando confirmación contra el arnés/cable real de la batería antes de congelar Rev A.

3. **Completar etiquetas de redes:**
   - Edita etiquetas existentes (BAT+, BAT-, SENSE+, SENSE-, NTC_OUT)
   - Asegúrate que coincidan los nombres en TODO el esquema

4. **Verificar ERC (Electrical Rules Check):**
   - Ir a: `Tools > Electrical Rules Checker`
   - NO debe haber errores ni warnings (unconnected pins, etc.)

---

## 📐 PASO 4: Verificar `bloss_hub_main.kicad_sch` (8 INSTANCIAS)

### Estado actual:
- ✅ 8 Sheet instances (BAT_1 a BAT_8) ya posicionadas
- ✅ Referencia a `battery_block.kicad_sch` para cada uno
- ⚠️ Necesita anotación y conexión

### ❌ REQUIERE TU ATENCIÓN:

1. **Anotar esquema jerárquico:**
   - En KiCad: `Tools > Annotate Schematic`
   - Selecciona: `Reset existing annotations`
   - Scope: `Entire hierarchical schematic`
   - Click: `Annotate`
   
   **Resultado esperado:**
   ```
   BAT_1: R1, F1, J1 (+ conectores SENSE, NTC)
   BAT_2: R2, F2, J2
   ... 
   BAT_8: R8, F8, J8
   ```

2. **Conectar redes comunes entre bloques:**
   - Todas las instancias comparten: **GND** (tierra común)
   - Usar etiquetas globales: `GND` en cada bloque
   - Verificar con `Inspect > Net Navigator`

3. **Crear conectores de salida comunes:**
   - En `bloss_hub_main.kicad_sch`, agregar:
     - **J_BATT_IN:** Entrada de 8 baterías (o connector para cada una)
     - **J_SENSE_OUT:** Salida de 8 canales SENSE (16 pines: SENSE+/-)
     - **J_NTC_OUT:** Salida de 8 canales NTC (16 pines o multiplexado)
     - **J_DAQ:** Conexión DAQ (entrada)
     - **GND_COMMON:** Plano de tierra común (cobre grueso en PCB)

4. **Verificar ERC nuevamente:**
   - `Tools > Electrical Rules Checker`
   - Resolver todos los warnings/errors

---

## 🎨 PASO 5: Crear footprints personalizados (SI NO ESTÁN)

### Para conectores HRS DF65 y BM28:

#### Opción A: Buscar en librerías existentes
```
Preferences > Manage Footprint Libraries
Buscar: "DF65", "BM28"
```

#### Opción B: Crear personalizados
1. **KiCad Footprint Editor** > `Create new footprint`
2. **Nombre:** `HRS_DF65-4P-1.7mm_Connector`
3. **Parámetros:**
   - Tipo: THT (Through-hole) o SMD
   - Paso: 1.7mm
   - 4 pads (BATT+, BATT-, Shield, GND)
   - Guardar en: `${KIPRJMOD}/libraries/kicad_mod/connectors.kicad_mod`

4. **Repetir para BM28B0P6:**
   - Paso: 0.35mm
   - 12 pads (según datasheet)
   - Nombre: `BM28B0P6_10DP2_0P35mm`

---

## 🔌 PASO 6: Asignar footprints a componentes

En `bloss_hub_main.kicad_sch`:
1. **Tools > Assign Footprints**
2. Para cada designador:
   - **R1-R8:** `Device:R_Axial_DIP_L6.3mm_D2.4mm_P7.62mm_Horizontal` (resistor 10k)
   - **F1-F8:** `Device:Fuse_THT_Littlefuse_256` o similar (2A)
   - **J1-J8 (BAT):** `bloss_local_footprints:HRS_DF65-4P-1.7mm_Connector`
   - O usar BM28: `bloss_local_footprints:BM28B0P6_10DP2_0P35mm`

---

## 📊 PASO 7: Crear el PCB (`bloss_hub.kicad_pcb`)

### Workflow:
1. Desde `bloss_hub_main.kicad_sch` → Click **Tools > Update PCB from Schematic**
2. Se abrirá automáticamente `bloss_hub.kicad_pcb`

### ❌ REQUIERE TU ATENCIÓN:

1. **Configurar capas (4 capas):**
   - Layer 1 (F.Cu): Señales + Potencia
   - Layer 2 (In1.Cu): GND (Plano dedicado)
   - Layer 3 (In2.Cu): Potencia o señales
   - Layer 4 (B.Cu): Señales + Potencia

2. **Diseño de rutas:**
   - BATT+: **Ancho mínimo 20 mil** (para 1A continuo)
   - BATT-: **Ancho mínimo 20 mil**
   - SENSE+/SENSE-: **8 mil** (señal)
   - GND: **Plano contínuo** (Layer 2)

3. **Posicionamiento de 8 bloques:**
   - Distribuir en matriz 2x4 o 4x2
   - Componentes de cada canal agrupados (R, F, J cercanos)
   - Distancia mínima entre bloques: 10mm

4. **Vías (via stitching):**
   - Plano GND: Vías 0.3mm c/5mm (cercano a cobre)
   - BAT+/BAT-: Vías cada 10mm

5. **Verificar DRC:**
   - **Tools > Design Rules Checker**
   - Configurar según JLCPCB:
     - Track/Space: 6/6 mil mínimo
     - Via drill: 0.25mm, diámetro: 0.4mm

---

## ✅ PASO 8: Generar archivos para fabricación

### Gerbers (para JLCPCB):
```
File > Plot > Gerber
Output folder: outputs/gerbers/
Incluyendo:
  - F.Cu, B.Cu (capas de cobre)
  - F.Silkscreen, B.Silkscreen
  - F.Mask, B.Mask
  - Edge.Cuts
  - Drill files (.nc)
```

### BOM (Bill of Materials):
```
Tools > Generate Bill of Materials
Formato: CSV
Salida: outputs/bom/bloss_hub_bom.csv

CRÍTICO: Marcar componentes opcionales:
  - J1-J8: 4x de opción HRS O 4x de opción BM28 (NO ambas)
```

### Netlist:
```
Tools > Generate Netlist
Formato: KiCad
Salida: outputs/netlist/bloss_hub.net
```

---

## 🚨 LUGARES DONDE NECESITAS ATENCIÓN:

| Paso | Tarea | Prioridad | Notas |
|------|-------|-----------|-------|
| 2 | Configurar librerías | 🔴 CRÍTICA | Sin esto no puedes agregar componentes |
| 3 | Crear símbolos de conectores | 🔴 CRÍTICA | HRS DF65 y BM28 no están en librerías estándar |
| 4 | Conectar redes en main | 🔴 CRÍTICA | GND común, SENSE, NTC deben estar correctos |
| 5 | Crear footprints personalizados | 🟡 IMPORTANTE | Si no están en JLCPCB library |
| 6 | Asignar footprints | 🟡 IMPORTANTE | Necesario antes de PCB layout |
| 7 | Hacer layout del PCB | 🟡 IMPORTANTE | Rutas de potencia críticas para 1A |
| 8 | Generar BOM correcta | 🟡 IMPORTANTE | Especificar opción de conector (A o B) |

---

## 📞 CHECKLIST ANTES DE MANDAR A FABRICAR:

- [ ] ERC limpio (sin errores)
- [ ] Todos los componentes tienen footprints asignados
- [ ] PCB DRC limpio (sin violaciones de reglas)
- [ ] 8 canales con designadores únicos (R1-R8, F1-F8, J1-J8)
- [ ] GND común verificado con continuidad
- [ ] Rutas BATT+ y BATT- con ancho correcto
- [ ] SENSE+ y SENSE- separados de potencia
- [ ] 6 agujeros de montaje en esquinas
- [ ] Dimensiones PCB: 200mm x 100mm (±1mm)
- [ ] BOM especifica opción de conector (HRS O BM28, no ambas)
- [ ] Capas PCB 4 layers, espesor y acabado especificados
- [ ] Silkscreen legible (altura texto ≥ 0.8mm)

---

## 📚 Referencias útiles:

- **KiCad Docs:** https://docs.kicad.org
- **Hirose DF65:** Buscar datasheet en Hirose.co.jp
- **BM28B0P6:** Referencia en `datasheet/Preliminary Data Sheet CP1654 A4X.pdf`
- **JLCPCB Specs:** https://jlcpcb.com/capabilities/pcb-specification
- **Proyecto ejemplo jerárquico:** En KiCad samples

---

**Última actualización:** 2026-06-25  
**Estado:** Archivos base creados, configuración manual necesaria
