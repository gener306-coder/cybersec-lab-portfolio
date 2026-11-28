# Metodología y ética del laboratorio

Reglas operativas de obligado cumplimiento. Complementan el contrato de [`CLAUDE.md`](../CLAUDE.md).

---

## 1. Principios éticos

1. **Solo sistemas propios.** Únicamente máquinas desplegadas por mí en este laboratorio.
2. **Alcance escrito antes de actuar.** Lo que no figura en las RoE del `SPEC.md` está fuera de alcance.
3. **Software deliberadamente vulnerable = riesgo real.** Metasploitable, DVWA, Juice Shop, etc.
   son triviales de comprometer; expuestos a una red real son una puerta de entrada.
4. **Ningún dato real.** Ni credenciales personales, ni datos de terceros, ni malware real
   fuera de un entorno de análisis específicamente diseñado para ello.
5. **Lo aprendido se aplica con autorización.** Fuera del laboratorio, solo con autorización
   escrita del propietario del sistema.

---

## 2. Reglas de aislamiento

### 2.1 Prohibiciones

| Prohibido | Motivo |
|-----------|--------|
| Interfaces de VM en modo **bridged** o **macvtap** hacia la NIC física | La VM obtiene IP en la LAN y queda accesible para cualquier equipo de la red. |
| Redes libvirt en modo **NAT** o **route** para objetivos vulnerables | Dan salida a internet (y potencialmente a la LAN vía el host). |
| `ports:` en Docker Compose publicados en `0.0.0.0` | Docker abre el puerto en todas las interfaces y sus reglas iptables **eluden ufw**. |
| Redes Docker sin `internal: true` para objetivos | El bridge por defecto tiene NAT de salida. |
| Carpetas compartidas host↔VM con objetivos | Vía de escape de ficheros desde una máquina comprometida. |
| Conectar Kali a la red del lab y a otra red de terceros (VPN de trabajo, etc.) a la vez | Riesgo de enrutar tráfico del lab fuera del entorno. |

### 2.2 Configuración permitida

- **KVM/libvirt:** red `isolated` (definición sin elemento `<forward>`). El host tiene IP en el
  bridge `virbrN` y alcanza a las VMs; las VMs no tienen salida.
- **Docker:** red de usuario con `internal: true`. Acceso desde Kali por la IP del contenedor
  en ese bridge, sin publicar puertos. Si es imprescindible publicar, solo en `127.0.0.1`.
- **Imágenes y paquetes:** se descargan **antes** de mover el objetivo a la red aislada, nunca
  con el objetivo ya desplegado y vulnerable.

### 2.3 Verificación (antes de cada laboratorio)

Documentar en `evidencias/00-aislamiento.*`:

| # | Comprobación | Dónde | Resultado esperado |
|---|--------------|-------|--------------------|
| 1 | Definición de la red libvirt (`virsh net-dumpxml`) | Host | Sin `<forward>` |
| 2 | Tipo de interfaz de cada VM (`virsh domiflist`) | Host | `network` hacia la red aislada; nunca `bridge`/`direct` sobre la NIC física |
| 3 | Propiedades de la red Docker (`docker network inspect`) | Host | `"Internal": true` |
| 4 | Puertos publicados por contenedores (`docker ps`) | Host | Ninguno, o solo `127.0.0.1` |
| 5 | Tabla de rutas y gateway del objetivo | Objetivo | Sin ruta por defecto útil |
| 6 | Alcanzabilidad de una IP de la LAN y de una IP pública | Objetivo | Sin respuesta |
| 7 | Resolución DNS externa | Objetivo | Falla |
| 8 | Escaneo desde **otro** equipo de la LAN hacia la subred del lab (si está disponible) | LAN | Nada visible |

Si alguna comprobación falla: **detener el lab**, apagar los objetivos y corregir antes de continuar.

---

## 3. Metodología de trabajo

### 3.1 Infraestructura y red — PTES

| Fase PTES | Aplicación en el portafolio | Salida |
|-----------|----------------------------|--------|
| Pre-engagement | `SPEC.md`: escenario, RoE, alcance, aislamiento | SPEC validado |
| Intelligence Gathering | Descubrimiento de hosts, puertos, servicios y versiones | Inventario de superficie |
| Threat Modeling | ¿Qué activos importan y qué vectores son plausibles? Priorizar | Lista priorizada de vectores |
| Vulnerability Analysis | Correlación versión → vulnerabilidad; scanners + validación manual | Hallazgos candidatos (confirmados / descartados) |
| Exploitation | Explotación manual primero; framework solo después de entenderla | Acceso demostrado |
| Post-Exploitation | Impacto real: datos accesibles, privesc, pivoting, persistencia (documentada, no destructiva) | Cadena de ataque |
| Reporting | `finding-template.md` por hallazgo + post-mortem | Informe auditable |

### 3.2 Aplicaciones web — OWASP WSTG (v4.2)

Cobertura mínima por laboratorio web, según categorías WSTG:

