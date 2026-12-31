# Tablero de seguimiento comercial

Tablero interactivo estilo Power BI para el seguimiento diario de una ejecutiva comercial: cumplimiento de la meta, plan de cierre, seguimientos del CRM, ventas, equipo y malla de turnos. Es una sola página (`index.html`) sin servidor: los archivos se leen dentro del navegador y nada se envía a internet.


## Cómo se usa

1. **Inicio · Equipo.** Se sube el **archivo general** (ventas del mes con las hojas de ventas, metas y malla). Se ve el panorama del equipo: ACV y proyección del equipo, cuántos van en camino a la meta, cumplimiento de cada asesor y la tabla con cuartiles.
2. **Elige tu nombre.** Cada asesor toca su tarjeta y entra a **su** tablero.
3. **Sube tus seguimientos.** Dentro de tu tablero cargas el reporte de seguimientos del CRM. Solo se guarda para ti, y si el reporte es de otra persona (columna *Recurso*), no se carga.

Para volver al equipo o entrar como otra persona: **Cambiar de persona** (en el menú) o toca tu nombre arriba.

## Páginas de cada asesor

| Página | Qué muestra |
|---|---|
| **Resumen** | Conclusiones automáticas, tarjetas con cambio frente a la carga anterior, ventas diarias + acumulado contra la meta, medidor de cumplimiento, embudo por avance, origen y antigüedad del atraso. |
| **Plan de cierre** | Simulador: porcentaje de cierre por nivel de avance y ticket promedio → cierre estimado del mes, ventas que faltan y cobertura del pipeline. Orden de llamadas sugerido. |
| **Seguimientos** | Arriba, el tablero por prioridad: tarjetas, gráfica circular de maduración y lista de clientes (rojo más de 90 días, amarillo de 60 a 90, verde menos de 60). Al tocar un cliente se ve su detalle y se modifica. Abajo, el calendario y la agenda. |
| **Ventas** | ACV por producto, grupo y modalidad, filtro por semana y detalle de ventas. |
| **Malla de turnos** | Vista diaria: selector de día, línea de tiempo con el bloque actual resaltado y su avance, “Ahora y lo que sigue”, tiempo por actividad y la semana completa en cuadrícula (toca un día para verlo). Descarga en PNG y Excel con el formato oficial de la hoja de turnos. |
| **Pausa activa** | Respiración guiada de un minuto. |

Al tocar una barra o un día del gráfico se filtran las demás visualizaciones; el filtro activo aparece arriba y se quita con ✕.

> Elegir el nombre **no es un inicio de sesión con contraseña**: sirve para separar la información de cada persona en su propio navegador. Como los datos se guardan en el navegador de cada quien, nadie ve los seguimientos de otro desde su equipo.

## Funciones inteligentes

- **Buscador (Ctrl + K):** encuentra clientes por nombre, ID o teléfono, ventas por RFC o producto, personas del equipo y páginas. Entiende atajos como “atrasados”, “hoy”, “80”, “meta”, “fiscal”, “malla” o “equipo”.
- **Clic = detalle:** las tarjetas, las conclusiones, los anillos, las barras, los días del gráfico, el calendario, los clientes y las personas del equipo abren una ventana emergente con el detalle y acciones rápidas (copiar teléfono, ID o ficha del cliente; cambiar avance; entrar al tablero de una persona). Se cierra con ✕ o Esc.
- **Mover o cerrar seguimientos:** en la ficha de cada cliente puedes moverlo a mañana, a dos días, a una semana o a la fecha que elijas (sin fines de semana ni festivos), o cerrarlo como *Cerré la venta* o *Cerrado sin venta*, con una nota opcional. Atrasados, calendario, agenda y prioridades se recalculan al instante; los cerrados se ven en la pestaña *Cerrados* y se pueden reabrir. Cuando subes un reporte nuevo del CRM, si el CRM ya cambió la fecha de ese seguimiento o ya no aparece, manda lo del CRM.
- **Calendario y agenda:** en Seguimientos, el calendario marca cuántos seguimientos hay por día (rojo: atrasado, azul: hoy y programado) y la agenda muestra los atrasados y los próximos días.

