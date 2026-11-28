# Informe de auditoría — `<LAB-ID>`: `<Título del encargo>`

> Fase 4 del ciclo SDD para laboratorios con vulnerabilidades. Contenedor del informe completo:
> cada hallazgo detallado se redacta con [`finding-template.md`](finding-template.md) en la
> sección 6. Toda evidencia citada debe existir en `evidencias/` (saneada).

---

## 0. Control del documento

| Campo | Valor |
|-------|-------|
| **Bloque / Lab** | `bloque-XX-<nombre>` / `BXX-LNN` |
| **SPEC de referencia** | [`SPEC.md`](SPEC.md) |
| **Cliente (ficticio)** | <!-- del escenario del SPEC --> |
| **Tipo de prueba** | `Caja negra / gris / blanca` · `Infraestructura / Web / Interna` |
| **Ventana de pruebas** | `AAAA-MM-DD` → `AAAA-MM-DD` |
| **Fecha de re-test** | `AAAA-MM-DD` |
| **Certificaciones relacionadas** | <!-- certificación + dominio --> |
| **Versión del informe** | `1.0` |

---

## 1. Resumen ejecutivo

<!-- Para dirección, sin jerga, máx. 10-12 líneas. -->

**Valoración global del riesgo:** `Crítico / Alto / Medio / Bajo`

**Conclusión principal:**
<!-- Qué podría lograr un atacante real contra este entorno y con qué esfuerzo. -->

**Distribución de hallazgos:**

| Crítica | Alta | Media | Baja | Informativa |
|:-------:|:----:|:-----:|:----:|:-----------:|
| 0 | 0 | 0 | 0 | 0 |

**Cadena de ataque más grave:**
<!-- Narrativa breve: acceso inicial → escalada → impacto. Referenciar IDs de hallazgo. -->

**Recomendaciones prioritarias:**

1.
2.
3.

---

## 2. Alcance y metodología

### 2.1 Alcance

| Activo | IP / URL | Servicios en alcance | Notas |
|--------|----------|----------------------|-------|
| | | | |

**Fuera de alcance:** <!-- copiado de las RoE del SPEC -->
**Restricciones:** <!-- técnicas prohibidas, horarios, credenciales iniciales -->
**Aislamiento verificado:** sí — evidencia en `evidencias/00-aislamiento.*`

### 2.2 Metodología

| Marco | Aplicación |
|-------|------------|
| PTES | <!-- fases ejecutadas --> |
| OWASP WSTG v4.2 | <!-- categorías cubiertas (solo labs web) --> |
| CVSS v3.1 | Puntuación base de cada hallazgo, justificada métrica a métrica |
| MITRE ATT&CK | Mapeo de técnicas utilizadas |

**Herramientas utilizadas:**

| Herramienta | Versión | Uso | ¿Precedida de validación manual? |
|-------------|---------|-----|:--------------------------------:|
| | | | ✅ / N/A |

### 2.3 Limitaciones

<!-- Qué no se pudo probar y por qué; supuestos que afectan a las conclusiones. -->

---

## 3. Resumen de hallazgos

| ID | Título | Activo (IP:puerto/servicio) | Severidad | CVSS v3.1 | Estado tras re-test |
|----|--------|-----------------------------|-----------|----------:|---------------------|
| [`BXX-LNN-F01`](#bxx-lnn-f01) | | | | | `Cerrado / Mitigado / Persiste / Aceptado` |
| | | | | | |

Ordenados por puntuación CVSS descendente.

---

## 4. Falsos positivos descartados

| Origen (herramienta / check) | Hallazgo reportado | Activo | Motivo del descarte | Evidencia |
|------------------------------|--------------------|--------|---------------------|-----------|
| | | | <!-- ej. banner con backport; versión real verificada por otro medio --> | |

Criterios aplicados: `docs/metodologia-y-etica.md` §4.

---

## 5. Visibilidad defensiva global

| Fase del ataque | ¿Visible en red? | ¿Visible en logs? | Fuente | Indicador propuesto |
|-----------------|:----------------:|:-----------------:|--------|---------------------|
| Reconocimiento | | | | |
| Acceso inicial | | | | |
| Post-explotación | | | | |

**Brechas de detección:** <!-- fases del ataque que no dejaron rastro -->

---

## 6. Hallazgos detallados

<!-- Pegar aquí un bloque de templates/finding-template.md por cada hallazgo de la tabla 3,
     en el mismo orden. Mantener el ID como encabezado para que funcionen los enlaces. -->

### BXX-LNN-F01

<!-- contenido de finding-template.md -->

---

## 7. Resumen de remediación y re-test

| ID | Remediación aplicada | Tipo | Fecha | Resultado del re-test | Riesgo residual |
|----|----------------------|------|-------|-----------------------|-----------------|
| | | `Correctiva / Compensatoria / Detectiva` | | `Cerrado / Persiste` | |

**Estado tras el re-test:**

| Total | Cerrados | Mitigados | Persisten | Aceptados |
|:-----:|:--------:|:---------:|:---------:|:---------:|
| 0 | 0 | 0 | 0 | 0 |

**Hardening adicional aplicado (fuera de hallazgos concretos):**
-

---

## Anexos

- **A. Inventario de superficie:** puertos, servicios y versiones descubiertos.
- **B. Mapeo MITRE ATT&CK:** técnica → hallazgo.
- **C. Índice de evidencias:** fichero en `evidencias/` → hallazgo / sección.
