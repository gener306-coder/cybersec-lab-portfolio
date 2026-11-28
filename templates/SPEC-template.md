# SPEC — `<LAB-ID>`: `<Título del laboratorio>`

> Fase 1 del ciclo SDD. Este documento se valida con Claude **antes** del pre-check conceptual.
> No avanzar a la Fase 2 hasta que todas las secciones estén completas y el aislamiento esté verificado.

---

## 1. Metadatos

| Campo | Valor |
|-------|-------|
| **Bloque** | `bloque-XX-<nombre>` |
| **ID del laboratorio** | `BXX-LNN` (ej. `B02-L01`) |
| **Fecha de inicio** | `AAAA-MM-DD` |
| **Fecha de cierre** | `AAAA-MM-DD` (se completa en Fase 5) |
| **Certificaciones relacionadas** | `Security+ / eJPT / PJPT / PNPT / BTL1` — dominio u objetivo concreto |
| **Dificultad** | `Básica / Intermedia / Avanzada` |
| **Perspectiva** | `Ofensiva / Defensiva / Purple (ambas)` |
| **Tiempo estimado** | `X h` |
| **Técnicas MITRE ATT&CK** | `TXXXX — <nombre>` |

---

## 2. Contexto del escenario

<!-- Escenario realista en 4-8 líneas: organización ficticia, motivo del encargo,
     qué preocupa al cliente/al SOC, qué se espera entregar. -->

**Organización:**
**Encargo:**
**Preocupación del cliente:**
**Supuestos de partida:** <!-- caja negra / gris / blanca; credenciales iniciales si aplica -->

---

## 3. Objetivos de aprendizaje

Al terminar este laboratorio seré capaz de:

1. <!-- Verbo medible: identificar, explotar, explicar, detectar, mitigar... -->
2.
3.

---

## 4. Conceptos clave para el pre-check

Conceptos que debo dominar **sin herramientas** antes de la Fase 3. Claude formulará
3-5 preguntas a partir de esta lista.

| Concepto | Por qué es relevante en este lab |
|----------|----------------------------------|
| <!-- ej. Handshake TCP y estados de puerto --> | |
| | |
| | |

---

## 5. Topología y restricciones de alcance

### 5.1 Diagrama

```
[ Kali (host) ]──── <red> <subred/CIDR> ────[ Objetivo 1 ]
                                      └────[ Objetivo 2 ]
```

### 5.2 Inventario

| Rol | Hostname | IP | SO / Imagen | Plataforma |
|-----|----------|----|-------------|------------|
| Atacante | kali | `10.X.X.1` | Kali Linux (nativo) | Host |
| Objetivo | | `10.X.X.X` | | `KVM / Docker` |

### 5.3 Red virtual

| Campo | Valor |
|-------|-------|
| Nombre de red | `<libvirt net / docker network>` |
| Subred | `10.X.X.0/24` |
| Tipo | `libvirt isolated (sin <forward>)` / `docker internal: true` |
| NAT / salida a internet | **No** |
| Ruta hacia la LAN | **No** |

### 5.4 Reglas de enfrentamiento (RoE)

- **En alcance:**
- **Fuera de alcance:** cualquier IP fuera de `10.X.X.0/24`, el propio hipervisor, la LAN, internet.
- **Técnicas prohibidas en este lab:** <!-- ej. DoS, fuerza bruta masiva, si no aplica -->
- **Herramientas automatizadas permitidas:** <!-- y en qué momento (tras validación manual) -->

### 5.5 Verificación de aislamiento (obligatoria antes de la Fase 3)

- [ ] La red virtual no tiene NAT ni forwarding (definición de red revisada).
- [ ] Desde el objetivo no hay ruta a la LAN ni a internet (prueba documentada).
- [ ] Ningún objetivo usa modo bridged ni macvtap hacia la NIC física.
- [ ] Ningún contenedor publica puertos en `0.0.0.0` del host.
- [ ] Evidencia del chequeo guardada en `evidencias/00-aislamiento.*`.

---

## 6. Entregables esperados

| Entregable | Archivo | Fase |
|------------|---------|------|
| Especificación | `SPEC.md` | 1 |
| Respuestas del pre-check | sección al final de este `SPEC.md` | 2 |
| Informe de hallazgos / lab | `findings-report.md` o `lab-report.md` | 4 |
| Evidencias saneadas | `evidencias/` | 3-4 |
| Post-mortem | `post-mortem.md` | 5 |

---

## 7. Definition of Done

El laboratorio está terminado solo si **todas** las casillas están marcadas con evidencia:

**Técnico**
- [ ] <!-- Objetivo verificable 1, ej. "Shell como root obtenida en 10.X.X.10 con evidencia" -->
- [ ] <!-- Objetivo verificable 2 -->
- [ ] Vulnerabilidad comprendida y explicada manualmente antes de usar herramientas automáticas.
- [ ] Resultados de scanners validados; falsos positivos descartados y documentados.

**Visibilidad defensiva**
- [ ] Captura de tráfico (Wireshark/tcpdump) o logs del objetivo que muestran el ataque.
- [ ] Al menos un indicador de detección identificado (firma, evento de log, patrón de tráfico).

**Documentación**
- [ ] Cada hallazgo con vector CVSS v3.1 justificado métrica a métrica.
- [ ] Causa raíz, remediación y re-test documentados.
- [ ] Evidencias recortadas y saneadas; nada sensible fuera de `.gitignore`.

**Cierre**
- [ ] `post-mortem.md` completo con pistas usadas (nivel y motivo).
- [ ] Mini-simulacro de entrevista / IR superado.
- [ ] Visto bueno de Claude → `git commit` con `lab(bloque-XX): ...`.

---

## Anexo — Respuestas del pre-check (Fase 2)

| # | Pregunta | Mi respuesta | Resultado |
|---|----------|--------------|-----------|
| 1 | | | ✅ / 🔁 |
| 2 | | | |
| 3 | | | |
