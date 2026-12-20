# Red en casa y homelab

Documentación de un proyecto de aprendizaje: llevar una red doméstica básica a una red segmentada y segura, y después, por etapas, a prácticas de nivel empresa (VLANs, VPN, servidores, monitoreo y automatización).

Todo se documenta mientras se hace: qué se configuró, qué problema apareció y cómo se probó.

## El problema

El router de fibra (ONU) del proveedor era la única red de la casa. Visitas y familiares se conectaban a la misma red donde están mis equipos de trabajo y mis futuros servidores, y un link malicioso abierto por cualquiera podía poner en riesgo toda la red.

**Objetivo:** separar una red privada (PC, celular, servidores) de una red de invitados, y poder controlar el ancho de banda de cada una.

## Diseño objetivo

```mermaid
flowchart LR
    I[Internet - fibra] --> O[ONU del proveedor<br/>Wi-Fi apagado]
    O -->|LAN → WAN| R[Router propio<br/>NAT + firewall]
    R --> P[Red privada<br/>PC, celular, servidores]
    R --> G[Red de invitados<br/>aislada y con límite de velocidad]
```

- La ONU sigue encendida solo como puerta de internet.
- El router propio hace NAT y firewall: los dispositivos pueden salir a internet, pero nadie desde fuera puede iniciar una conexión hacia ellos.
- Los invitados quedan en una red aparte, sin acceso a la red privada.

## Hoja de ruta

| Nivel | Tema | Estado |
|---|---|---|
| 1 | Hardening del router del proveedor | Hecho |
| 2 | Segmentación con un segundo router | Siguiente |
| 3 | OpenWrt + SQM (control de latencia bajo carga) | Pendiente |
| 4 | VLANs y reglas de firewall | Pendiente |
| 5 | Acceso remoto seguro (WireGuard / Tailscale) | Pendiente |
| 6 | Homelab y monitoreo (Proxmox, Grafana) | Pendiente |
| 7 | Nivel empresa (Ansible, MikroTik, certificaciones) | Pendiente |

## Lo que ya está documentado

- **Hardening (nivel 1):** credenciales de fábrica y administración remota habilitada en el router del proveedor; corregido y verificado.
- **Diagnóstico por capas:** falla en los puertos LAN (había enlace e IP, pero no llegaban datos). Se descartó cable, DNS y MTU con pruebas, y se escaló al proveedor con evidencia hasta resolverla.
- **Medición de red:** ~95 Mbps por cable; latencia en reposo de 12 ms, pero hasta ~309 ms al subir archivos. Es bufferbloat y se corrige en el nivel 3.

## Estructura

- `docs/00-bitacora.md`: qué se hizo y cuándo, con lecciones aprendidas.
- `docs/01-hardening-onu.md`: checklist del nivel 1.
- `docs/02-segmentacion-ax23.md`: diseño, pasos y pruebas del nivel 2.
- `configs/`: exportaciones de configuración sin claves.
- `evidencias/`: capturas sin datos sensibles.

## Seguridad de este repositorio

No se publican claves, contraseñas, IPs públicas, números de serie ni fotos de etiquetas de equipos. Solo procedimientos, diagramas y lecciones.
