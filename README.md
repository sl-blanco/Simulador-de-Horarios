# Simulador de Horarios

Aplicación web interactiva para armar, probar y comparar horarios académicos de lunes a sábado.

## Características

* **Gestión de materias y grupos**
  * Creación, edición, personalización de color y eliminación de materias (hasta 100).
  * Múltiples opciones o grupos horarios por materia (hasta 100), activables de forma individual y editables en línea.
  * Configuración de varias franjas horarias por opción (día de lunes a sábado, hora de inicio y hora de fin), con aviso visual si la hora de fin no es mayor que la de inicio.
* **Calendario semanal interactivo**
  * Cuadrícula de lunes a sábado de `05:00` a `19:00` dividida en intervalos de 15 minutos.
  * Actualización en tiempo real de los bloques según las materias activas, reparto de ancho ante coincidencias y detalle al pasar el cursor.
* **Detección automática de conflictos**
  * Identifica cruces entre materias activas en el mismo día y tramo horario.
  * Resalta los bloques afectados, muestra el estado general (`Sin conflictos` o cantidad de choques) y detalla cada conflicto detectado.
* **Persistencia e intercambio en JSON**
  * Guardado automático en `localStorage`.
  * Exportación a `horarios.json` e importación desde archivos `JSON` con validación de formato y confirmación antes de sobrescribir.
* **Interfaz adaptable**
  * Diseño oscuro con panel lateral y vista de calendario, adaptado a escritorio y pantallas móviles.

## Uso

1. Abre `simulador-horarios.html` en cualquier navegador moderno (no requiere servidor ni instalación de dependencias).
2. Usa **+ Materia** para agregar asignaturas, personaliza su color y nombre, y despliega cada materia para crear o editar sus opciones horarias.
3. Selecciona qué opción probar en cada materia y revisa el calendario superior para comprobar si hay cruces de horario.
4. Usa **Exportar JSON** o **Importar JSON** para respaldar o cargar tus horarios.

### Nota Importante

*Desarrollado con asistencia de IA*