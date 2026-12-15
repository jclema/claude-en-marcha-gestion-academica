# Skills de gestión académica

| Skill | Bloque | Qué hace | Cómo pedirla |
| --- | --- | --- | --- |
| [triage-correo.zip](https://github.com/jclema/claude-en-marcha-gestion-academica/raw/main/01-skills/triage-correo.zip) | 3 (atajo) | Clasifica y prioriza el correo y deja borradores | "Haz mi triage de correo" |
| [seguimiento-docente.zip](https://github.com/jclema/claude-en-marcha-gestion-academica/raw/main/01-skills/seguimiento-docente.zip) | 4 (atajo) | Tablero de cumplimiento docente con semáforo | "Arma el tablero de cumplimiento docente" |
| [reporte-para-areas.zip](https://github.com/jclema/claude-en-marcha-gestion-academica/raw/main/01-skills/reporte-para-areas.zip) | 5 | Llena plantillas de otras áreas desde un consolidado | "Llena el reporte para [área]" |
| [validador-de-horarios.zip](https://github.com/jclema/claude-en-marcha-gestion-academica/raw/main/01-skills/validador-de-horarios.zip) | 7 | Detecta cruces y propone un horario ajustado | "Valida este horario" |
| [alertas-riesgo-estudiantil.zip](https://github.com/jclema/claude-en-marcha-gestion-academica/raw/main/01-skills/alertas-riesgo-estudiantil.zip) | 8 (atajo) | Alumnos en riesgo y dashboard | "Dame los alumnos en riesgo" |

Los enlaces de la tabla descargan el ZIP directamente.

## Cómo instalarlas
1. Descarga el ZIP con Google Chrome. En Safari el ZIP se descomprime solo y después no se puede subir.
2. En Claude: Customize > Skills > + > Upload a skill. Sube el ZIP sin descomprimirlo.
3. Verifica que el interruptor quede encendido.

## Cómo están hechas
Cada Skill tiene una descripción que dice cuándo usarla, sus pasos y una sección de **errores conocidos**. `reporte-para-areas` trae además sus plantillas en `assets/`.

Cuando una Skill falle, pide a Claude que agregue el caso a "Errores conocidos" y vuelve a empaquetarla. Las carpetas con el mismo nombre contienen el SKILL.md legible, para que puedas revisarlo o adaptarlo.
