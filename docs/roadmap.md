# Roadmap del portafolio

Plan de los Bloques 00 a 05. Cada laboratorio sugerido se convierte en un `SPEC.md` propio
antes de ejecutarse; la lista es orientativa y puede ajustarse en la fase de especificación.

**Progresión:** construir y aislar el entorno → ver la superficie → explotarla → explotar la
web → profundizar tras el acceso inicial → detectarlo y endurecerlo todo.

---

## Matriz de alineación con certificaciones

| Bloque | Security+ | eJPT | PJPT | PNPT | BTL1 |
|--------|:---------:|:----:|:----:|:----:|:----:|
| 00 Setup | ● | ○ | ○ | ○ | ○ |
| 01 Análisis de vulnerabilidades | ● | ● | ● | ● | ○ |
| 02 Explotación de red | ○ | ● | ● | ● | ○ |
| 03 Web OWASP | ● | ● | ○ | ● | ○ |
| 04 PrivEsc y pivoting | ○ | ● | ● | ● | — |
| 05 Detección y hardening | ● | ○ | ○ | ○ | ● |

● cobertura principal · ○ cobertura parcial · — no aplica

---

## Bloque 00 — Setup del laboratorio

**Objetivo:** un entorno reproducible, aislado y observable antes de lanzar el primer paquete ofensivo.

| | |
|---|---|
| **Competencias empresariales** | Virtualización y segmentación de red, gestión de configuración, infraestructura como código básica, principio de mínimo privilegio en entornos de prueba |
| **Herramientas** | KVM/QEMU, libvirt (`virsh`, virt-manager), Docker / Docker Compose, iproute2, nftables/iptables, Wireshark, tcpdump |
| **Certificaciones** | Security+ (arquitectura segura, segmentación, virtualización) |

**Laboratorios sugeridos**

| ID | Laboratorio | Resultado |
|----|-------------|-----------|
| B00-L01 | Red libvirt aislada + despliegue de Metasploitable 2 | VM alcanzable solo desde Kali; aislamiento verificado con evidencia |
| B00-L02 | Red Docker `internal` + primer laboratorio web (DVWA o Juice Shop) | Contenedor accesible desde Kali sin publicar puertos |
| B00-L03 | Baseline de Kali: actualización, snapshots de VMs, estructura de evidencias | Procedimiento de reset de objetivos en < 2 min |
| B00-L04 | Línea base de tráfico: captura en el bridge del lab con todo en reposo | Saber qué es "ruido normal" antes de atacar |

---

## Bloque 01 — Análisis de vulnerabilidades

**Objetivo:** pasar de "una IP" a un inventario de superficie y una lista de hallazgos validados y priorizados.

| | |
|---|---|
| **Competencias empresariales** | Gestión de vulnerabilidades, priorización por riesgo, triaje de falsos positivos, scoring CVSS, comunicación de riesgo |
| **Herramientas** | Nmap (+ NSE), Netcat, Greenbone/OpenVAS, Nikto, enum4linux-ng, smbclient, snmpwalk, searchsploit, NVD/CVE |
| **Certificaciones** | Security+ (gestión de vulnerabilidades), eJPT (host & network auditing), PJPT/PNPT (fase de enumeración) |

**Laboratorios sugeridos**

| ID | Laboratorio | Resultado |
|----|-------------|-----------|
| B01-L01 | Descubrimiento y fingerprinting manual de Metasploitable 2 | Inventario de puertos/servicios/versiones; tipos de escaneo explicados y observados en Wireshark |
| B01-L02 | Enumeración profunda por servicio (SMB, FTP, SMTP, SNMP, NFS, HTTP) | Usuarios, recursos y configuraciones inseguras identificados |
| B01-L03 | Escaneo con Greenbone/OpenVAS y triaje de resultados | Tabla confirmados / falsos positivos con justificación |
| B01-L04 | Informe de gestión de vulnerabilidades priorizado con CVSS v3.1 | Informe ejecutivo + técnico listo para un cliente |

---

## Bloque 02 — Explotación de red

**Objetivo:** convertir hallazgos validados en acceso, entendiendo cada exploit antes de automatizarlo y viéndolo desde el lado defensivo.

| | |
|---|---|
| **Competencias empresariales** | Pentesting de infraestructura, validación de riesgo real, ataques a credenciales, análisis de tráfico ofensivo, reporting técnico |
| **Herramientas** | Netcat, Metasploit Framework (tras la vía manual), Hydra, John the Ripper, Hashcat, Wireshark, tcpdump |
| **Certificaciones** | eJPT (host & network pentesting), PJPT/PNPT (explotación), Security+ (indicadores de ataque) |

**Laboratorios sugeridos**

| ID | Laboratorio | Resultado |
|----|-------------|-----------|
| B02-L01 | Backdoor en vsftpd 2.3.4: análisis y explotación manual, luego con framework | Comparativa manual vs. Metasploit + firma de red del ataque |
| B02-L02 | Ejecución de comandos en Samba (usermap_script) | Causa raíz explicada a nivel de configuración + remediación verificada |
| B02-L03 | Servicios heredados expuestos: distccd, UnrealIRCd, Java RMI, bindshell | Cadena de hallazgos priorizada; detección en logs/tráfico de cada uno |
| B02-L04 | Ataques a credenciales: servicios con contraseñas débiles, cracking offline | Evidencia en auth.log; política de contraseñas y lockout propuestos |
| B02-L05 | Shells: bind vs. reverse, estabilización, transferencia de ficheros | Diferencias explicadas y observadas en tráfico |

---

## Bloque 03 — Web OWASP Top 10

**Objetivo:** auditar aplicaciones web con método (WSTG), explotar manualmente las clases principales y proponer correcciones a nivel de código.

