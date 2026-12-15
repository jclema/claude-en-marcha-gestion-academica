---
name: validador-de-horarios
description: Valida un horario sugerido contra la disponibilidad docente y reglas de programación (cruces de docente, aula y ciclo, disponibilidad, carga máxima), propone ajustes sin conflictos nuevos y entrega el horario ajustado en Excel. Úsala cuando el usuario pida revisar, validar o ajustar un horario académico.
---

# Validador de horarios

## Entradas
- Horario sugerido: curso, sección, ciclo, tipo (obligatorio/electivo), docente, aula, día, hora de inicio y fin.
- Disponibilidad docente: docente, día, desde, hasta y carga máxima semanal.
- Reglas de la carrera. Si el usuario no da otras, usa las predeterminadas.

## Reglas predeterminadas
- R1. Un docente no dicta 2 clases que se superponen.
- R2. Un aula no tiene 2 clases que se superponen.
- R3. Una misma sección no tiene 2 sesiones que se superponen.
- R4. Ninguna clase cae fuera de la disponibilidad declarada del docente (toda la sesión debe estar dentro de un bloque).
- R5. Ningún docente supera su carga máxima semanal (suma de horas de todas sus sesiones).
- R6. Los cursos obligatorios del mismo ciclo no se superponen entre sí.

Dos sesiones se superponen si el mismo día `inicio_a < fin_b` y `inicio_b < fin_a`. Las sesiones contiguas (una termina 11:00, otra empieza 11:00) no se superponen.

## Pasos
1. Normaliza días y horas. Lista cualquier dato faltante o mal escrito.
2. Evalúa cada regla con código, de forma sistemática, par por par, y registra cada conflicto: regla, curso, sección, docente, aula, día, hora, gravedad (alta si impide dictar la clase; media si requiere ajuste de carga o electivos).
3. Propón un ajuste por conflicto: mover de día u hora dentro de la disponibilidad, cambiar aula libre o reasignar sección. Justifica cada ajuste.
4. Aplica los ajustes en una copia del horario y **vuelve a validar las 6 reglas**. Repite hasta tener cero conflictos o explica cuál no tiene solución sin una decisión de la Dirección.
5. Resalta en amarillo las filas cambiadas en el Excel ajustado.

## Entrega
- Tabla de conflictos.
- Tabla de ajustes propuestos con justificación.
- `horario-ajustado-<AAAA-MM-DD>.xlsx`.
- Confirmación de la revalidación: conflictos restantes = 0, o lista de los que requieren decisión.

## Reglas
- No publiques ni envíes el horario: la Dirección decide.
- Si una propuesta afecta a un docente que ya avisó una restricción por correo, menciónalo.

## Errores conocidos
Agrega aquí cada caso nuevo que falle.
- Las horas pueden venir como texto ("08:00") o como hora de Excel: normalízalas antes de comparar.
- Sesiones contiguas no son un cruce.
- Un ajuste puede crear un conflicto nuevo en otra regla: por eso se revalidan las 6 después de cada ronda.
- La carga máxima es por docente y viene en la disponibilidad; no asumas un valor único para todos.
- Los días pueden venir con o sin tilde o abreviados (Miércoles, Miercoles, Mié): unifícalos.
