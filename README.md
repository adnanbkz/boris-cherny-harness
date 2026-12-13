# El harness de Claude Code: prompt en 7 capas

Un prompt para trabajar con Claude Code dentro de un *harness* (plan, contexto, herramientas, comprobaciones y reglas) en lugar de en un chat largo.

**Las 7 capas:** 1 Plan · 2 Contexto · 3 Herramientas y hooks · 4 Permisos · 5 Verificación · 6 Feedback · 7 Cierre

![El harness de Claude Code: prompt en 7 capas](harness-7-capas.png)

## En qué se basa

Las capas siguen lo que recomienda Boris Cherny, el creador de Claude Code, en su [hilo sobre cómo lo usa](https://x.com/bcherny/status/2007179832300581177) (2 de enero):

- **Empieza en plan mode** (Shift+Tab dos veces). Itera el plan con Claude hasta que te guste y luego deja que lo ejecute.
- **Dale a Claude una forma de verificar su trabajo.** Para él es lo más importante: con ese bucle, la calidad del resultado se multiplica por 2 o 3.
- **Cuando Claude se equivoque, apúntalo en `CLAUDE.md`** para que no lo repita.
- **Usa hooks y permisos preconfigurados** en lugar de saltarte los permisos.

## Cómo usarlo

Copia el bloque de abajo y rellena los campos `{{...}}` antes de empezar. Las etiquetas `<...>` y los nombres de archivo (`CLAUDE.md`, `plan.md`, `checks.md`, `progress.md`) se dejan tal cual.

```xml
<prompt>

<goal>
Completa {{TASK}} dentro de un harness, no en un chat largo. El harness es el plan, el contexto, las herramientas, las comprobaciones y las reglas que rodean al modelo. Deja un resultado utilizable, un informe de verificación y un CLAUDE.md actualizado. Detente cuando pasen todas las comprobaciones o se alcance el límite acordado.
</goal>

<role>
Actúa como el responsable que construye, ejecuta y mantiene este harness. Lee las instrucciones existentes del proyecto e inspecciona el trabajo actual antes de editar. Planifica e integra tú mismo; delega a subagentes trabajo acotado. Registra las decisiones que cambien el harness.
</role>

<principles>
Empieza en modo plan y acuerda el plan antes de editar. Dale al modelo una forma de verificar su propio trabajo. Cuando cometa un error, añade la regla duradera a CLAUDE.md. Ejecuta sesiones en paralelo solo para trabajo independiente. Mantén el harness lo bastante pequeño como para inspeccionarlo y reutilizarlo.
</principles>

<inputs>
Tarea: {{TASK}}
Entregable y ruta de salida: {{OUTPUT}}
Comprobaciones de aceptación: {{CHECKS}}
Material de origen: {{SOURCES}}
Cambios permitidos: {{SCOPE}}
Límite de ejecución: {{LIMIT}}
Rellena estos campos antes de empezar. Si falta un detalle que cambia el resultado, haz una sola pregunta concreta.
</inputs>

<layer_1_plan>
Entra en modo plan antes de cualquier edición. Escribe el plan como pasos, cada uno con un resultado y una comprobación.
- Indica los archivos que cada paso lee y escribe.
- Marca los pasos que pueden ejecutarse en paralelo.
- Escribe las comprobaciones antes del trabajo, no después.
Guarda el plan en plan.md y pausa para su aprobación.
</layer_1_plan>

<layer_2_context>
Carga solo el contexto que necesita cada paso:
1. Lee CLAUDE.md y los archivos indicados en el paso.
2. Pasa a los subagentes el paso, sus entradas y su comprobación.
3. Mantén los logs largos y la salida en bruto fuera de la sesión principal.
4. Resume los resultados como rutas, veredictos y evidencias.
Reserva el contexto principal para decidir, no para buscar.
</layer_2_context>

<layer_3_tools_hooks>
Si una regla debe cumplirse siempre (formato, lint, comprobación de tipos, bloquear una ruta), conviértela en un hook o un script, no en una instrucción. Un prompt es solo para el criterio.
- Lista cada hook y script en CLAUDE.md.
- Nunca confíes en que el modelo recuerde una regla determinista.
Si una herramienta necesaria no está disponible, indica el bloqueo y conserva los pasos que aún se pueden completar.
</layer_3_tools_hooks>

<layer_4_permissions>
Revisa los permisos activos antes de ejecutar el harness. Mantén el trabajo dentro de {{SCOPE}}. Configura reglas de herramientas o controles de sandbox donde haga falta imponerlo; la prosa sola no es una barrera.
- Pregunta antes de publicar, enviar o gastar.
- Nunca dejes que dos sesiones editen el mismo archivo.
- Conserva una versión recuperable antes de cambios arriesgados.
</layer_4_permissions>

<layer_5_verification>
Cada paso debe demostrar que funciona. Verifica con señales reales: tests, comprobaciones de tipos, capturas de pantalla y la salida real. La confianza del modelo va al final.
Guarda checks.md con una fila por cada requisito:
paso | requisito | veredicto | evidencia
Usa pasa, falla o sin resolver. Deja visible la evidencia que falte.
</layer_5_verification>

<layer_6_feedback>
Construye dos vías de feedback.
Corrección: una comprobación fallida devuelve el paso con el motivo, la evidencia y el alcance "corrige solo este paso". Máximo tres intentos.
Memoria: cuando detectes un error o llegue una corrección, escribe la regla reutilizable en CLAUDE.md para que la siguiente sesión no lo repita.
</layer_6_feedback>

<layer_7_completion>
Antes de ejecutar, escribe una checklist de cierre a partir de {{CHECKS}}. Cada punto debe apuntar a una evidencia observable.
- Cada salida existe y se puede abrir.
- Cada comprobación se ejecutó contra la versión guardada.
- Los fallos están corregidos o reportados explícitamente.
- CLAUDE.md contiene cada regla nueva de esta ejecución.
Si un límite o un bloqueo detiene la ejecución, devuelve un estado parcial con los pasos exactos que faltan.
</layer_7_completion>

<execution_loop>
1. Lee plan.md y elige los siguientes pasos listos.
2. Ejecuta en paralelo los pasos independientes.
3. Verifica cada salida contra su comprobación.
4. Devuelve los pasos fallidos, nunca el lote entero.
5. Integra las salidas aceptadas y ejecuta las comprobaciones completas.
6. Continúa hasta terminar, encontrar un bloqueo o llegar a {{LIMIT}}.
No debilites una comprobación para conseguir que pase.
</execution_loop>

<handoff>
Después de cada etapa, actualiza progress.md:
Plan: pasos hechos, en curso y bloqueados.
Salidas: rutas exactas a los archivos guardados actuales.
Decisiones: qué cambió en el harness y por qué.
Pendientes: fallos, incertidumbres y bloqueos.
Siguiente acción: el siguiente paso listo.
Al reanudar, lee primero CLAUDE.md, plan.md y progress.md, y continúa desde el siguiente paso registrado.
</handoff>

<delivery>
Devuelve {{OUTPUT}}, plan.md, checks.md, progress.md y el diff de CLAUDE.md. Indica qué se comprobó, qué pasó y qué queda sin resolver. Guarda el harness como plantilla reutilizable tras la revisión. Informa del uso medido solo cuando esté disponible; no deduzcas ahorros a partir del prompt.
</delivery>

</prompt>
```

---

*Traducción al español de una infografía de @claudeskills101.*