## Alertas de la malla

En **Malla de turnos → Alertas de tu malla** toca **Activar alertas**. Te avisa cuando cambia tu bloque (“Ahora: Almuerzo”) y, si quieres, unos minutos antes (“En 5 min: Outbound”). Puedes elegir la anticipación, activar o quitar el sonido y probar con **Probar alerta**.

- **En GitHub Pages / Chrome:** el navegador pide permiso para notificaciones (elige *Permitir*). Las notificaciones salen aunque estés en otra pestaña u otro programa, **mientras la pestaña del tablero siga abierta** (puede estar minimizada). Si el equipo está en reposo o el navegador está cerrado, no hay avisos.
- **Dentro de la página:** además sale un aviso flotante con sonido y el título de la pestaña parpadea.
- **App de escritorio de Claude:** si abres el tablero desde la app de escritorio de Claude puedes instalarlo como app; ahí las notificaciones son las del sistema.

Las alertas se programan solas con la malla del día de la persona elegida; cada aviso sale una sola vez, aunque recargues la página.

## Archivos que reconoce

Se cargan con **Actualizar datos** (puedes arrastrar varios a la vez). Cada archivo se identifica por sus columnas:

- **Seguimientos del equipo**: Excel con `ID`, `Recurso`, `Cuenta: Nit`, `Creado`, `Fecha inicio` y `Avance negociación`, en una o varias hojas.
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

- **Fuera de Claude** (GitHub Pages o archivo local): en el `localStorage` de tu navegador, separado por persona. Solo quedan en ese navegador y ese equipo; si borras los datos del navegador, vuelves a subir los reportes.
- **Dentro de Claude** (artefacto): en la base de datos privada del artefacto, visible solo para la dueña.

> ⚠️ Los reportes tienen nombres, teléfonos y RFC de clientes. No los subas al repositorio: el `.gitignore` ya excluye `.xls`, `.xlsx`, `.ods` y `.csv`. Si el repositorio es público, cualquiera puede ver lo que subas.

## Meta manual

Cada persona puede escribir su propia meta en **Editar meta** (en la tarjeta *Cumplimiento del mes*, en el detalle de la meta o en *Actualizar datos*):

- **Meta mensual ACV (MXN)** y **meta de unidades Fiscal nuevo**: solo para esa persona; mientras existan, mandan sobre las del archivo general. La tarjeta muestra “(manual)”.
- **Días hábiles del mes**: aplica a todo el equipo; vacío = se calculan solos con los festivos de México (1 ene, 1.er lunes de feb, 3.er lunes de mar, 1 may, 16 sep, 3.er lunes de nov, 25 dic).
- **Usar la del archivo** quita los valores manuales y vuelve a la hoja *Check* del archivo general (si no hay meta en el archivo se usa $99,900).

Antes de guardar se ve una vista previa de cómo quedan el porcentaje, la proyección y la meta diaria.

## Metas, comisiones y Excel

- **Meta ACV por categoría de tiempo:** en *Equipo → Categorías y presupuesto* se asigna la categoría de cada asesor (1 a 12 o >12). Su meta ACV es el presupuesto de esa categoría. Prioridad de la meta: manual, luego categoría, luego hoja Check y por último $99,900.
- **Meta del equipo:** es la suma de las metas de todos. La meta fiscal del equipo es fija (18 unidades) y se edita en el mismo panel.
- **Fiscal nuevo:** solo cuentan las ventas semestrales y anuales de tipo Nuevo, con una meta de 5 por ejecutivo. Quien la cumple se marca en verde: "Fiscal ✓" en Inicio, "✓ 5 de 5" en la tabla y "Meta Fiscal ✓ Cumplida" en su Resumen.
- **Te falta:** cada asesor ve cuánto le falta en ACV y en Fiscal. El equipo ve sus totales.
- **Proyección:** usa los días hábiles reales y totales de la hoja Check del archivo de ventas.
- **Pesos colombianos:** el ACV se muestra en COP con un cambio fijo de 210 por MXN.
- **Comisión en COP:** se calcula con las tarifas de la hoja *Ventas_por_ejecutivo*:
  - Mensual: $20.000 Básico y $40.000 Premium.
  - Semestral y anual: se paga desde la primera y la tarifa por unidad sube según cuántas vendió. Básico y Premium se cuentan por separado.
  - Otros productos: desde 5 fiscales semestrales o anuales, al 3 %, 4 %, 5 % o 6 % del ACV × 210.
  - No incluye el incentivo semanal ni el bono.
