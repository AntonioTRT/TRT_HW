# BLOSS Hub - Especificaciones de componentes Rev A

## 📦 Lista de componentes por canal (x8 canales)

### Componentes por canal (BAT_1 a BAT_8):

| Designador | Componente | Valor | Tipo | Cantidad | Notas |
|------------|-----------|-------|------|----------|-------|
| R1-R8 | Resistor Pull-down | 10kΩ | THT 1/4W | 8 | NTC divisor resistivo |
| F1-F8 | Fusible | 2A | THT rearmable | 8 | Protección por canal |
| J1-J8 | Conector Batería | HRS DF65 OR BM28 | THT | 8 | **Opción A o B** (ver abajo) |
| Conector SENSE | — | — | Header 2x1 | 16 | 8 canales x 2 pines (SENSE+/-) |
| Conector NTC | — | — | Header 2x1 | 16 | 8 canales x 2 pines (NTC+/-) |

**Total componentes activos Rev A: 3 por canal (R, F, J) = 24 componentes**

---

## 🔌 CONECTORES - OPCIÓN A vs OPCIÓN B

### Opción A: Hirose DF65-4P-1.7V(21)

```
Especificación técnica:
├─ Fabricante: Hirose Electronics
├─ Referencia: DF65-4P-1.7V(21)
├─ Tipo: Right angle header
├─ Paso (pitch): 1.7mm
├─ Pines: 4
├─ Voltaje nominal: 250V
├─ Corriente nominal: 3A
├─ Temperatura: -30°C to +80°C
├─ Plating: Gold
└─ Formato: 1x4 single row

Pinout esperado:
  [1] BATT+ (Rojo)
  [2] BATT- (Negro)
  [3] Shield/GND (Opcional)
  [4] GND (Negro)

Datasheet: Buscar en Hirose.co.jp
          Código: DF65-0700PC (similar)
```

**Footprint KiCad ya creado en el repo:**
- `bloss_connectors:HRS_DF65-4P-1.7V_1x04_P1.70mm_Placeholder`
- Tipo: THT
- Pitch entre pads: 1.7mm
- Estado: placeholder utilizable para enrutar prototipo, pendiente verificar detalles mecánicos del housing

---

### Opción B: BM28B0P6-10DP2-0P35V53

```
Especificación técnica:
├─ Fabricante: [Verificar - buscar en datasheet]
├─ Referencia: BM28B0P6-10DP2-0P35V53
├─ Tipo: [Flexible - Ver datasheet]
├─ Paso (pitch): 0.35mm ⚠️ MUY PEQUEÑO
├─ Pines: 10 según el número de parte
├─ Voltaje nominal: [Especificar]
├─ Corriente nominal: [Especificar]
├─ Temperatura: [Especificar]
└─ Plating: [Especificar]

Pinout:
  [1] BATT+
  [2] BATT-
  [3] Shield
  [4] GND
  [5-10] Por confirmar / no usar en Rev A

⚠️ ATENCIÓN: Paso 0.35mm es MUY pequeño
    Recomendación: Usar Opción A (1.7mm) más práctica
    
Datasheet: `datasheet/Preliminary Data Sheet CP1654 A4X.pdf`
```

**Footprint KiCad ya creado en el repo:**
- `bloss_connectors:BM28B0P6-10DP2-0P35V53_1x10_P0.35mm_Placeholder`
- Tipo: SMD placeholder
- Pitch entre pads: 0.35mm
- Estado: NO fabricable todavía sin confirmar drawing exacto, shell pads y keepout

---

## 🔧 DECISIÓN RECOMENDADA PARA REV A:

**→ USAR OPCIÓN A (Hirose DF65-4P-1.7V)**

**Razones:**
- ✅ Paso 1.7mm es más práctico para soldadura manual
- ✅ Menos riesgo de shorts en prototipo
- ✅ Disponibilidad en distribuidores estándar (Mouser, Digi-Key)
- ⚠️ Opción B (0.35mm) es muy pequeña para THT prototipo

---

## 🪫 FUSIBLES (2A THT)

### Especificaciones:
```
Parámetro               Valor
───────────────────────────────────
Corriente nominal       2A (sobre 1A de operación)
Tipo                    Rearmable (PTC) o no rearmable
Voltaje nominal         250V AC
Capacidad de corte      AIC: 10A mínimo
Formato                 THT ⌀5mm x 20mm
Temperatura operación   -20°C a +70°C (típico)
Tiempo respuesta        < 1 segundo a 2x corriente
```

### Opciones comunes en JLCPCB:

| Fabricante | Referencia | Tipo | Características |
|-----------|-----------|------|-----------------|
| Littelfuse | 256 series | THT | Rápido, popular |
| Wickmann | 868 series | THT | Estándar |
| Bourns | CRF | THT | Rearmable PTC |

**Footprint:** `Device:Fuse_THT_Littlefuse_256`

**⚠️ Acción requerida:** Confirmar disponibilidad en JLCPCB para fusible 2A THT

---

## 🌡️ RESISTORES (NTC + Pull-down)

### Especificaciones por canal:

```
Componente    Valor    Tolerancia   Potencia   Tipo
──────────────────────────────────────────────────
R (pull-down) 10kΩ     ±5%         1/4W       THT
                        ±1%                    (mejor)
```

### Esquema de conexión (Divisor resistivo):

```
         +Vref (3.3V típico desde DAQ)
           |
           R (10kΩ)
           |
    ┌──────┴──────┬─── SENSE_OUT → al DAQ ADC
    |             |
   NTC           GND (tierra común)
  (10kΩ)
    |
   GND
```

