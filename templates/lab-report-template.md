# Lab Report — `<LAB-ID>`: `<Título del laboratorio>`

> Fase 4 del ciclo SDD para laboratorios **operativos, de arquitectura o defensivos** sin
> hallazgos de vulnerabilidad (ej. Bloque 00). Si el laboratorio produce hallazgos, usar
> `findings-report-template.md`.
> Toda afirmación debe apoyarse en evidencia guardada en `evidencias/`.

---

## 1. Metadatos

| Campo | Valor |
|-------|-------|
| **Bloque** | `bloque-XX-<nombre>` |
| **ID del laboratorio** | `BXX-LNN` |
| **SPEC de referencia** | [`SPEC.md`](SPEC.md) |
| **Fecha de ejecución** | `AAAA-MM-DD` → `AAAA-MM-DD` |
| **Certificaciones relacionadas** | <!-- certificación + dominio --> |
| **Perspectiva** | `Infraestructura / Defensiva / Purple` |
| **Versiones del entorno** | Kali `<versión>` · kernel `<versión>` · libvirt `<versión>` · Docker `<versión>` |

---

## 2. Resumen

<!-- 3-5 líneas: qué se construyó/configuró, para qué sirve en el portafolio y estado final. -->

---

## 3. Topología implementada

### 3.1 Diagrama final

```
[ Kali (host) ]──── <red> <subred/CIDR> ────[ Nodo 1 ]
```

### 3.2 Inventario

| Rol | Hostname | IP | SO / Imagen (versión o digest) | Plataforma | Recursos (vCPU/RAM/Disco) |
|-----|----------|----|-------------------------------|------------|---------------------------|
| Atacante | kali | | Kali Linux (nativo) | Host | — |
| | | | | `KVM / Docker` | |

### 3.3 Redes

| Red | Tipo | Subred | Bridge / interfaz en host | NAT | Salida a internet | Ruta a LAN |
|-----|------|--------|---------------------------|-----|-------------------|-----------|
| | `libvirt isolated` / `docker internal` | | | No | No | No |

### 3.4 Desviaciones respecto al SPEC

| Elemento previsto en el SPEC | Implementado | Motivo |
|------------------------------|--------------|--------|
| | | |

---

## 4. Pasos de configuración clave

<!-- Describir el QUÉ y el PORQUÉ de cada decisión, no un volcado de comandos.
     Los ficheros de configuración relevantes (XML de red, docker-compose.yml) pueden
     incluirse completos si no contienen secretos. -->

| # | Paso | Decisión técnica y justificación | Evidencia |
|---|------|----------------------------------|-----------|
| 1 | | | `evidencias/` |
| 2 | | | |
| 3 | | | |

**Ficheros de configuración versionados:**

- <!-- ej. `config/red-lab.xml`, `config/docker-compose.yml` -->

**Procedimiento de reset / snapshot:**
<!-- Cómo devolver el entorno a estado limpio y cuánto tarda. -->

---

## 5. Pruebas de verificación y aislamiento

### 5.1 Funcionalidad

| # | Prueba | Origen → Destino | Resultado esperado | Resultado obtenido | Evidencia |
|---|--------|------------------|--------------------|--------------------|-----------|
| F1 | Alcanzabilidad Kali → objetivo | | Responde | | |
| F2 | | | | | |

### 5.2 Aislamiento (según `docs/metodologia-y-etica.md` §2.3)

| # | Comprobación | Resultado esperado | Resultado obtenido | Evidencia |
|---|--------------|--------------------|--------------------|-----------|
| A1 | Definición de red libvirt sin `<forward>` | Sin forward | | |
| A2 | Interfaces de VM: ninguna bridged/macvtap sobre la NIC física | Solo red aislada | | |
| A3 | Red Docker con `"Internal": true` | `true` | | |
| A4 | Puertos publicados por contenedores | Ninguno / `127.0.0.1` | | |
| A5 | Objetivo → IP de la LAN | Sin respuesta | | |
| A6 | Objetivo → IP pública | Sin respuesta | | |
| A7 | Objetivo → resolución DNS externa | Falla | | |
| A8 | Equipo de la LAN → subred del lab | Nada visible | | |

**Pruebas negativas fallidas durante el lab:**
<!-- Si alguna comprobación falló en algún momento: qué pasó, cómo se detectó y cómo se corrigió. -->

---

## 6. Visibilidad de tráfico y logs

| Fuente | Punto de captura | Qué se observa | Utilidad para labs posteriores |
|--------|------------------|----------------|-------------------------------|
| Wireshark / tcpdump | <!-- ej. bridge virbrN --> | <!-- protocolos, ruido de base: ARP, DHCP, mDNS... --> | Línea base para distinguir ataque de ruido |
| Logs del sistema | <!-- journald, libvirtd, docker events --> | | |

**Filtros de visualización útiles:**
<!-- Filtros de Wireshark y por qué, sin pcaps en el repo. -->

**Extracto relevante (saneado):**

```text
<extracto de log o resumen de captura>
```

---

## 7. Verificación contra el Definition of Done

| Criterio del DoD (copiado del SPEC) | Cumplido | Evidencia / referencia |
|-------------------------------------|:--------:|------------------------|
| | ✅ / ❌ | |
| | | |

**Criterios no cumplidos y plan:**
<!-- Si alguno queda abierto: motivo y acción. Un DoD incompleto bloquea la Fase 5. -->

---

## 8. Riesgos residuales y mantenimiento

| Riesgo | Mitigación aplicada | Revisión periódica |
|--------|---------------------|--------------------|
| <!-- ej. actualización de Docker reescribe reglas iptables --> | | <!-- antes de cada lab --> |
