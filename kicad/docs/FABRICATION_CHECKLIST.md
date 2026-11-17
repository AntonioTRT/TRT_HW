# BLOSS Hub - Pre-fabrication Checklist & DFM Review

## 🎯 ANTES DE ENVIAR A JLCPCB - CHECKLIST COMPLETO

### ✅ Fase 1: Diseño esquemático

- [ ] Esquema jerárquico completo (8 bloques instanciados)
- [ ] ERC (Electrical Rules Check) sin errores
- [ ] Todos los componentes tienen valores y referencias
- [ ] Redes nombradas correctamente:
  - [ ] BAT+ (por canal)
  - [ ] BAT- (común)
  - [ ] SENSE+ / SENSE- (por canal)
  - [ ] NTC_OUT (por canal)
  - [ ] GND (común a todos)
- [ ] Conectores definidos:
  - [ ] Entrada batería (HRS DF65 o BM28)
  - [ ] Salida SENSE (16 pines = 8x2)
  - [ ] Salida NTC (16 pines = 8x2)
  - [ ] Entrada PSU (opcional Rev A)
- [ ] Anotación automática completada (R1-R8, F1-F8, J1-J8)

### ✅ Fase 2: Footprints y librerías

- [ ] Todos los componentes tienen footprints asignados
- [ ] Footprints verificados en JLCPCB library:
  - [ ] R (10kΩ 1/4W THT)
  - [ ] F (Fusible 2A THT)
  - [ ] J (Conector HRS o BM28)
- [ ] Símbolos personalizados en `libraries/kicad_sym/`
- [ ] Footprints personalizados en `libraries/kicad_mod/`
- [ ] Sin símbolos/footprints rotos ("?" rojo)

### ✅ Fase 3: PCB Layout

- [ ] Dimensiones PCB verificadas: **200mm × 100mm** (±1mm)
- [ ] 6 agujeros de montaje M3 en esquinas
- [ ] Componentes distribuidos en matriz 2x4 (8 bloques)
- [ ] Separación entre bloques: mínimo 10mm
- [ ] Distancia cobre-borde: mínimo 0.5mm

#### 🔌 Rutas de Potencia (CRÍTICA):
- [ ] Ancho de pista BATT+: mínimo 20 mil (0.5mm)
- [ ] Ancho de pista BATT-: mínimo 20 mil (0.5mm)
- [ ] Separación BATT+/BATT-: mínimo 15 mil (0.38mm)
- [ ] Rutas de potencia alejadas de señales (mínimo 10 mil)

#### 📡 Rutas SENSE (Kelvin sensing):
- [ ] Ancho de pista SENSE+/-: 8 mil (0.2mm)
- [ ] Completamente separadas de BATT+/-
- [ ] Vueltas suave, sin ángulos agudos
- [ ] Retorno a GND cercano y limpio

#### 🌍 Plano de tierra (GND):
- [ ] GND: Plano sólido en Layer 2 (In1.Cu)
- [ ] Vías de stitching cada 5mm máximo
- [ ] Conexión directa al plano en pads GND

#### 🔗 Vías:
- [ ] Diámetro mínimo: 0.4mm (16 mil)
- [ ] Drill mínimo: 0.25mm (10 mil)
- [ ] Via stitching en GND cada 5mm

#### 📐 Configuración de capas (4 capas):
- [ ] Layer 1 (F.Cu): Señales + BATT+
- [ ] Layer 2 (In1.Cu): Plano GND (sólido)
- [ ] Layer 3 (In2.Cu): Señales + BATT- o BATT+
- [ ] Layer 4 (B.Cu): Señales + conexiones

- [ ] Silkscreen legible:
  - [ ] Texto altura ≥ 0.8mm
  - [ ] Etiquetas de canales: BAT_1 a BAT_8 (en cada bloque)
  - [ ] Conectores etiquetados (BATT+, BATT-, SENSE+/-, NTC)
  - [ ] Marca de Rev: "Rev A" (esquina)
  - [ ] Fecha/Número de serie (opcional)

### ✅ Fase 4: Verificación DRC (Design Rules Check)

- [ ] DRC limpio (cero errores)
- [ ] Parámetros DRC según JLCPCB:
  - [ ] Min track width: 6 mil (0.15mm)
  - [ ] Min track/trace spacing: 6 mil (0.15mm)
  - [ ] Min via diameter: 0.4mm
  - [ ] Min via hole: 0.25mm
  - [ ] Min copper-edge clearance: 0.5mm
  - [ ] Mask expansion: 0.05mm
  - [ ] Mask clearance: 0.05mm

- [ ] Unconnected pads: Cero
- [ ] Tracks too close: Cero (excepto donde se requiere)
- [ ] Holes too close to edge: Cero

### ✅ Fase 5: Generación de archivos

