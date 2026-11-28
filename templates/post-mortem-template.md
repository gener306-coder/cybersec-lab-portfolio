# Post-mortem — `<LAB-ID>`: `<Título del laboratorio>`

> Fase 5 del ciclo SDD. Enfoque *blameless*: el objetivo es convertir errores en método,
> no justificarlos. Se completa **después** del informe de la Fase 4 y antes de la puerta
> de auditoría previa al PR (`CLAUDE.md` §4.4).

---

## 1. Ficha de cierre

| Campo | Valor |
|-------|-------|
| **Bloque / Lab** | `bloque-XX-<nombre>` / `BXX-LNN` |
| **Informe asociado** | [`findings-report.md`](findings-report.md) / [`lab-report.md`](lab-report.md) |
| **Fechas** | Inicio `AAAA-MM-DD` · Cierre `AAAA-MM-DD` |
| **Tiempo invertido** | Estimado `X h` (SPEC) · Real `Y h` |
| **DoD cumplido** | `Sí / Parcial` |
| **Resultado global** | <!-- una frase --> |

### Distribución del tiempo

| Fase | Horas | Comentario |
|------|------:|------------|
| 1 Especificación | | |
| 2 Pre-check | | |
| 3 Ejecución | | |
| 4 Documentación | | |
| 5 Cierre | | |

---

## 2. Resultado del pre-check conceptual

| # | Concepto evaluado | Intentos hasta respuesta correcta | Error inicial (si lo hubo) | ¿Se manifestó después en la práctica? |
|---|-------------------|:---------------------------------:|----------------------------|---------------------------------------|
| 1 | | 1 | | |
| 2 | | | | |
| 3 | | | | |

**Valoración:** <!-- ¿El pre-check predijo bien las dificultades reales de la Fase 3? -->

---

## 3. Pistas utilizadas

| # | Momento / bloqueo | Nivel (1-3) | ¿Intento propio documentado previo? | Qué desbloqueó | Qué debería haber visto solo |
|---|-------------------|:-----------:|:-----------------------------------:|----------------|------------------------------|
| 1 | | | Sí / No | | |

**Total:** N1 `0` · N2 `0` · N3 `0`

---

## 4. Obstáculos y errores cometidos

| # | Qué ocurrió | Tipo | Impacto (tiempo / resultado) | Causa raíz | Cómo se detectó | Corrección |
|---|-------------|------|------------------------------|------------|-----------------|------------|
| 1 | | `Conceptual / Metodológico / Herramienta / Entorno / Documentación` | | | | |

**Errores de método** (con independencia del resultado):
- [ ] ¿Usé automatización antes de entender la vulnerabilidad?
- [ ] ¿Di por buena la salida de un scanner sin validarla?
- [ ] ¿Ataqué antes de enumerar a fondo?
- [ ] ¿Perdí evidencias por no capturar en el momento?
- [ ] ¿Me salí (o estuve cerca de salirme) del alcance?

<!-- Marcar las que apliquen y explicarlas en la tabla. -->

---

## 5. Brechas detectadas

### 5.1 Brechas de conocimiento propias

| Brecha | Evidencia de que existe | Plan de cierre | Recurso | Fecha objetivo |
|--------|-------------------------|----------------|---------|----------------|
| | | | | |

### 5.2 Brechas en el entorno o la metodología

| Brecha | Efecto | Propuesta de mejora | ¿Requiere cambio en plantillas/docs? |
|--------|--------|---------------------|:------------------------------------:|
| | | | Sí / No |

### 5.3 Brechas de detección (lado defensivo)

| Acción ofensiva | ¿Quedó rastro? | Fuente que faltaba | Control propuesto |
|-----------------|:--------------:|--------------------|-------------------|
| | | | |

---

## 6. Mini-simulacro

**Formato:** `Entrevista técnica / Respuesta a incidentes`
**Rol simulado:** <!-- ej. entrevista para Pentester Jr. / analista SOC L1 recibiendo la alerta -->
**Conducido por:** Claude Code · **Fecha:** `AAAA-MM-DD`

| # | Pregunta / inyección del escenario | Mi respuesta (resumen fiel) | Valoración | Respuesta mejorada tras feedback |
|---|------------------------------------|-----------------------------|:----------:|----------------------------------|
| 1 | | | ✅ / ⚠️ / ❌ | |
| 2 | | | | |
| 3 | | | | |
| 4 | | | | |
| 5 | | | | |

**Feedback global del simulacro:**
<!-- Fortalezas, debilidades de comunicación técnica, precisión, estructura de las respuestas. -->

---

## 7. Lecciones clave transferibles a entorno real

| # | Lección | Aplicación en entorno profesional | Rol (Pentester / SOC / Security Engineer) |
|---|---------|-----------------------------------|-------------------------------------------|
| 1 | | | |
| 2 | | | |
| 3 | | | |

**Qué haría distinto en un encargo real:**
<!-- Comunicación con el cliente, gestión del alcance, impacto en producción, priorización. -->

---

## 8. Mapeo a certificaciones

| Certificación | Dominio / objetivo | Cómo lo cubre este lab | Nivel de dominio alcanzado |
|---------------|--------------------|------------------------|----------------------------|
| | | | `Básico / Operativo / Sólido` |

---

## 9. Acciones de seguimiento

| Acción | Tipo | Destino |
|--------|------|---------|
| | `Repaso / Mejora de plantilla / Nuevo lab / Ajuste de entorno` | <!-- rama o lab futuro --> |

---

## 10. Cierre

- [ ] Post-mortem completo y honesto (errores incluidos).
- [ ] Simulacro realizado y registrado.
- [ ] Commit `audit(bloque-XX): ...` realizado.
- [ ] Puerta de auditoría previa al PR (`git diff main...HEAD`) solicitada a Claude Code.
