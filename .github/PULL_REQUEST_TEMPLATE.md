<!--
  PR de auditoría — solo se abre tras el visto bueno de Claude en la puerta previa al PR
  (CLAUDE.md §4.4). Para PRs transversales (infra/, docs/, fix/), completar el resumen y la
  sección de higiene; marcar el resto como "N/A".
-->

## 📋 Resumen del laboratorio

| Campo | Valor |
|-------|-------|
| **Rama** | `lab/bXX-lNN-<nombre>` |
| **Bloque / Lab** | `bloque-XX-<nombre>` / `BXX-LNN` — `<título>` |
| **Tipo de trabajo** | `lab / infra / docs / fix` |
| **Objetivo principal** | <!-- Una frase: qué competencia demuestra este lab --> |
| **Certificaciones relacionadas** | <!-- Security+ / eJPT / PJPT / PNPT / BTL1 + dominio --> |
| **Perspectiva** | `Ofensiva / Defensiva / Purple` |
| **Cierra bloque** | `Sí → tag v0.X-bloque-XX` / `No` |

### Hallazgos

| ID | Título | CVSS v3.1 | Severidad | Estado tras re-test |
|----|--------|----------:|-----------|---------------------|
| `BXX-LNN-F01` | | | | `Cerrado / Mitigado / Persiste` |

### Resumen técnico

<!-- 3-6 líneas: cadena de ataque o trabajo defensivo realizado, y lo más relevante aprendido. -->

---

## ✅ Checklist de entregables

- [ ] **`SPEC.md`** completo: metadatos, escenario, objetivos, topología, RoE y Definition of Done.
- [ ] **Pre-check** conceptual registrado y aprobado (anexo del `SPEC.md`).
- [ ] **Reporte técnico reproducible** (`findings-report.md` / `lab-report.md`): pasos manuales
      que un tercero puede seguir y salida relevante saneada.
- [ ] **Cada hallazgo** incluye:
  - [ ] Causa raíz (no solo el síntoma).
  - [ ] Vector CVSS v3.1 completo con justificación métrica a métrica.
  - [ ] Remediación priorizada (correctiva / compensatoria / detectiva).
  - [ ] Re-test documentado con evidencia de cierre.
- [ ] **Evidencia en red/logs** (Wireshark, tcpdump o logs del sistema) para cada hallazgo.
- [ ] **Falsos positivos** analizados y descartes documentados.
- [ ] **`post-mortem.md`** con pistas usadas (nivel y motivo), lecciones y mapeo a certificaciones.
- [ ] **Mini-simulacro** de entrevista / respuesta a incidentes superado.
- [ ] Todas las casillas del **Definition of Done** del `SPEC.md` marcadas.

---

## 🔒 Checklist de higiene y seguridad

- [ ] **Aislamiento verificado:** redes `isolated` / `internal`, sin bridged, sin puertos publicados
      en `0.0.0.0`, sin exposición a LAN ni internet (evidencia en `evidencias/00-aislamiento.*`).
- [ ] **Sin secretos:** ni credenciales, llaves privadas, hashes, tokens ni `.env`.
- [ ] **Sin artefactos pesados o sensibles:** ni `.pcap`/`.pcapng`, dumps de memoria, wordlists
      ni imágenes de disco; solo extractos y capturas saneadas.
- [ ] **Manual antes que automático:** la explotación/validación manual precede a Metasploit,
      sqlmap u otros scanners, y está documentada.
- [ ] **Commits** con el prefijo correcto por fase SDD (`spec` → `lab` → `evidence` →
      `remediation` → `audit`), sin mezclar fases.
- [ ] **Revisión de cierre aprobada por Claude Code** sobre `git diff main...HEAD`.
- [ ] **Tabla de progreso del `README.md`** actualizada.

---

## 🧾 Auditoría de cierre (Claude Code)

| Campo | Valor |
|-------|-------|
| Fecha de revisión | `AAAA-MM-DD` |
| Alcance revisado | `git diff main...HEAD` |
| Resultado | `Aprobado / Cambios requeridos` |
| Observaciones | <!-- Resumen de la revisión y cambios aplicados tras ella --> |
