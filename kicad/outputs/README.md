# Archivos Generados para Fabricación

Archivos exportados desde KiCad para enviar a fabricante:

- **gerbers/** - Archivos Gerber (.gbr) para PCB
- **drill/** - Archivos de taladro (.nc/.xln)
- **netlist/** - Netlists (.net) para verificación
- **bom/** - Bill of Materials (.csv/.txt)

## Instrucciones de exportación

### Gerbers (desde KiCad):
1. File → Plot
2. Format: Gerber
3. Output directory: outputs/gerbers/
4. Opciones: Usar unidades en mm

### Drill files:
1. En Plot, seleccionar "Drill marks"
2. O File → Fabrication Outputs → Drill

### BOM:
1. Tools → Generate Bill of Materials
2. Guardar en outputs/bom/
