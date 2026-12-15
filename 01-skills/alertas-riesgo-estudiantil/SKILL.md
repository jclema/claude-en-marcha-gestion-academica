---
name: alertas-riesgo-estudiantil
description: Detecta alumnos en riesgo académico cruzando notas parciales y asistencia de todas las asignaturas, aplica criterios de riesgo (alto, medio, bajo) y construye un dashboard con filtros por ciclo, curso y sección, identificando a los estudiantes solo por código. Úsala cuando el usuario pida alumnos en riesgo, alertas tempranas o un dashboard de rendimiento estudiantil.
---

# Alertas de riesgo estudiantil

## Criterios predeterminados (ajústalos al reglamento del usuario)
- **Alto:** promedio parcial menor a 11 en 2 o más cursos, o más de 30% de inasistencias en un curso.
- **Medio:** promedio parcial menor a 11 en 1 curso, o entre 20% y 30% de inasistencias en un curso.
- **Bajo:** sin alertas.

## Pasos
1. Une notas y asistencia por código de estudiante, curso y sección. Reporta filas que no cruzan.
2. Calcula por estudiante: cursos con promedio menor a 11, máximo porcentaje de inasistencia y nivel de riesgo, con los cursos que disparan cada alerta.
3. Construye un dashboard interactivo:
   - Indicadores: total de estudiantes, alto, medio, bajo.
   - Filtros por ciclo, curso y sección.
   - Tabla de riesgo alto con cursos que disparan la alerta.
   - Gráfico de estudiantes en riesgo por curso.
   - Fuente y fecha de corte de cada número.
4. Propón una acción por estudiante en riesgo alto (tutoría, reunión, derivación a Bienestar) como borrador.

## Reglas de datos
- Solo códigos anonimizados. Si el archivo trae nombres, pide anonimizar antes de seguir.
- Con datos reales, no generes enlaces públicos: comparte solo dentro de la institución o exporta agregados sin códigos.
