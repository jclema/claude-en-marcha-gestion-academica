---
name: seguimiento-docente
description: Arma un tablero de cumplimiento docente con semáforo (verde, amarillo, rojo) desde Canvas o sus exportes: notas cargadas a tiempo, materiales publicados, tareas sin calificar y asistencia docente; y redacta recordatorios en borrador. Úsala cuando el usuario pida revisar el cumplimiento de docentes, el seguimiento en Canvas o recordatorios a docentes.
---

# Seguimiento docente

## Fuentes
- Canvas vía Composio, en modo solo lectura, o sus exportes: cursos, evaluaciones (fecha y fecha de publicación de notas), módulos por semana y tareas sin calificar.
- Registro de asistencia docente.
- Criterios de cumplimiento de la carrera. Si no los hay, usa estos:

| Indicador | Verde | Amarillo | Rojo |
| --- | --- | --- | --- |
| Notas cargadas tras la evaluación | 7 días o menos | 8 a 10 días | Más de 10 días o sin cargar |
| Materiales de la semana | Antes del día de clase | El día de clase | No publicados o después |
| Tareas sin calificar | 0 a 5 | 6 a 15 | Más de 15 |
| Asistencia docente del mes | Sin faltas | 1 falta justificada | Faltas sin justificar |

## Pasos
1. Fija la fecha de corte: la que diga el usuario o la que traigan los criterios de la carrera; si no hay, hoy. Declárala en el resultado.
2. Calcula cada indicador con código, no a ojo, por sección y con su evidencia (evaluación y fechas, semana, número de entregas, fecha de la falta).
3. Estado del docente = el peor color entre sus indicadores y secciones.
4. Ordena: rojos primero, luego amarillos; dentro de cada color, por días de atraso.
5. Guarda la tabla como Excel si el usuario indica carpeta.
6. Si el usuario lo pide, redacta un recordatorio por docente en amarillo o rojo: qué falta, curso, desde cuándo y el plazo del reglamento, sin tono de reclamo. Solo borradores.

## Entrega
- Tabla por docente: docente, curso-sección, indicador, color, evidencia, acción sugerida.
- Los 5 casos más críticos arriba.

## Reglas
- Nunca modifiques Canvas ni envíes correos.
- Si un dato falta en Canvas, márcalo como "sin dato" y no lo cuentes como incumplimiento sin avisar.

## Errores conocidos
Agrega aquí cada caso nuevo que falle.
- Los CSV exportados pueden traer una marca BOM al inicio: el primer encabezado se lee mal si no se limpia.
- Para notas sin cargar, los días se cuentan desde la evaluación hasta la fecha de corte, no hasta hoy.
- Las tardanzas se reportan como observación; no cambian el color.
- "Sin dato" no es incumplimiento: sepáralo y avisa.
- Un docente con varias secciones lleva el peor color entre todas, no el promedio.
