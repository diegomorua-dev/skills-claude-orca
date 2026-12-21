---
name: "juridico-4puntos-e2e"
description: "Automatiza las 4 correcciones de Jurídico DEV: rechazo con correo, firmas sin agentes, firma autógrafa con representante, fecha inválida. Ejecuta a las 8am, toma capturas y actualiza Google Doc de evidencias."
---

# Automatización E2E: 4 Puntos de Corrección Jurídico DEV

Automatiza las pruebas de los 4 puntos de corrección en CLM Convenios Jurídico (DEV). Cada punto valida una mejora específica. Genera capturas y las carga en el Google Doc de evidencias.

## Reglas inquebrantables

1. **Solo lectura en DEV**: valida que las correcciones están, no modifiques nada más. Los datos de prueba puedes crearlos o modificarlos.
2. **Contraseñas**: nunca las escribas. Se piden en tiempo de ejecución.
3. **Perfiles exactos**: cada punto requiere un perfil específico. No sustituyas.
4. **Google Drive**: actualiza SOLO el doc de evidencias (ID 1lbUe1Rn5pADjKb752JqUX-csk5_05o-nb9hd_mNdqss). No toques otros.
5. **Red interna**: DEV está en 11.50.0.34 y 11.50.0.39. Solo funciona desde la red de Quálitas.
6. **Si DEV no responde**: detén y reporta que el ambiente está caído.

## Configuración previa

- **Ambiente**: Jurídico DEV
- **URLs**: 
  - http://11.50.0.34:7033/juridico-web/#/login
  - http://11.50.0.39:7033/juridico-web/#/login
- **Perfiles requeridos**:
  - Oficina Jurídica (punto 4)
  - Coordinador Jurídico (punto 1)
  - Abogado Jurídico (puntos 2 y 3)
- **Google Doc de evidencias**: ID 1lbUe1Rn5pADjKb752JqUX-csk5_05o-nb9hd_mNdqss
- **Horario de ejecución**: 8:00 AM (America/Mexico_City)

## Los 4 puntos

| Punto | Funcionalidad | Perfil | Acción esperada | Captura |
|-------|--------------|--------|-----------------|---------|
| 1 | Rechazo de borrador con correo | Coordinador Jurídico | Al rechazar un borrador con comentario, se envía correo de aviso al remitente | Pantalla de rechazo + confirmación de envío |
| 2 | Pantalla de firmas | Abogado Jurídico | En la sección "Agente de Seguros" muestra "Sin agentes registrados" (antes decía "Sin agencias registradas") | Pantalla de firmas con texto correcto |
| 3 | Firma autógrafa con representante | Abogado Jurídico | Al abrir el diálogo de firma autógrafa, muestra el representante legal capturado en el convenio (antes mostraba un guión) | Diálogo con representante visible |
| 4 | Fecha inválida | Oficina Jurídica | Al escribir una fecha inexistente (31/02/2027) el campo avisa y regresa a la fecha vigente (antes conservaba el texto inválido) | Campo de fecha con validación y mensaje |

## Fase 1 – Verificación de DEV

1. Intenta acceder a http://11.50.0.34:7033/juridico-web/#/login
2. Si la página queda en blanco o no responde: registra "BLOQUEADO – Ambiente DEV no responde" y detén.
3. Si carga: continúa a Fase 2.

## Fase 2 – Punto 4 (Fecha inválida, Oficina Jurídica)

**Precondición**: sesión iniciada como Oficina Jurídica en DEV.

**Pasos**:
1. Abre o crea un convenio en borrador.
2. Ve al campo de "Fecha de vigencia hasta".
3. Intenta escribir "31/02/2027" (fecha inexistente).
4. Verifica que el campo muestre un aviso de validación y regrese a la fecha vigente anterior.
5. Captura: campo de fecha con mensaje de validación visible.

**Resultado esperado**: campo rechaza la fecha inválida y la reemplaza con la vigente.

## Fase 3 – Punto 1 (Rechazo con correo, Coordinador Jurídico)

**Precondición**: sesión iniciada como Coordinador Jurídico en DEV. Hay un convenio en "Revisar" o "Revisión".

**Pasos**:
1. Abre un convenio en revisión.
2. Haz clic en "Rechazar".
3. Escribe un comentario de prueba.
4. Confirma el rechazo y guarda.
5. Verifica que la pantalla confirme el envío del correo de aviso.
6. Captura: confirmación de rechazo y envío de correo.

**Resultado esperado**: el rechazo se envía y el correo de aviso se dispara sin error.

**Nota**: si es necesario validar que el correo llegó, verifica la bandeja de entrada del remitente.

## Fase 4 – Puntos 2 y 3 (Firmas y firma autógrafa, Abogado Jurídico)

**Precondición**: sesión iniciada como Abogado Jurídico en DEV. Hay un convenio en etapa de "Firmas" o posterior.

**Punto 2 – Pantalla de firmas**:
1. Abre un convenio en firmas.
2. Ve a la sección "Agente de Seguros".
3. Verifica que el texto diga "Sin agentes registrados" (antes: "Sin agencias registradas").
4. Captura: sección "Agente de Seguros" con texto correcto.