| Código | Categoría | Foco |
|--------|-----------|------|
| WSTG-INFO | Recopilación de información | Fingerprinting, rutas, tecnologías, puntos de entrada |
| WSTG-CONF | Configuración y despliegue | Ficheros expuestos, métodos HTTP, cabeceras de seguridad |
| WSTG-IDNT / ATHN | Identidad y autenticación | Enumeración de usuarios, política de contraseñas, bypass |
| WSTG-ATHZ | Autorización | IDOR, escalada horizontal/vertical, path traversal |
| WSTG-SESS | Gestión de sesiones | Atributos de cookies, fijación, CSRF |
| WSTG-INPV | Validación de entrada | SQLi, XSS, inyección de comandos, SSRF, XXE |
| WSTG-ERRH / CRYP | Errores y criptografía | Fugas en errores, TLS, almacenamiento de secretos |
| WSTG-BUSL | Lógica de negocio | Flujos saltables, límites, condiciones de carrera |
| WSTG-CLNT / APIT | Cliente y APIs | DOM XSS, CORS, autorización en APIs |

Cada hallazgo web referencia su ID WSTG y su categoría OWASP Top 10.

### 3.3 Defensa / SOC

Para labs del bloque 05 y la parte defensiva del resto: **preparar → detectar → analizar →
contener → erradicar → recuperar → lecciones aprendidas** (ciclo NIST SP 800-61).

---

## 4. Validación de falsos positivos

Un hallazgo **solo se reporta como confirmado** si supera estos criterios:

1. **Versión verificada por un segundo medio.** El banner puede mentir o estar parcheado
   (backports de distribución). Contrastar con otra fuente: respuesta del protocolo,
   ficheros accesibles, comportamiento observable.
2. **Precondiciones comprobadas.** La vulnerabilidad exige configuración, módulo o
   autenticación concretos: confirmar que existen en este activo.
3. **Comportamiento demostrado sin causar daño.** Prueba mínima no destructiva que evidencie
   la condición (respuesta diferencial, retardo controlado, lectura de un dato inocuo).
4. **Reproducible.** Repetible al menos dos veces con el mismo resultado.
5. **Observado en red/logs.** El tráfico o los logs coinciden con lo que se afirma.

| Clasificación | Criterio | Tratamiento |
|---------------|----------|-------------|
| **Confirmado** | Cumple 1-5 | Hallazgo con CVSS completo |
| **Probable** | Indicios fuertes, explotación no demostrada | Hallazgo con nota explícita de limitación |
| **Falso positivo** | Refutado por evidencia | Tabla de descartes en el informe, con motivo |
| **Informativo** | Real pero sin impacto de seguridad directo | Sección informativa |

Causas típicas de falso positivo: detección solo por banner, backports, servicio detrás de
proxy/WAF, firma genérica de scanner, respuestas por defecto (200 en todo), timeouts
interpretados como "vulnerable".

---

## 5. Guía rápida CVSS v3.1

### 5.1 Métricas base

| Métrica | Valores | Pregunta clave |
|---------|---------|----------------|
| **AV** Attack Vector | N (red) · A (adyacente) · L (local) · P (físico) | ¿Desde dónde se lanza? N = enrutable por capa 3; A = mismo segmento L2/Bluetooth; L = requiere sesión local o interacción del usuario con un fichero |
| **AC** Attack Complexity | L · H | ¿Depende de condiciones fuera del control del atacante (race condition, MitM previo, info no pública)? Si sí → H |
| **PR** Privileges Required | N · L · H | ¿Qué privilegios necesita *antes* de explotar? |
| **UI** User Interaction | N · R | ¿Necesita que una víctima haga algo (clic, abrir fichero)? |
| **S** Scope | U · C | ¿El impacto cruza a un componente con distinta autoridad de seguridad? (ej. XSS: app → navegador; escape de VM/contenedor) |
| **C / I / A** | H · L · N | Impacto sobre el componente afectado (o el impactado si S:C) |

### 5.2 Rangos de severidad

| Puntuación | Severidad |
|-----------:|-----------|
| 0.0 | Ninguna |
| 0.1 – 3.9 | Baja |
| 4.0 – 6.9 | Media |
| 7.0 – 8.9 | Alta |
| 9.0 – 10.0 | Crítica |

### 5.3 Vectores de referencia

| Escenario | Vector | Puntuación |
|-----------|--------|-----------:|
| RCE sin autenticación en servicio de red | `AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` | 9.8 |
| SQLi sin autenticación con lectura completa de la BD | `AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` | 7.5 |
| Escalada local de privilegios (usuario → root) | `AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` | 7.8 |
| XSS reflejado | `AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:N` | 6.1 |
| Lectura anónima de ficheros no sensibles (FTP anónimo) | `AV:N/AC:L/PR:N/UI:N/S:U/C:L/I:N/A:N` | 5.3 |

### 5.4 Errores frecuentes

- **Puntuar el peor caso imaginable** en lugar de lo demostrado. Se puntúa la vulnerabilidad
  tal como existe en este activo.
- **AV:L por "lo exploté desde una shell".** AV describe el vector de la vulnerabilidad, no
  el camino que seguiste.
- **S:C por cualquier impacto grave.** Scope cambia solo si se cruza un límite de autoridad.
- **PR:N en funcionalidades tras login.** Si hace falta una cuenta, como mínimo PR:L.
- **Encadenar vulnerabilidades en un solo vector.** Cada hallazgo se puntúa por separado;
  la cadena se describe en el resumen del informe.

Calculadora oficial: FIRST CVSS v3.1 Calculator (first.org/cvss/calculator/3.1).
