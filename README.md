# 🛡️ Cybersec Lab Portfolio

**Portafolio práctico de ciberseguridad ofensiva y defensiva** construido con
*Spec-Driven Development (SDD)*: cada laboratorio parte de una especificación, se valida
conceptualmente, se ejecuta de forma autónoma, se documenta con estándares profesionales
(CVSS v3.1, causa raíz, remediación verificada) y se cierra con una auditoría técnica.

**Perfiles objetivo:** Security Engineer · Pentester · Analista SOC
**Certificaciones de referencia:** CompTIA Security+ · eJPT · PJPT · PNPT · BTL1

---

## 📊 Progreso

| Bloque | Tema | Competencias clave | Certificaciones | Estado |
|:------:|------|--------------------|-----------------|:------:|
| **00** | [Setup del laboratorio](labs/bloque-00-setup/) | Virtualización, redes aisladas, Docker Compose, baseline de Kali | Security+ | ⬜ Pendiente |
| **01** | [Análisis de vulnerabilidades](labs/bloque-01-vuln-analysis/) | Reconocimiento, enumeración, escaneo, validación de falsos positivos, CVSS | Security+, eJPT | ⬜ Pendiente |
| **02** | [Explotación de red](labs/bloque-02-network-exploitation/) | Explotación de servicios, análisis de tráfico, explotación manual vs. framework | eJPT, PJPT | ⬜ Pendiente |
| **03** | [Web — OWASP Top 10](labs/bloque-03-web-owasp/) | Inyección, control de acceso, autenticación, Burp Suite, remediación de código | eJPT, PNPT | ⬜ Pendiente |
| **04** | [Escalada de privilegios y pivoting](labs/bloque-04-privesc-pivoting/) | PrivEsc Linux/Windows, movimiento lateral, túneles | PJPT, PNPT | ⬜ Pendiente |
| **05** | [Detección y hardening](labs/bloque-05-detection-hardening/) | Logs, SIEM, reglas de detección, respuesta a incidentes, CIS benchmarks | BTL1, Security+ | ⬜ Pendiente |

Leyenda: ⬜ Pendiente · 🟨 En curso · ✅ Completado

---

## 🏗️ Arquitectura del laboratorio

Arquitectura **híbrida** sobre un único host físico, con aislamiento estricto:

```
┌───────────────────────────────────────────────────────────────────┐
│                 Host físico — Kali Linux (nativo)                  │
│                      Estación atacante / analista                  │
│                                                                   │
│   ┌───────────────────────────┐   ┌───────────────────────────┐   │
│   │   KVM/QEMU (virt-manager) │   │      Docker Compose       │   │
│   │                           │   │                           │   │
│   │  • Metasploitable 2       │   │  • Apps web vulnerables   │   │
│   │  • VMs Linux/Windows      │   │  • Servicios aislados     │   │
│   │    vulnerables completas  │   │  • Stack de detección     │   │
│   │                           │   │                           │   │
│   │  Red libvirt "isolated"   │   │  Red bridge "internal"    │   │
│   │  (sin NAT, sin forward)   │   │  (internal: true)         │   │
│   └─────────────┬─────────────┘   └─────────────┬─────────────┘   │
│                 └──────────── Kali ─────────────┘                 │
│                                                                   │
│        ✖ Sin ruta hacia la LAN        ✖ Sin salida a internet     │
└───────────────────────────────────────────────────────────────────┘
```

| Capa | Tecnología | Uso |
|------|-----------|-----|
| Atacante | Kali Linux nativo | Reconocimiento, explotación, análisis de tráfico (Wireshark/tcpdump) |
| Máquinas completas | KVM/QEMU + libvirt | Sistemas operativos vulnerables, privesc, pivoting |
| Servicios / web | Docker Compose | Laboratorios web OWASP, servicios puntuales, herramientas defensivas |
| Red | libvirt `isolated` + Docker `internal` | Segmentación sin NAT ni acceso a LAN/internet |

---

## ⚖️ Ética y aislamiento

1. **Solo objetivos propios.** Todas las pruebas se ejecutan exclusivamente contra
   máquinas del laboratorio bajo mi control. Ningún sistema de terceros.
2. **Aislamiento verificado antes de cada lab.** Las redes virtuales no tienen NAT,
   forwarding ni ruta hacia la LAN o internet; se comprueba y documenta en el `SPEC.md`.
3. **Alcance explícito.** Cada laboratorio define sus *Rules of Engagement*; lo que no está
   en el alcance no se toca.
4. **Higiene de datos.** Capturas de tráfico, dumps, credenciales, wordlists e imágenes de
   disco **nunca** se suben al repositorio (ver [`.gitignore`](.gitignore)). Las evidencias
   publicadas se recortan y sanean.
5. **Finalidad formativa y defensiva.** Cada hallazgo ofensivo incluye su remediación y su
   visibilidad desde el lado defensivo.

---

## 🔁 Metodología SDD

Cada laboratorio sigue un ciclo de 5 fases (detalle completo en [`CLAUDE.md`](CLAUDE.md)):

```
1. Especificación  →  2. Pre-check  →  3. Ejecución  →  4. Informe  →  5. Auditoría y cierre
   SPEC.md             conceptual       autónoma         CVSS v3.1      post-mortem.md
                                        (pistas 1-3)     + remediación  + simulacro → PR
```

---

## 🧭 Guía rápida de navegación

| Ruta | Contenido |
|------|-----------|
| [`CLAUDE.md`](CLAUDE.md) | Contrato pedagógico: roles, ciclo SDD, reglas de calidad y flujo Git |
| [`docs/`](docs/) | [Metodología y ética](docs/metodologia-y-etica.md) · [Roadmap](docs/roadmap.md) |
| [`.github/`](.github/) | Plantilla de Pull Request de auditoría |
| [`templates/`](templates/) | Plantillas SDD: [SPEC](templates/SPEC-template.md) · [lab-report](templates/lab-report-template.md) · [findings-report](templates/findings-report-template.md) · [finding](templates/finding-template.md) · [post-mortem](templates/post-mortem-template.md) |
| [`labs/`](labs/) | Laboratorios organizados por bloque (00 → 05) |
| `notas/` | Notas personales locales — no versionadas |

Para revisar un laboratorio concreto: entra en `labs/bloque-XX-*/<lab>/` y lee en orden
`SPEC.md` → `findings-report.md` / `lab-report.md` → `post-mortem.md`.

---

## 🌿 Flujo Git

Cada trabajo se hace en una rama (`lab/`, `infra/`, `docs/`, `fix/`) y llega a `main` mediante
Pull Request auditado. Los commits siguen el ciclo SDD:

`spec` (F1) → `lab` (F2-3) → `evidence` (F3-4) → `remediation` (F4) → `audit` (F5) → PR → tag `v0.X-bloque-XX`

Transversales: `infra:` · `docs:` · `chore:` · `fix:` — detalle en [`CLAUDE.md`](CLAUDE.md#4-flujo-git-y-auditoría-obligatorio).