**Voltaje de salida típico:**
- @ 25°C: Vout ≈ 1.65V
- @ 20°C: Vout ≈ 1.72V
- @ 45°C: Vout ≈ 1.58V

**Footprint:** `Device:R_Axial_DIP_L6.3mm_D2.4mm_P7.62mm_Horizontal`

---

## 🔗 CONECTORES DE SALIDA (Principales)

> ⚠️ **Nota de vigencia (post-layout):** las secciones siguientes fueron escritas como
> planificación ANTES de existir el layout real. El pinout, nombres de red y número de
> conectores implementados difieren de lo aquí descrito (ej. el conector SENSE real es
> `JSA1`/`JSB1`, dos headers 1x4, no un header 2x8 único; y la red `SENSE` transporta la
> corriente de carga/descarga pre-fusible, no es una señal Kelvin de bajo nivel separada).
> Para el pinout y la arquitectura de red verificados contra el `.kicad_pcb` real, usar
> **`PINOUT.md`** como fuente de verdad. Esta sección se conserva solo como contexto histórico
> del diseño planeado.

### En el esquema principal (`bloss_hub_main.kicad_sch`), agregar:

#### 1. **Conector de Baterías (entrada):**
```
Opción A: 8 conectores individuales
  J_BAT_1, J_BAT_2, ..., J_BAT_8
  Tipo: Header 2x1 (BATT+, BATT-)

Opción B: 1 conector multiplexado de 16 pines
  J_BATT_IN (2 pines × 8 canales)
  Tipo: Header 2x8 o terminal block
```

**Recomendación:** Opción A (más claro en PCB)

#### 2. **Conector SENSE (salida de voltaje):**
```
J_SENSE_OUT: Header 2x8 (16 pines)
  Pin 1-2:   SENSE+_CH1 / SENSE-_CH1
  Pin 3-4:   SENSE+_CH2 / SENSE-_CH2
  ...
  Pin 15-16: SENSE+_CH8 / SENSE-_CH8

Conexión a DAQ o DAQ-PXI
```

#### 3. **Conector NTC (salida de temperatura):**
```
J_NTC_OUT: Header 2x8 (16 pines)
  Pin 1-2:   NTC_OUT_CH1 / GND
  Pin 3-4:   NTC_OUT_CH2 / GND
  ...
  Pin 15-16: NTC_OUT_CH8 / GND

Conexión a DAQ (canales analógicos)
```

#### 4. **Conector PSU (entrada externa):**
```
J_PSU: Terminal block o header 2x1
  Pin 1: +Vref (3.3V o 5V)
  Pin 2: GND

Alimentación para divisor resistivo (opcional en Rev A)
```

---

## 📏 DIMENSIONES Y LAYOUT

### Especificaciones PCB Rev A:

```
┌─────────────────────────────────────┐
│  BLOSS Hub - Battery Test PCB       │
│                                     │
│  Dimensiones: 200mm × 100mm        │
│  Capas: 4                           │
│  Espesor: 1.6mm (estándar)         │
│  Cobre: 1oz/1oz (interno/externo)  │
│                                     │
│  Agujeros montaje: 6 (M3)          │
│  ┌───────────────────────────────┐ │
│  │                               │ │
│  │    BAT_1   BAT_2             │ │  Row 1 (BAT_1 - BAT_4)
│  │    BAT_3   BAT_4             │ │
│  │                               │ │
│  │                               │ │
│  │    BAT_5   BAT_6             │ │  Row 2 (BAT_5 - BAT_8)
│  │    BAT_7   BAT_8             │ │
│  │                               │ │
│  └───────────────────────────────┘ │
│                                     │
│  [SENSE] [NTC] [GND] [PSU]  OUT    │
│   (Lateral bottom)                  │
└─────────────────────────────────────┘
```

### Distribución de componentes:

**Matriz 2x4 (recomendada):**
```
200mm
┌────────────────────────────────┐
│ 50mm │ 50mm │ 50mm │ 50mm     │
├──────┬──────┬──────┬──────┐   │
│ BAT1 │ BAT2 │ BAT3 │ BAT4 │   │ 50mm
├──────┼──────┼──────┼──────┤
│ BAT5 │ BAT6 │ BAT7 │ BAT8 │   │ 50mm
└──────┴──────┴──────┴──────┘   │
        Conectores OUT (10mm)    │
└────────────────────────────────┘
100mm
```

**Componentes por bloque (5x5mm):**
```
[R] - Resistor 10k (vertical)
[F] - Fusible 2A
[J] - Conector batería (2 pines lado entrada)
```

---

## 🎯 CHECKLIST DE COMPONENTES ANTES DE PEDIR A JLCPCB

- [ ] **Resistores 10kΩ 1/4W THT:** 8x (JLCPCB part available)
- [ ] **Fusibles 2A THT:** 8x (Verificar modelo exacto)
- [ ] **Conectores HRS DF65-4P-1.7V:** 8x
- [ ] **Headers 2x1 (SENSE):** 8x (para lecturas)
- [ ] **Headers 2x1 (NTC):** 8x (para temperatura)
- [ ] **Header 2x8 o Terminal block (entrada/salida):** 4x

**Total de componentes pasivos Rev A: 24-28 piezas**

---

## 🚀 PRÓXIMOS PASOS

1. ✅ Crear símbolos de conectores en KiCad
2. ✅ Asignar footprints correctos
3. ✅ Hacer layout del PCB (4 capas)
4. ✅ Generar BOM detallado
5. ✅ Validar con JLCPCB (component availability)
6. ✅ Enviar archivos Gerber

---

**Última actualización:** 2026-06-25  
**Rev:** A (Prototipo)
