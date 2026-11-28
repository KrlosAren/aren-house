# ADR-021: pc1-node asume gateway y control plane (rp1 retirado)

**Estado:** Aceptado
**Fecha:** 2026-11-28
**Reemplaza parcialmente:** el rol de rp1-master como gateway/control plane (ADR-012, ADR-017, ADR-018)

## Contexto: el incidente

El 2026-11-27 (~19:00) rp1-master desapareció de la red: sin Tailscale, sin API de k3s, sin las URLs `*.tailb0ca85.ts.net`. Con rp1 caído se cayó todo el homelab, porque rp1 era a la vez **gateway** (WAN↔LAN, NAT, dnsmasq, Tailscale) y **control plane**.

Diagnóstico (2026-11-28), por capas:

| Síntoma | Causa encontrada |
|---|---|
| Adaptador USB WAN (`enx00e04c683da2`) con `NO-CARRIER` en rp1 y en pc1 | **Puerto del módem / cable** dañado. El adaptador estaba sano: con otro cable y otro puerto tiene enlace, 0 errores y ARP a módem y LAN |
| `eth0` de rp1: enlace 1 Gbps pero `RxGoodPkt = 0` en el switch y **~290 M errores de RX** | **PHY Ethernet de rp1 dañado.** El fallo siguió a rp1 al cambiar de cable y de puerto del switch. Tormenta de ~20 k interrupciones/s → `rcu_preempt stalls` |
| Alimentación | Descartada: `vcgencmd get_throttled = 0x0` |
| Hipótesis de causa raíz | **Evento eléctrico** que entró por la red: en el mismo período fallaron un puerto del módem, el cable/puerto de la WAN y el `eth0` de rp1. rp2/rp3/pc1 sin errores |

Errores de diagnóstico que costaron tiempo (para no repetirlos):
- Se culpó primero al adaptador, después al módem, y en ambos casos se descartó o confirmó tarde. **Cuando varias pruebas fallan igual, buscar el factor común antes de concluir.** Las estadísticas por puerto del switch (`Rx` = 0 en un sentido) y `ip -s link` (errores de RX) fueron lo que resolvió el caso: "link UP" no significa que pasen datos.
- `tailscale up` se colgó sin internet (y además resetea flags: usar `tailscale set`).

## Opciones evaluadas

| | Esfuerzo | Riesgo |
|---|---|---|
| A. rp1 con adaptadores USB nuevos (WAN + LAN) | Bajo | Bajo, pero rp1 sigue siendo el gateway con `eth0` dañado |
| **B. pc1 asume gateway + control plane** | Alto | Medio |
| C. Solo control plane a pc1 | Medio | No resuelve: el gateway seguía caído |

## Decisión: B

**pc1-node (x86, i7-4770) es el gateway y el control plane.** rp1-master queda retirado.

### Cómo se migró sin reconfigurar clientes (conservar identidades)
- **IP `10.0.0.1`** se agregó a pc1 (además de su `10.0.0.4`): los agentes (`K3S_URL=https://10.0.0.1:6443`), el gateway por defecto y el DNS de los nodos, y los `tls-san` de los certificados siguen siendo válidos **sin tocar rp2/rp3**.
- **Estado de k3s:** `state.db` + `-wal` + `-shm` (SQLite) + `tls/` + `token` copiados del SSD de rp1 (montado `ro,noload` en pc1, verificados por sha256) a `/var/lib/rancher/k3s/server/`. pc1 pasó de `k3s-agent` a `k3s server` con la misma versión (v1.34.6+k3s1) y **conservando el nombre de nodo `pc1-node`** (Frigate y su PV de 100 Gi están fijados a él).
- **Identidad de Tailscale:** se copió `/var/lib/tailscale/` de rp1 → pc1 es el mismo nodo `100.107.98.121`, `tag:homelab`, subnet router `10.0.0.0/24` y los 7 Tailscale Services. Kubeconfig, URLs, Atajos de iOS y `/etc/resolver` de la Mac siguen funcionando sin cambios. Solo cambió el nombre visible (`pc1-node`).
- **WAN `192.168.1.89`** (la que tenía rp1) en el mismo adaptador USB, ahora en pc1: DNS `*.k8s.homelab.local`, DNAT de Ingress y Ansible sin cambios.

