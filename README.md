# Cuadro de Calificación Anual del Trayecto Escolar

Herramienta web para completar desde el celular o la PC el Cuadro de Calificación Anual
(Educación Primaria, Res. N° 0920/19 CGE) y descargarlo como **PDF A4 apaisado**, listo para firmar.

## Qué hace
- Hoja de **Diciembre** (todos los alumnos/as) y de **Febrero** del año siguiente (solo quienes fueron a AIA).
- Año lectivo, títulos, resolución, texto del período, cantidad de filas y firmas editables desde la pestaña *Escuela*: no hay que tocar el código cuando cambia el año.
- Se elige la nota de **6 a 10** o **EPAC** (En Proceso de Apropiación de Contenidos) en cada área y en los talleres (6 columnas como el formulario oficial, hasta 10 si el grado tiene más).
- Observaciones con leyendas editables. Por defecto: Aprobado, Aprobado c/ PPII, No Aprobado, Promoción Directa, Promoción Acompañada y U.P. Res. 174/12 CFE (Res. 0920/19 CGE: Promoción Directa, Promoción Acompañada y Permanencia).
- **EPAC** y **NO APROBADO** salen subrayados en rojo.
- Las filas de alumnos que sobran se anulan automáticamente con **una sola línea diagonal** roja.
- Cuenta alumnos, aprobados y EPAC por área, y calcula los porcentajes en Observaciones.
- Los datos se guardan solo en el navegador de cada docente (no se envía nada a ningún servidor).

## Uso
Abrir la página, completar la pestaña *Escuela*, pegar la lista de alumnos/as y tocar **Descargar PDF**.

## Tecnología
Un solo archivo HTML, sin instalación. Genera el PDF en el navegador con [jsPDF](https://github.com/parallax/jsPDF) 2.5.1 (licencia MIT), incluido en el repositorio como `jspdf.umd.min.js` para no depender de servidores externos.

Si se abre desde WhatsApp u otra app, la página avisa que conviene abrirla en Chrome o Safari para que la descarga funcione.

## Licencia
MIT
