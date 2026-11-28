# `<FINDING-ID>` — `<Título técnico del hallazgo>`

<!-- Copiar este bloque una vez por hallazgo dentro de findings-report.md.
     ID sugerido: BXX-LNN-FNN (ej. B02-L01-F01).
     Título técnico: clase de vulnerabilidad + componente + versión.
     Ej.: "Ejecución remota de comandos por backdoor en vsftpd 2.3.4" -->

| Campo | Valor |
|-------|-------|
| **ID del hallazgo** | `BXX-LNN-FNN` |
| **Estado** | `Abierto / Remediado / Aceptado (riesgo)` |
| **Activo afectado** | `IP` · `puerto/protocolo` · `servicio y versión` |
| **Severidad** | `Crítica / Alta / Media / Baja / Informativa` |
| **Puntuación CVSS v3.1** | `X.X` |
| **Vector CVSS v3.1** | `CVSS:3.1/AV:_/AC:_/PR:_/UI:_/S:_/C:_/I:_/A:_` |
| **CWE** | `CWE-XXX — <nombre>` |
| **CVE (si aplica)** | `CVE-AAAA-NNNNN` |
| **MITRE ATT&CK** | `TXXXX — <técnica>` |
| **Fecha de detección** | `AAAA-MM-DD` |

---

## 1. Resumen ejecutivo

<!-- 3-5 líneas para dirección, sin jerga. Qué puede hacer un atacante y qué impacto
     tiene en el negocio (confidencialidad de datos, continuidad, cumplimiento, reputación). -->

---

## 2. Justificación CVSS v3.1

| Métrica | Valor | Justificación |
|---------|-------|---------------|
| Attack Vector (AV) | | |
| Attack Complexity (AC) | | |
| Privileges Required (PR) | | |
| User Interaction (UI) | | |
| Scope (S) | | |
| Confidentiality (C) | | |
| Integrity (I) | | |
| Availability (A) | | |

---

## 3. Descripción técnica y causa raíz

**Descripción:**
<!-- Qué es la vulnerabilidad y cómo se manifiesta en este activo. -->

**Causa raíz:**
<!-- Por qué existe: defecto de código, configuración insegura, componente desactualizado,
     falta de validación, diseño. Distinguir causa raíz de síntoma. -->

**Precondiciones para la explotación:**
-

**Validación de falso positivo:**
<!-- Cómo se confirmó que es real: versión verificada manualmente, comportamiento observado,
     no solo la salida de un scanner. -->

---

## 4. Evidencia reproducible

**Pasos manuales:**

1. <!-- Paso descrito con suficiente detalle para que un auditor lo reproduzca. -->
2.
3.

**Salida relevante (recortada y saneada):**

```text
<salida mínima que demuestra el hallazgo>
```

**Capturas:** `evidencias/<finding-id>-<n>.png`

---

## 5. Evidencia en red y logs

**Tráfico (Wireshark / tcpdump):**
<!-- Filtro de visualización usado, flujo relevante, qué paquete/bytes delatan el ataque. -->

**Logs del sistema objetivo:**
<!-- Fichero/fuente (auth.log, access.log, journald, Sysmon...), entradas relevantes
     con timestamp. Si NO queda rastro, documentarlo: es un hallazgo de detección en sí. -->

```text
<entrada de log relevante>
```

**Indicadores de detección propuestos:**
<!-- Firma IDS, regla Sigma, patrón de log o umbral que permitiría detectarlo. -->

---

## 6. Remediación recomendada

| Prioridad | Acción | Tipo |
|-----------|--------|------|
| 1 | <!-- Corrección definitiva: parche, actualización, cambio de código --> | Correctiva |
| 2 | <!-- Mitigación temporal si el parche no es inmediato --> | Compensatoria |
| 3 | <!-- Mejora de detección/monitorización --> | Detectiva |

**Referencias:** <!-- Advisory del fabricante, CVE, OWASP, CIS Benchmark -->

---

## 7. Verificación de cierre (re-test)

| Campo | Valor |
|-------|-------|
| Fecha de re-test | `AAAA-MM-DD` |
| Cambio aplicado | |
| Método de verificación | <!-- Mismo procedimiento de la sección 4 --> |
| Resultado | `Cerrado / Persiste / Mitigado parcialmente` |

**Evidencia del re-test:**

```text
<salida que demuestra que el vector ya no es explotable>
```

**Riesgo residual:**
<!-- Qué queda expuesto tras la remediación, si algo. -->