**Punto 3 – Firma autógrafa con representante**:
1. En el mismo convenio, ve al botón de firma autógrafa.
2. Abre el diálogo de firma autógrafa.
3. Verifica que el campo de "Representante legal" muestre el nombre del representante capturado en el convenio (antes: guión).
4. Captura: diálogo de firma autógrafa con representante visible.

## Fase 5 – Generación de reporte, carga de evidencias en Drive y notificación en Slack

### 5.1 – Actualizar documento de evidencias

1. Para cada captura exitosa, inserta en el Google Doc existente (ID 1lbUe1Rn5pADjKb752JqUX-csk5_05o-nb9hd_mNdqss):
   - Punto N: [Título de la corrección]
   - Captura: [imagen o URL de la captura]
   - Estado: VERIFICADO ✓

2. Si un punto falla o está bloqueado:
   - Punto N: [Título]
   - Estado: FALLA / BLOQUEADO
   - Motivo: [descripción]

3. Actualiza la fecha y hora de ejecución.

### 5.2 – Generar reporte formal de pruebas en Google Doc (nuevo)

Crea un **documento nuevo en Drive** con estructura:

**Nombre**: `Reporte Pruebas Jurídico DEV - {FECHA}_{HORA}`

**Contenido**:

```
# Reporte de Pruebas QA — Jurídico DEV
## Correcciones 4 Puntos

**Fecha de ejecución**: {YYYY-MM-DD HH:MM AM/PM}
**Ambiente**: DEV
**Ejecutado por**: Sistema automatizado

---

## Resumen Ejecutivo

- Total de puntos: 4
- Verificados: {X}/4
- Fallidos: {Y}/4
- Bloqueados: {Z}/4
- **Estado general**: {LISTO / LISTO CON OBSERVACIONES / NO LISTO}

---

## Punto 1: Rechazo de borrador con correo

**Perfil**: Coordinador Jurídico
**Estado**: {VERIFICADO / FALLA / BLOQUEADO}
**Resultado**: [descripción del resultado]

[CAPTURA 1 - Pantalla de rechazo]

---

## Punto 2: Pantalla de firmas — "Sin agentes registrados"

**Perfil**: Abogado Jurídico
**Estado**: {VERIFICADO / FALLA / BLOQUEADO}
**Resultado**: [descripción del resultado]

[CAPTURA 2 - Pantalla de firmas]

---

## Punto 3: Firma autógrafa con representante

**Perfil**: Abogado Jurídico
**Estado**: {VERIFICADO / FALLA / BLOQUEADO}
**Resultado**: [descripción del resultado]

[CAPTURA 3 - Diálogo de firma autógrafa]

---

## Punto 4: Fecha inválida (31/02/2027)

**Perfil**: Oficina Jurídica
**Estado**: {VERIFICADO / FALLA / BLOQUEADO}
**Resultado**: [descripción del resultado]

[CAPTURA 4 - Campo de fecha con validación]

---

## Hallazgos

| Punto | Título | Severidad | Descripción | Pasos para reproducir |
|-------|--------|-----------|-------------|----------------------|
| ... | ... | ... | ... | ... |

---

## Recomendación

[Descripción breve: si está listo para liberar, si requiere ajustes, etc.]

---

**Generado**: {TIMESTAMP}
```

### 5.3 – Notificación en Slack

Envía un mensaje en el canal `#qa-juridico-dev` (o el que configures) con:

```
🤖 **Pruebas Jurídico DEV — Resultados Automatizados**

Fecha: {YYYY-MM-DD HH:MM AM/PM}
Ambiente: DEV

**Estado General**: {✅ LISTO / ⚠️ LISTO CON OBSERVACIONES / ❌ NO LISTO}

**Resultados de los 4 puntos**:
• Punto 1 (Rechazo + correo): {✅ VERIFICADO / ❌ FALLA / 🚫 BLOQUEADO}
• Punto 2 (Firmas "Sin agentes"): {✅ VERIFICADO / ❌ FALLA / 🚫 BLOQUEADO}
• Punto 3 (Firma autógrafa): {✅ VERIFICADO / ❌ FALLA / 🚫 BLOQUEADO}
• Punto 4 (Fecha inválida): {✅ VERIFICADO / ❌ FALLA / 🚫 BLOQUEADO}

**Documentos**:
📄 <URL_EVIDENCIAS | Documento de Evidencias>
📊 <URL_REPORTE | Reporte Formal de Pruebas>

**Recomendación**: {Descripción breve}

Ejecutado por: Jurídico-4Puntos-E2E Skill
```

**Configuración**:
- Canal: `#qa-juridico-dev` (editable)
- Destinatario: Equipo QA, PM, Líderes técnicos
- Trigger: Automático al terminar la ejecución

## Resultado final

Entrega automatizada:
- ✅ Documento de evidencias actualizado en Drive (ID 1lbUe1Rn5pADjKb752JqUX-csk5_05o-nb9hd_mNdqss)
- ✅ Reporte formal de pruebas en Drive con todas las pantallas
- ✅ Resumen ejecutivo con status de los 4 puntos
- ✅ Timestamp de ejecución
- ✅ Recomendación de liberación
- ✅ Mensaje en Slack con links y resumen

---

**Ejecuta esta skill a las 8:00 AM (America/Mexico_City) cada día de prueba.**
**El equipo recibe notificación automática en Slack con resultados y links.**
