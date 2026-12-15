---
name: reporte-para-areas
description: Llena las plantillas de reporte que piden otras áreas (Registros Académicos, Calidad, Bienestar u otras) a partir de un consolidado de la carrera, respetando exactamente el formato de cada plantilla y verificando totales. Úsala cuando el usuario pida llenar, preparar o generar un reporte o Excel para otra área desde un consolidado.
---

# Reporte para áreas

Convierte un consolidado de la carrera en los Excel que pide cada área, sin cambiar su formato.

## Entradas
- Un consolidado (Excel o CSV) con datos por curso y sección.
- Una o más plantillas de área (Excel). Si el usuario no las adjunta, usa las de la carpeta `assets/` de esta Skill; si ninguna corresponde, pídelas.

## Plantillas incluidas (assets/)
- `plantilla-registros-academicos.xlsx`
- `plantilla-calidad-acreditacion.xlsx`

Son las plantillas de ejemplo del taller. Al adaptar la Skill, reemplázalas por las plantillas reales de tus áreas.

## Pasos
1. Lee cada plantilla completa, incluidas las hojas de instrucciones. Anota: hoja destino, fila de encabezados, fila de inicio de datos, columnas en orden, fórmulas o filas de totales, formato de fechas y decimales.
2. Mapea cada columna de la plantilla a una columna o cálculo del consolidado. Si una columna no tiene fuente clara, pregunta antes de inventarla.
3. Llena la plantilla en una copia, sin agregar, quitar ni reordenar columnas, y sin cambiar nombres de hojas.
4. Completa los campos de cabecera (carrera, periodo, fecha) con lo que dé el usuario o el consolidado; la fecha en el formato que pida la plantilla.
5. Verifica con código antes de entregar:
   - Los totales por curso, por ciclo y de la carrera coinciden con el consolidado.
   - Ningún valor quedó vacío sin explicación.
   - Porcentajes y tasas usan la fórmula indicada en las instrucciones de la plantilla.
6. Guarda cada archivo como `<nombre-plantilla>-<AAAA-MM-DD>.xlsx` en la carpeta que indique el usuario.

## Entrega
- Los Excel llenos.
- Una tabla corta de verificación: total en consolidado, total en reporte, coincide (sí/no).
- Lista de supuestos y datos faltantes.

## Reglas
- Nunca envíes el reporte por correo: deja un borrador si el usuario lo pide.
- No incluyas datos personales de estudiantes en reportes agregados.

## Errores conocidos
Agrega aquí cada caso nuevo que falle.
- No pegues valores sobre las celdas con fórmulas de totales: consérvalas y verifica su resultado.
- Las cabeceras con celdas combinadas se rompen si se insertan filas encima: llena desde la fila de inicio de datos.
- Respeta el formato de fecha de cada plantilla; no asumas el mismo en todas.
- Si una hoja de instrucciones define una tasa o porcentaje, usa esa fórmula y no la habitual.