- **Descargar Excel:** genera un libro con las hojas Equipo, Categorías, Presupuesto, Mis ventas y Mis seguimientos.

## Página Equipo (dashboard)

- **Barra superior:** mes y corte, selector "Entrar a mi tablero" y botones Excel, Categorías y Archivo.
- **Tarjetas:** ACV, cumplimiento, proyección, Fiscal S/A, ventas, ticket y Fiscal por día. Al tocar una, las gráficas de la página muestran esa métrica; "Volver a la vista general" las regresa.
- **Mezcla Siigo Fiscal:** gráfica circular por ejecutivo, con Básico, Premium y mensual, y la meta en línea punteada.
- **Top, comparación con la meta, barras por día, mapa de calor y productos:** al tocar una persona, un día, una celda o un producto se abre su detalle en una ventana emergente.
- **Tabla completa:** queda plegada al final.

## Plan de cierre (estrategia automática)

Se recalcula con los datos cargados:
- Días hábiles que quedan y estado (en ruta, cerca o en riesgo).
- Tarjetas de Fiscal S/A, ACV, ACV necesario por día frente al ritmo actual, y comisión estimada con lo que ganarías al cumplir la meta fiscal.
- Acciones recomendadas en orden de impacto: Fiscal primero, cerrar los 80 %, convertir los 30 %, recuperar atrasados, subir el ticket y usar el bloque de seguimientos de la malla.
- Meta por cada día restante, en ACV y en Fiscal S/A.

Debajo siguen el simulador y el orden de llamadas.

## Plantillas y skills

- **Plantillas:** propuesta comercial + cotización, venta cruzada, distribuidor y creación de clientes Synergy.
- **Campos:** se llenan en casillas y el texto queda listo para copiar.
- **Edición:** cada plantilla se puede editar y guardar en tu tablero, o restaurar la original. Usa {LLAVES} para los campos.
- **Mis datos:** el nombre de la firma y el teléfono se llenan solos.
- **Skills y líneas de transferencia:** buscador y botones para copiar el skill o el número. Marca nuestro skill y los que son solo para el asesor.

## Página de Comisiones

- **Resumen:** total a ganar en COP, Siigo Fiscal, otros productos y meta fiscal.
- **Siigo Fiscal:** detalle Básico y Premium por mensual, semestral y anual, con la tarifa aplicada.
- **¿De dónde sale tu comisión?:** barra con lo que aporta Básico, Premium y otros productos.
- **Escalera de tarifas:** marca el tramo actual y dice cuánto ganarías con una venta más.
- **Simulador:** suma ventas hipotéticas y muestra la nueva comisión.
- **Ventas Siigo Fiscal del mes:** dice si cada venta cuenta o no, y por qué.
- **Comisiones del equipo:** barras por ejecutivo.
- **Parámetros de comisión (editables):** cambio a COP, tarifas mensuales, tabla semestral/anual, tramos de otros, meta fiscal y presupuesto por categoría.

## Meta ACV por categoría

La meta ACV sale siempre de la categoría de tiempo del asesor. Las categorías del equipo ya vienen cargadas y se pueden cambiar en *Equipo → Categorías y presupuesto*. Solo quien no tiene categoría usa la meta de la hoja Check.

## Malla

Lee la malla con la columna "Ejecutivo" o "Asesor", con o sin "Día semana". Toma la cédula de la columna "Documento". Códigos: O, A, I, E/ENT, S, D, R y X (no disponible).

## Librerías

- [SheetJS 0.18.5](https://sheetjs.com) para leer Excel y ODS (CDN de cdnjs).
- [ExcelJS 4.4.0](https://github.com/exceljs/exceljs) para descargar la malla en Excel (se carga solo al usarla).
