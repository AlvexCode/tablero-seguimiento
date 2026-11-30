# Tablero de seguimiento comercial

Tablero interactivo estilo Power BI para el seguimiento diario de una ejecutiva comercial: cumplimiento de la meta, plan de cierre, seguimientos del CRM, ventas, equipo y malla de turnos. Es una sola página (`index.html`) sin servidor: los archivos se leen dentro del navegador y nada se envía a internet.


## Páginas

| Página | Qué muestra |
|---|---|
| **Resumen** | Conclusiones automáticas, tarjetas con cambio frente a la carga anterior, ventas diarias + acumulado contra la meta, medidor de cumplimiento, embudo por avance, origen y antigüedad del atraso. |
| **Plan de cierre** | Simulador: porcentaje de cierre por nivel de avance y ticket promedio → cierre estimado del mes, ventas que faltan y cobertura del pipeline. Orden de llamadas sugerido. |
| **Seguimientos** | Tira de días, filtros por estado y avance, buscador, cambio de avance y copia de IDs o de la tabla para Excel. |
| **Ventas** | ACV por producto, grupo y modalidad, filtro por semana y detalle de ventas. |
| **Equipo** | Cumplimiento y proyección de cada asesor, ticket, Fiscal nuevo y cuartil. |
| **Malla de turnos** | Formato de la hoja de turnos (leyenda, cédula, nombre, turno y bloques por día) con descarga en PNG y Excel. |
| **Pausa activa** | Respiración guiada de un minuto. |

Al tocar una barra o un día del gráfico se filtran las demás visualizaciones; el filtro activo aparece arriba y se quita con ✕.

## Archivos que reconoce

Se cargan con **Actualizar datos** (puedes arrastrar varios a la vez). Cada archivo se identifica por sus columnas:

- **Seguimientos del CRM**: exportación `.xls` del flujo de trabajo (columnas `Fecha`, `Fecha inicio`, `ID`, `Cuenta`, `Libre: Texto 7` = avance, `Libre: Texto 2` = origen…).
- **Ventas**: hoja con `Ejecutivo`, `Fecha de Reporte`, `Producto`, `ACV / ANUAL`, `Grupo`, `Tipo`…
- **Metas**: hoja con `Asesor`, `Meta`, `Al corte`, `Días hábiles real/total`.
- **Malla de turnos**: `Mes`, `Dia semana`, `Fecha`, `Ejecutivo` y columnas de 15 minutos (`10:00`, `10:15`…). Códigos: O, A, I, E, S, D.

Formatos: `.xls`, `.xlsx`, `.ods`, `.csv`.

## Publicarlo con GitHub Pages

1. Crea un repositorio y sube esta carpeta (`index.html`, `README.md`, `.gitignore`).
2. En el repositorio: **Settings → Pages → Build and deployment → Source: Deploy from a branch**, rama `main`, carpeta `/ (root)`.
3. En un par de minutos queda en `https://<tu-usuario>.github.io/<nombre-del-repo>/`.

También funciona abriendo `index.html` directamente en el navegador.

## Dónde se guardan los datos

- **Fuera de Claude** (GitHub Pages o archivo local): en el `localStorage` de tu navegador. Solo quedan en ese navegador y ese equipo; si borras los datos del navegador, vuelves a subir los reportes.
- **Dentro de Claude** (artefacto): en la base de datos privada del artefacto, visible solo para la dueña.

> ⚠️ Los reportes tienen nombres, teléfonos y RFC de clientes. No los subas al repositorio: el `.gitignore` ya excluye `.xls`, `.xlsx`, `.ods` y `.csv`. Si el repositorio es público, cualquiera puede ver lo que subas.

## Ajustes

En **Actualizar datos** puedes cambiar la meta mensual ACV, la meta de unidades Fiscal nuevo y los días hábiles del mes. Los días hábiles se calculan solos con los festivos de México (1 ene, 1.er lunes de feb, 3.er lunes de mar, 1 may, 16 sep, 3.er lunes de nov, 25 dic).

## Librerías

- [SheetJS 0.18.5](https://sheetjs.com) para leer Excel y ODS (CDN de cdnjs).
- [ExcelJS 4.4.0](https://github.com/exceljs/exceljs) para descargar la malla en Excel (se carga solo al usarla).