| | |
|---|---|
| **Competencias empresariales** | Pentesting de aplicaciones, revisión de seguridad en SDLC, comunicación con desarrollo, seguridad de APIs |
| **Herramientas** | Burp Suite (Community), navegador + DevTools, curl, ffuf/gobuster, sqlmap (tras SQLi manual), DVWA, OWASP Juice Shop, WebGoat |
| **Certificaciones** | eJPT (web app pentesting), PNPT (web), Security+ (ataques a aplicaciones, codificación segura) |

**Laboratorios sugeridos**

| ID | Laboratorio | Resultado |
|----|-------------|-----------|
| B03-L01 | Reconocimiento web y mapeo de la aplicación con Burp (WSTG-INFO/CONF) | Mapa de endpoints, tecnologías y puntos de entrada |
| B03-L02 | Inyección SQL manual (error, UNION, blind) y después sqlmap | Payloads razonados + consulta parametrizada como remediación |
| B03-L03 | XSS reflejado, almacenado y DOM + impacto en sesión | Impacto demostrado; CSP y codificación de salida como remediación |
| B03-L04 | Control de acceso roto: IDOR, escalada vertical, path traversal | Matriz de autorización y fallos detectados |
| B03-L05 | Autenticación y sesión: fuerza bruta, cookies, CSRF | Configuración segura de sesión propuesta |
| B03-L06 | Inyección de comandos, subida de ficheros insegura, SSRF | Cadena hasta RCE y su visibilidad en access.log |
| B03-L07 | Auditoría completa de Juice Shop como encargo de cliente | Informe web completo con mapeo WSTG + OWASP Top 10 |

---

## Bloque 04 — Escalada de privilegios y pivoting

**Objetivo:** desde un acceso inicial de bajo privilegio, llegar a control total y alcanzar redes no expuestas directamente.

| | |
|---|---|
| **Competencias empresariales** | Evaluación post-explotación, impacto real de una intrusión, segmentación interna, fundamentos de Active Directory |
| **Herramientas** | LinPEAS/WinPEAS (tras enumeración manual), GTFOBins/LOLBAS como referencia, SSH tunneling, Chisel, Ligolo-ng, proxychains, Impacket, BloodHound, Responder |
| **Certificaciones** | eJPT (post-explotación, pivoting), PJPT (AD interno), PNPT (pivoting, AD, cadena completa) |

**Laboratorios sugeridos**

| ID | Laboratorio | Resultado |
|----|-------------|-----------|
| B04-L01 | PrivEsc Linux manual: SUID, sudo, cron, capabilities, ficheros con permisos débiles | Checklist propio de enumeración + root por al menos 3 vías |
| B04-L02 | PrivEsc Linux por kernel y servicios locales | Criterio para elegir (o descartar) exploits de kernel |
| B04-L03 | PrivEsc Windows (VM de evaluación): servicios, permisos, credenciales almacenadas | SYSTEM obtenido + eventos de Windows generados |
| B04-L04 | Pivoting: host con doble interfaz entre dos redes aisladas | Acceso a la red interna vía túnel; topología documentada |
| B04-L05 | Mini-AD (DC + workstation de evaluación): enumeración, Kerberoasting, envenenamiento LLMNR | Ruta de ataque AD documentada + mitigaciones |

> Las VMs Windows se usan con licencias de evaluación oficiales y en red aislada (sin activación online).

---

## Bloque 05 — Detección y hardening

**Objetivo:** cerrar el círculo: detectar lo ejecutado en los bloques anteriores, responder como un SOC y endurecer los sistemas.

| | |
|---|---|
| **Competencias empresariales** | Monitorización SOC, ingeniería de detección, respuesta a incidentes, análisis forense básico, hardening y cumplimiento |
| **Herramientas** | Wazuh (o Elastic Stack), Suricata, Zeek, auditd, Sysmon, Sigma, YARA, Wireshark, CyberChef, CIS Benchmarks, Lynis |
| **Certificaciones** | BTL1 (todos los dominios), Security+ (operaciones de seguridad, respuesta a incidentes) |

**Laboratorios sugeridos**

| ID | Laboratorio | Resultado |
|----|-------------|-----------|
| B05-L01 | Despliegue de Wazuh/ELK en Docker y envío de logs de objetivos | Pipeline de logs funcionando en red aislada |
| B05-L02 | IDS de red con Suricata: detectar ataques del Bloque 02 | Reglas propias que alertan sobre ataques reproducidos |
| B05-L03 | Ingeniería de detección con Sigma sobre ataques de los Bloques 03-04 | Reglas Sigma documentadas con tasa de falsos positivos estimada |
| B05-L04 | Análisis de incidente desde pcap y logs (formato BTL1) | Línea temporal, IOCs y alcance del compromiso |
| B05-L05 | Análisis de phishing: cabeceras, URLs, adjuntos (muestras inocuas) | Veredicto razonado + acciones de contención |
| B05-L06 | Hardening según CIS de un objetivo comprometido y re-test | Antes/después medido con Lynis + re-test de hallazgos anteriores |
| B05-L07 | Simulacro purple team: reejecutar una cadena completa con detección activa | Cobertura ATT&CK: qué se detectó, qué no y por qué |

---

## Hitos

| Hito | Criterio | Preparación lograda |
|------|----------|---------------------|
| H1 | Bloques 00-01 cerrados | Base de Security+ en arquitectura y gestión de vulnerabilidades |
| H2 | Bloques 02-03 cerrados | Contenido técnico núcleo de eJPT |
| H3 | Bloque 04 cerrado | Contenido núcleo de PJPT; base para PNPT |
| H4 | Bloque 05 cerrado | Contenido núcleo de BTL1; perfil purple completo |