### Red de pc1
- WAN: `enx00e04c683da2` (adaptador USB Realtek), `192.168.1.89/24` fija, gateway `192.168.1.1`.
- LAN: `enp2s0`, `10.0.0.4/24` + `10.0.0.1/24`.
- netplan `/etc/netplan/01-network.yaml`; UFW `before.rules` con NAT/DNAT/FORWARD (mismas reglas que rp1, `eth0` → `enp2s0`); dnsmasq con DNS en LAN/WAN/Tailscale y DHCP solo en la LAN.
- `net.ipv4.conf.*.send_redirects=0` (`/etc/sysctl.d/99-gateway.conf`).
- El cambio de una a dos interfaces se aplicó con **reversión automática programada** (`systemd-run --on-active`), cancelada tras verificar.

## Consecuencias

**Positivas**
- El homelab volvió completo: 3 nodos Ready, 22/22 pods, las 7 URLs, cámara, alertas y Watchdog.
- Gateway en hardware x86 con más RAM y slots PCIe (futura NIC de dos puertos, mejor que USB).

**Negativas / pendientes**
- **pc1 es el nuevo punto único de falla** (antes lo era rp1). Su disco es un HDD.
- Servicios de rp1 que **no se migraron**: PostgreSQL en Docker (lo usaba n8n, no desplegado; `k8s-apps/n8n/02-pg-endpoints.yml` apunta a `10.0.0.1`), Traefik en Docker (servicios legacy `*.homelab.local`), WireGuard, NFS. Sus datos siguen en el SSD de rp1.
- Playbooks escritos para rp1 (`gateway.yml`, el server de `k3s.yml`, el gateway de `firewall.yml`) tienen un **seguro** que los detiene; hay que adaptarlos a pc1 antes de quitarlo (`-e gateway_play_revisado=true`).
- **El SSD de rp1 tiene la misma identidad de Tailscale**: no arrancar rp1 con ese SSD sin antes borrar `/var/lib/tailscale/` (se pelearían el nodo).
- rp3 arrancó con la fecha de su último apagado (sin RTC) y chrony con NTS no pudo validar TLS → TLS de k3s fallaba. Se corrigió con `date -s`. **Batería de RTC para las Pi** recomendada.
- pc1 tiene `/run/systemd/network/zzzz-dracut-default.network` (DHCP en cualquier interfaz nueva): una NIC nueva pide IP sola. En un gateway puede generar conflictos.

## Recomendaciones
- Protector contra sobretensiones en la línea del módem y en la alimentación del rack.
- Adaptador USB-Ethernet de repuesto (o NIC PCIe de dos puertos en pc1).
- Decidir el destino de rp1 (reparar/reemplazar como worker) y migrar o descartar PostgreSQL/Traefik de Docker.

## Adenda (2026-11-28, tarde): rp1 vuelve como worker `rp1-node`

El SSD de rp1 se limpió desde pc1 (montado por USB) para quitarle el rol de gateway: red `eth0` 10.0.0.6 (sin la `10.0.0.1` que ahora es de pc1, ni WAN), hostname `rp1-node` (también en el `user-data` de cloud-init, con `preserve_hostname: true` y `network: {config: disabled}` para que cloud-init no lo revierta), deshabilitados k3s server, Tailscale, dnsmasq, Docker/PostgreSQL, netfilter-persistent, WireGuard y NFS; borrados `/var/lib/tailscale/` (identidad duplicada de pc1), la copia del estado de k3s server y las credenciales del nodo `rp1-master`; instalado `k3s-agent` igual que rp2 (`K3S_URL=https://10.0.0.1:6443`) y el firewall de worker de rp2. Se conservaron las imágenes (15 GB) y los volúmenes de Docker/PostgreSQL. Respaldo de lo modificado en pc1: `/var/lib/rancher/migracion-rp1/ssd-rp1-pre-limpieza.tgz`.

Resultado: `rp1-node` Ready, 0 errores en `eth0`, pero el enlace **negocia 100 Mbps**: a 1 Gbps (4 pares) la señal llegaba corrupta; a 100 Mbps (2 pares) funciona. Consistente con un PHY parcialmente dañado. Suficiente para un worker; no usarlo para tráfico pesado (p. ej. grabaciones).
