# Nivel 2: Segmentación con TP-Link Archer AX23 (siguiente)

## Objetivo
Diseño final: la ONU del proveedor queda encendida solo como puerta de internet, con su Wi-Fi apagado. Todo lo demás se administra desde el AX23.

## Diseño
Internet (fibra) -> ONU (Wi-Fi apagado) -> cable: LAN de la ONU a WAN del AX23 -> AX23
- Red privada (PC, celular, servidores): 192.168.50.0/24
- Red de invitados (visitas y familiares): aislada, con velocidad limitada

## Cómo funciona el aislamiento
El AX23 hace NAT y firewall: mis dispositivos pueden salir a internet, pero nadie desde fuera puede iniciar una conexión hacia ellos.

## Antes de comprar
- [ ] La etiqueta del equipo dice Ver 1.0 / 1.2 / 1.20 (NO 2.x)
- [ ] Garantía y factura

## Pasos (se completan cuando llegue el equipo)
1. Conectar un puerto LAN de la ONU al puerto WAN del AX23.
2. Entrar al panel del AX23 y poner clave de administración nueva.
3. Cambiar la subred LAN a 192.168.50.0/24 (distinta a la de la ONU).
4. Crear Wi-Fi privado WPA2/WPA3 con clave que solo conoces.
5. Pasar PC y celular a la red privada.
6. Prueba: desde un dispositivo de invitados, intentar llegar a 192.168.50.x (debe fallar).
7. Crear la red de invitados en el AX23 (aislada) y pasar ahí a las visitas y familiares.
8. Apagar el Wi-Fi de la ONU (la ONU sigue encendida).
9. Dejar firmware original unos días; luego OpenWrt (nivel 3).

## Pruebas de aceptación
- [ ] Internet funciona en ambas redes
- [ ] Invitados no ven la red privada
- [ ] Puertos LAN del AX23 funcionan
- [ ] Wi-Fi de la ONU apagado y todo funciona por el AX23