#### Gerbers:
```
Output: hw/kicad/outputs/gerbers/
Archivos requeridos:
  ✅ bloss_hub-F.Cu.gbr      (Capa frontal)
  ✅ bloss_hub-In1.Cu.gbr    (Capa interna 1 - GND)
  ✅ bloss_hub-In2.Cu.gbr    (Capa interna 2)
  ✅ bloss_hub-B.Cu.gbr      (Capa trasera)
  ✅ bloss_hub-F.Silkscreen.gbr (Serigrafía frontal)
  ✅ bloss_hub-B.Silkscreen.gbr (Serigrafía trasera)
  ✅ bloss_hub-F.Mask.gbr    (Máscara frontal)
  ✅ bloss_hub-B.Mask.gbr    (Máscara trasera)
  ✅ bloss_hub-Edge.Cuts.gbr (Contorno)
  ✅ bloss_hub.drl           (Drill file - formato Excellon)
  ✅ bloss_hub.GKO           (Outline para referencia)
```

#### BOM (Bill of Materials):
```
Output: hw/kicad/outputs/bom/bloss_hub_bom.csv
Formato requerido:
  Designator | Value | Footprint | Quantity | JLC Part # | Notes
  ──────────────────────────────────────────────────────────────
  R1-R8      | 10k   | R_THT     | 8        | C25744     | 1/4W 
  F1-F8      | 2A    | Fuse_THT  | 8        | [?]        | Littlefuse 256
  J1-J8      | [HRS] | DF65_4P   | 8        | [?]        | HRS DF65-4P-1.7V

  ⚠️ IMPORTANTE: Marcar opciones:
  
  J1-J8      | [BM28] | BM28_12P | 0 (OR 8) | [?] | "Stuffing option B"
```

#### Netlist:
```
Output: hw/kicad/outputs/netlist/bloss_hub.net
Verificar nets principales:
  ✅ Net: "GND" (conexiones a todos los bloques)
  ✅ Net: "BAT+_1", "BAT+_2", ..., "BAT+_8" (8 nets independientes)
  ✅ Net: "SENSE+_1", "SENSE-_1", ..., "SENSE+_8", "SENSE-_8" (16 nets)
  ✅ Net: "NTC_OUT_1", ..., "NTC_OUT_8" (8 nets)
```

### ✅ Fase 6: Especificaciones de fabricación

#### PCB Stack-up (confirmar con JLCPCB):
```
Layer Configuration (4-layer):
  ┌─────────────────────────────┐
  │ F.Cu (Copper, 1oz, 35μm)    │  Layer 1
  ├─────────────────────────────┤
  │ Prepreg (dielectric, 0.1mm) │
  ├─────────────────────────────┤
  │ In1.Cu (Copper, 1oz, GND)   │  Layer 2 - PLANO GND
  ├─────────────────────────────┤
  │ Core (FR4, 1.0mm)           │
  ├─────────────────────────────┤
  │ In2.Cu (Copper, 1oz)        │  Layer 3
  ├─────────────────────────────┤
  │ Prepreg (dielectric, 0.1mm) │
  ├─────────────────────────────┤
  │ B.Cu (Copper, 1oz, 35μm)    │  Layer 4
  └─────────────────────────────┘
  
  Total thickness: 1.6mm ± 0.15mm
```

#### Material PCB:
- [ ] Material: **FR4** (estándar JLCPCB)
- [ ] Tg: ≥ 140°C
- [ ] Espesor: **1.6mm**
- [ ] Cobre externo: **1oz** (35μm)
- [ ] Cobre interno: **1oz**
- [ ] Acabado superficial: **HASL** (ENIG opcional si presupuesto)

#### Especificaciones de fabricación:
- [ ] **Min track width:** 6 mil (0.15mm)
- [ ] **Min spacing:** 6 mil (0.15mm)
- [ ] **Via drill:** 0.25mm (10 mil)
- [ ] **Via pad:** 0.4mm (16 mil)
- [ ] **Copper-to-edge:** 0.5mm (20 mil)
- [ ] **Solder mask:** Estándar (0.05-0.1mm clearance)
- [ ] **Silkscreen:** Ambos lados
- [ ] **Taladros:** Mapa incluido en Gerber

### ✅ Fase 7: Validación JLCPCB

- [ ] Archivos Gerber validados (sin errores de formato)
- [ ] PCB Preview OK (imagen visual)
- [ ] Componentes disponibles en stock:
  - [ ] R (10kΩ 1/4W): ¿Stock? ¿Precio?
  - [ ] Fusible 2A: ¿Stock? ¿Precio?
  - [ ] HRS DF65: ¿Stock? ¿Precio?
  - [ ] Conectores: ¿Stock? ¿Precio?
- [ ] Presupuesto PCB prototipo (20 unidades): ¿OK?
- [ ] Tiempo de entrega: ¿Aceptable?

---

## 🚨 LUGARES CRÍTICOS DONDE NECESITAS ATENCIÓN

### 🔴 CRÍTICO (Sin esto no funciona):

