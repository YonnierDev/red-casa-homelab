# Bitácora

## 2026-12-20
- Pruebas de velocidad: ~95 Mbps por cable, latencia en reposo 12 ms.
- Bufferbloat detectado: latencia bajo carga sube a ~100 ms (descarga) y ~309 ms (subida). Se corrige luego con SQM.
- Cambiada la clave de administración del router y la clave del Wi-Fi.
- Desactivada la administración web remota.
- Falla en puertos LAN (Ethernet mostraba "Acceso a Internet" pero no cargaba nada). Diagnóstico por capas: cable, DNS, MTU y TCP. Se escaló al proveedor con evidencia y quedó resuelto de su lado.
- Decisión: comprar TP-Link Archer AX23 versión V1 (compatible con OpenWrt) como router de la red privada.

### Lección
Diagnosticar por capas (física, IP, DNS, TCP, MTU) permite entregar evidencia al proveedor en vez de "no me funciona".

### Falla de puertos LAN: resumen técnico
- Síntoma: Windows mostraba "Acceso a Internet", la conexión TCP se abría, pero no llegaban datos (0 bytes de respuesta).
- Descartado: cable (1 Gbps full duplex), DNS (resolvía), MTU (prueba con 1400 falló igual), reinicio.
- Conclusión: falla del lado del equipo del proveedor. Se escaló con la evidencia y quedó resuelto (prueba con curl: HTTP 200).
- Por qué importaba: el AX23 se conectará a un puerto LAN de la ONU, así que esos puertos tenían que funcionar antes de comprar.

### Mi explicación del diseño (con mis palabras)
La ONU recibe y emite el internet. Un cable Ethernet la conecta al segundo router. A la ONU se conectan invitados y familiares. Detrás del segundo router queda mi red privada (PC, celular y servidores), a la que ellos no pueden acceder.

### Pendiente
- Comprar el AX23 (verificar Ver 1.x en la etiqueta)
- Confirmar reinicio de la ONU y cerrar sesión del panel
