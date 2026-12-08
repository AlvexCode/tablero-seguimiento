# Tablero de seguimiento · Siigo Aspel

App web del equipo comercial para ver ventas, ranking, proyección, comisiones de Siigo Fiscal, seguimientos del CRM y malla de turnos.

**Página:** https://alvexcode.github.io/tablero-seguimiento/

## Cómo se actualiza

| Qué cargar | Dónde | Archivo |
|---|---|---|
| Reporte de ventas | Equipo → "Reporte de ventas del equipo" | El archivo de ventas del mes (.csv, .ods o .xlsx) tal como lo comparten, o el REPORTE DE VENTAS del mes |
| Malla de turnos | Malla de turnos → "Carga la malla de turnos" | Hoja de turnos con Fecha, Ejecutivo y franjas de 15 minutos |
| Seguimientos | Seguimientos → "Carga tus seguimientos" | Reporte del flujo de trabajo del CRM (.xls) |

Solo se cargan estos tres archivos. Todo lo demás (meta de $99,900, los 14 asesores con novedades y Equipo Élite, categorías de producto, tabla de comisiones, semanas del incentivo y días hábiles de lunes a viernes) está fijo dentro del tablero, igual que en el REPORTE DE VENTAS DICIEMBRE 2026.

## Reporte del mes

Mismas hojas del Excel, calculadas con las ventas cargadas: **Top** (ranking por Siigo Fiscal y luego ACV), **Proyección** (por ejecutivo, del día y escenarios 100/90/80 %), **SEG** (por asesor y por día), **Productos** (por producto, modalidad y categoría) y **Parámetros**. Las comisiones y el incentivo semanal están en **Comisiones e incentivos**.

## Plantillas y transferencias

Sección siempre disponible en el menú (no hace falta elegir nombre):

- **Plantillas:** venta cruzada (cliente con distribuidor), distribuidor, creación de cliente en Synergy y propuesta comercial + cotización. Se llenan los datos, se revisa el texto y se copia con un clic.
- **Transferencias:** skills con sus líneas y motivos, con buscador (ej. "refacturación", "Telmex", "nube") y botón para copiar la línea o el skill.

## Comisiones Siigo Fiscal (tabla de diciembre)

- Básico = SF Pyme y Empresarial · Premium = SF Corporativo y Despachos · solo tipo "Nuevo".
- Mensuales: tarifa fija desde la primera venta ($20,000 Básico · $40,000 Premium COP); no suben el tramo.
- Semestral + anual: se acumulan por categoría para elegir el tramo; la tarifa aplica a todas esas unidades.
- Otros productos: se pagan desde 5 fiscales semestrales/anuales. Pago = ACV de otros × % del tramo (3 %, 4 %, 5 %, 6 %) × 210.
- Incentivo semanal Élite: 4 = $137,000 · 5–7 = $320,000 · 8 o más = $630,000 · bono de $500,000 con 12 o más en el mes.

## Privacidad

Los datos se guardan solo en el navegador de cada persona; no se suben a ningún servidor.