| # | Tarea | Responsabilidad | Deadline |
|---|-------|-----------------|----------|
| 1 | Crear símbolo HRS DF65 | Tú (KiCad Symbol Editor) | Antes Step 3 |
| 2 | Crear símbolo BM28B0P6 | Tú (KiCad Symbol Editor) | Antes Step 3 |
| 3 | Conectar redes en `bloss_hub_main.kicad_sch` | Tú (editar esquema) | Antes Step 4 |
| 4 | Anotar esquema jerárquico | Tú (Tools > Annotate) | Antes Step 6 |
| 5 | Crear footprints personalizados | Tú (Footprint Editor) | Antes Step 6 |
| 6 | Diseñar rutas de potencia (Layout) | Tú (PCB Editor) | Antes Step 8 |
| 7 | Verificar DRC limpio | Tú (Tools > DRC) | Antes Step 8 |

### 🟡 IMPORTANTE (Afecta calidad/confiabilidad):

| # | Tarea | Responsabilidad | Nota |
|---|-------|-----------------|------|
| 8 | Validar ancho de pista (1A@2V) | Tú (calcular) | Mínimo 20 mil a 1oz |
| 9 | Separar SENSE de potencia | Tú (Layout) | Kelvin sensing crítico |
| 10| Verificar silkscreen legible | Tú (revisar) | Altura ≥0.8mm |
| 11| Generar BOM correcto | Tú (exportar + editar) | Especificar opción de conector |
| 12| Validar con JLCPCB | Tú (subir archivo) | Component availability |

---

## 📋 TEMPLATE: EMAILS A MANDAR

### Email 1: A JLCPCB (Consulta preliminar)
```
Asunto: Quote Request - 4-Layer PCB Prototype (20 units)

Hola,

Necesito fabricar 20 unidades de prototipo PCB con:
- Dimensiones: 200mm × 100mm
- Capas: 4
- Material: FR4 1.6mm
- Cobre: 1oz interno/externo
- Acabado: HASL (or ENIG quote?)

Componentes que necesito verificar disponibilidad:
1. Resistor 10kΩ 1/4W THT (8x)
2. Fusible 2A THT [MODELO POR DEFINIR] (8x)
3. Conector Hirose DF65-4P-1.7V(21) (8x) - O alternativa disponible
4. Headers 2.54mm

¿Pueden confirmar:
a) Disponibilidad y precio
b) Lead time estimado
c) Si necesitan más especificaciones

Archivos Gerber serán entregados en 3 días.

Gracias,
[Tu nombre]
```

### Email 2: A tu supervisor/team (Status)
```
Asunto: BLOSS Hub PCB - Estado Rev A

Completado:
✅ Especificación de componentes
✅ Estructura jerárquica KiCad (8 bloques)
✅ Documentación de setup

En progreso (Requiere atención):
🟡 Creación de símbolos personalizados (conectores HRS/BM28)
🟡 Diseño layout PCB
🟡 Validación DRC

Timeline estimado:
- Símbolos + Layout: 2-3 días
- DRC + BOM: 1 día
- Validación JLCPCB: 1 día
- Envío a fabricar: [+1 día]

ETA prototipo: ~3-4 semanas (incluyendo shipping desde China)

¿Necesitas revisar antes del envío a JLCPCB?
```

---

## 🔧 TROUBLESHOOTING COMÚN

### Problema: "Símbolo no encontrado" (en esquema)
**Solución:**
1. Ir a `Preferences > Manage Symbol Libraries`
2. Verificar que `bloss_local_symbols` está en la lista
3. Si no, agregarlo: `${KIPRJMOD}/libraries/kicad_sym`

### Problema: "Footprint no asignado" a componente
**Solución:**
1. En PCB: `Tools > Assign Footprints`
2. Seleccionar componente sin footprint
3. Buscar en `Device:` o `bloss_local_footprints:`
4. Si no existe, crear en Footprint Editor

### Problema: DRC falla con "Track too close to..."
**Solución:**
1. Aumentar ancho de pista (minimum 6 mil)
2. O aumentar espaciamiento entre pistas
3. Revisar reglas DRC: `Tools > DRC > Constraint levels`

### Problema: GND no está común entre bloques
**Solución:**
1. Usar etiquetas globales `GND` en CADA bloque
2. O conectar con wire grueso en esquema principal
3. Verificar en `Inspect > Net Navigator` que todas las conexiones están unidas

---

## 📞 CONTACTO Y DUDAS

Si tienes problemas con cualquier paso:
1. Revisa `SETUP_INSTRUCTIONS.md` (guía paso a paso)
2. Revisa `COMPONENT_SPECIFICATIONS.md` (detalles de componentes)
3. Consulta KiCad docs: https://docs.kicad.org
4. Abre issue en el proyecto

---

**Última actualización:** 2026-06-25  
**Estado:** Checklist completo, listo para fabricación  
**Versión PCB:** Rev A (Prototipo)
