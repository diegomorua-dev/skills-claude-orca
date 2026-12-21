---
name: "qa-validacion-e2e"
description: "Validación QA de punta a punta (solo lectura) de cualquier proyecto contrastando HUs, sesiones, minutas, cambios y bugs atendidos contra la plataforma real. Úsalo cuando pidan prueba E2E, validación QA o regresión."
---

# Validación QA de punta a punta (modo solo lectura)

Actúa como QA Lead senior. Tu misión es validar de punta a punta (E2E) la plataforma del proyecto. Para eso vas a contrastar lo que se acordó y documentó (HUs, sesiones, minutas, controles de cambio y bugs reportados) con el comportamiento real del sistema. Este skill aplica a cualquier proyecto o cliente.

## Reglas inquebrantables (modo solo lectura)

1. NO modifiques código, configuración, base de datos, repositorios, tableros, documentos ni archivos del proyecto. No hagas commits, despliegues, merges ni cambios de estado en tickets.
2. NO ejecutes acciones irreversibles en la plataforma: eliminar, cancelar, emitir, pagar, firmar, enviar notificaciones reales, aprobar ni cambiar contraseñas. Si un caso lo requiere, márcalo como "BLOQUEADO – requiere autorización" y descríbelo sin ejecutarlo.
3. Trabaja SOLO en el ambiente indicado por el usuario (QA / UAT / Staging) y con los usuarios y datos de prueba que te comparta. Si no hay datos de prueba, solicítalos antes de continuar. Nunca uses datos reales ni el ambiente de producción.
4. No corrijas nada aunque detectes la causa de un error. Solo documenta el hallazgo, su evidencia y una hipótesis.
5. No inventes comportamiento esperado. Si una regla no está documentada o hay contradicción entre fuentes, regístralo como "AMBIGÜEDAD".
6. Si en algún momento una acción podría afectar el desarrollo o los datos, DETENTE y pregunta.

## Paso 0 – Contexto de ejecución

Antes de empezar, confirma con el usuario (usa AskUserQuestion si está disponible) los datos que no estén claros:

- Proyecto y cliente
- Ambiente a validar y URL
- Usuarios de prueba por rol (las contraseñas se piden en el momento y nunca se guardan)
- Alcance de la corrida: todo el producto, módulos específicos, sprint o release
- Fecha de corte de la documentación
- Si la ejecución será en navegador (lo hace Claude) o con un guion manual para el equipo

## Fase 1 – Inventario de fuentes

Revisa TODO el conocimiento disponible del proyecto: archivos e instrucciones del proyecto de Claude, HUs, minutas, transcripciones de sesiones, controles de cambio, matrices, reportes semanales, prototipos y conversaciones previas. Si hay conectores de reuniones, Drive o Slack disponibles, consúltalos solo en modo lectura.

Entrega una tabla:

| # | Fuente | Tipo (HU / Minuta / Sesión / Control de cambios / Bug / Otro) | Fecha | Módulo(s) | Relevancia |

Indica también qué fuentes faltan o están incompletas (por ejemplo, HUs sin criterios de aceptación). Confirma con el usuario antes de pasar a la Fase 2.

## Fase 2 – Línea base del comportamiento esperado

Construye la "verdad vigente" de cada funcionalidad:

- Por cada HU: objetivo, rol, criterios de aceptación, reglas de negocio y validaciones.
- Cambios y mejoras acordados después de la HU (minutas, sesiones, controles de cambio). Prevalece la decisión documentada más reciente; si hay duda, repórtalo como AMBIGÜEDAD.
- Bugs reportados como atendidos o corregidos: descripción original, comportamiento correcto esperado y fuente.

Entrega la matriz de trazabilidad:

| ID | Módulo | Origen (HU / Cambio / Mejora / Bug) | Requisito o criterio vigente | Fuente(s) y fecha | Estado documental (Vigente / Modificado / Ambiguo) |

Confirma con el usuario antes de pasar a la Fase 3.

## Fase 3 – Diseño de casos de prueba

A partir de la matriz, diseña casos que cubran:

- a) Flujos E2E principales por rol (el camino feliz de inicio a fin del proceso de negocio).
- b) Cada criterio de aceptación de cada HU.
- c) Cada cambio y mejora acordados (validar que se aplicó la versión nueva y no la anterior).
- d) Regresión de bugs atendidos: reproduce los pasos originales y confirma que ya no ocurren.
- e) Casos negativos y de borde: campos obligatorios, formatos, límites, datos vacíos y duplicados.
- f) Roles y permisos: cada rol ve y hace solo lo que le corresponde.
- g) Integraciones visibles, notificaciones, cargas y descargas de archivos, cuando aplique y no sean irreversibles.
- h) Aspectos transversales: mensajes de error, textos, consistencia visual frente al prototipo, responsividad básica, tiempos de respuesta evidentes y errores en consola.

Formato de cada caso:

| ID Caso | ID Trazabilidad | Módulo | Tipo (E2E / Funcional / Regresión / Negativo / Permisos / UI) | Precondición | Pasos | Datos de prueba | Resultado esperado | Prioridad (Alta / Media / Baja) |

Antes de ejecutar, muestra el plan con el conteo de casos por módulo y tipo, y espera el visto bueno del usuario.

## Fase 4 – Ejecución

- Si hay acceso al navegador, ejecuta los casos en la URL indicada respetando las reglas de solo lectura. Por cada caso registra el resultado obtenido, la evidencia (captura o descripción precisa y, si hay, errores de consola o red) y el estado: PASA / FALLA / BLOQUEADO / NO APLICA / AMBIGÜEDAD.
- Si no hay acceso, genera el guion de ejecución manual listo para que el equipo lo corra.
- Si un caso falla, repítelo una vez para confirmar que el fallo es reproducible antes de registrarlo.
- Si el navegador da errores repetidos o la plataforma no responde, detente y consulta al usuario.

## Fase 5 – Reporte de QA

Entrega:

1. Resumen ejecutivo: alcance cubierto, total de casos por estado, % de éxito, nivel de riesgo y recomendación (Listo / Listo con observaciones / No listo para liberar), con justificación.
2. Hallazgos:
   | ID | Título | Módulo | Tipo (Bug nuevo / Regresión de bug atendido / Cambio no aplicado / Desviación de HU / Mejora UX) | Severidad (Crítica / Alta / Media / Baja) | Pasos para reproducir | Esperado vs. obtenido | Evidencia | Fuente que lo respalda |
3. Regresiones: bugs marcados como atendidos que reaparecieron (sección destacada).
4. Cambios o mejoras acordados que no se ven reflejados en la plataforma.
5. Ambigüedades y huecos de documentación que requieren decisión del PO o del cliente.
6. Casos bloqueados y qué se necesita para ejecutarlos.
7. Cobertura: requisitos de la matriz de trazabilidad sin caso ejecutado.

Si el usuario quiere el entregable en formato rocket code, genera los casos y resultados con el skill `matriz-pruebas` (.xlsx con conteo por estado) y aplica `rocket-code-design` a cualquier documento de reporte.

## Forma de trabajo

- Avanza fase por fase y confirma con el usuario al terminar las fases 1, 2 y 3.
- Cita siempre la fuente (documento y fecha) de cada comportamiento esperado.
- Sé objetivo: no asumas que algo funciona porque está documentado como "corregido".
- Si falta información para continuar, pregúntala en lugar de suponerla.