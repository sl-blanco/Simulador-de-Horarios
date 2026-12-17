# Simulador de Horarios

Aplicación web interactiva para armar, probar y comparar horarios académicos de lunes a sábado.

🔗 **Pruébela en línea:** https://sl-blanco.github.io/Simulador-de-Horarios/

## Características

* **Gestión de materias y grupos**
  * Creación, edición, personalización de color y eliminación de materias (hasta 100).
  * Múltiples opciones o grupos horarios por materia (hasta 100), activables de forma individual y editables en línea.
  * Configuración de varias franjas horarias por opción (día de lunes a sábado, hora de inicio y hora de fin), con aviso visual si la hora de fin no es mayor que la de inicio.
* **Calendario semanal interactivo**
  * Cuadrícula de lunes a sábado de `05:00` a `19:00` dividida en intervalos de 15 minutos.
  * Actualización en tiempo real de los bloques según las materias activas, reparto de ancho ante coincidencias y detalle al pasar el cursor.
  * Descarga del horario como imagen (`horario.png`) con un solo clic.
* **Detección automática de conflictos**
  * Identifica cruces entre materias activas en el mismo día y tramo horario.
  * Resalta los bloques afectados, muestra el estado general (`Sin conflictos` o cantidad de choques) y detalla cada conflicto detectado.
* **Persistencia e intercambio en JSON**
  * Guardado automático en `localStorage`.
  * Exportación a `horarios.json` e importación desde archivos `JSON` con validación de formato y confirmación antes de sobrescribir.
* **Interfaz adaptable y personalizada**
  * Diseño oscuro con tipografía JetBrains Mono y favicon propio.
  * Panel lateral ajustable (arrastrando su borde) y colapsable con el botón `☰`; el ancho se recuerda entre sesiones.
  * Adaptado a escritorio y pantallas móviles.

## Uso

Solo necesita un navegador moderno (Chrome, Edge, Firefox o Safari). No hay que instalar nada.

### 1. Abrir el simulador

* **En línea (recomendado):** ingrese a https://sl-blanco.github.io/Simulador-de-Horarios/. No requiere descargar nada y siempre muestra la versión más reciente.
* **Sin conexión:** en la página del repositorio, pulse el botón verde **`<> Code`** y elija **Download ZIP**. Descomprima el archivo (clic derecho → **Extraer todo...**) y haga doble clic en `index.html`. No lo abra desde dentro del ZIP.

### 2. Armar su horario

1. Pulse **+ Materia**, póngale nombre y color, y despliéguela con `▾`.
2. Dentro de la materia pulse **+ Opción horaria** (un grupo), edítela con `✎` y agregue sus días y horas con **+ Franja horaria**.
3. Active con el círculo la opción que quiere probar: aparecerá en el calendario. Si hay cruces, se marcan en rojo.
4. Pulse **Descargar Imagen** para guardar su horario, o **Exportar JSON** para tener un respaldo (se recupera con **Importar JSON**).

> Sus datos se guardan en el navegador y dispositivo que utilice, y no se comparten entre la versión en línea y la descargada. Exporte el JSON si desea conservarlos o pasarlos a otro equipo.

## Nota Importante

*Desarrollado con asistencia de IA*