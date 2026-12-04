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
- ~~Playbooks escritos para rp1 (`gateway.yml`, el server de `k3s.yml`, el gateway de `firewall.yml`) con un **seguro** que los detiene~~ → **adaptados a pc1 y seguro quitado el 2026-12-03** (ver adenda).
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

## Adenda (2026-11-29): flapping de la WAN de pc1

Entre el 28-nov 18 h y el 29-nov 08:47 el enlace WAN (`enx00e04c683da2` → módem) se cortó y volvió ~200 veces (475 cambios de carrier en 24 h), en ráfagas de varios minutos: Tailscale, las URLs y la salida a internet de los nodos caían en cada ráfaga. pc1 no se reinició; sin desconexiones USB ni errores de `xhci`, 0 errores de RX en la interfaz, pero el enlace gigabit negociaba **100 Mb/s** → falla en los pares del cable o en el puerto del módem (el mismo tramo dañado en el incidente).

- Mitigación: WAN forzada a anunciar solo `100baset-full` con `/etc/systemd/network/05-wan-100m.link` (en pc1, fuera de git). Debe ordenarse **antes** que `10-netplan-enx00e04c683da2.link` (systemd aplica solo el primer `.link` que coincide) y repetir `Name`/`WakeOnLan`. rp1 recibió el equivalente `05-eth0-100m.link`.
- Nueva alerta `EnlaceInestable`: más de 3 cortes en 15 min en cualquier interfaz física.
- Pendiente: cambiar el cable y el puerto del módem; si persiste, reemplazar el adaptador (idealmente NIC PCIe).
- Nota operativa: la WAN tiene `ufw limit` en SSH; muchos SSH seguidos devuelven "Connection refused". Usar la IP de Tailscale o una sola sesión.

## Adenda (2026-11-30): adaptador WAN reemplazado

- 29-nov 21:42: cable y puerto del módem nuevos → estable. 21:58: se forzó `speed 1000` en remoto **sin reversión programada**; el enlace no levantó y pc1 quedó sin WAN ~20 h (no fue una falla nueva). Lección: todo cambio de red remoto, con `systemd-run --on-active` de reversión antes de aplicarlo.
- 30-nov: adaptador nuevo (RTL8153, `enxec1ac301530a`, MAC `ec:1a:c3:01:53:0a`). Llegó con DHCP (`zzzz-dracut-default.network`) y sin NAT/DNAT; se migró netplan, `before.rules`, `user*.rules`, dnsmasq y el `.link` con reversión de 5 min, se borraron las reglas iptables vivas del nombre viejo y se mandó ARP gratuito.
- El adaptador nuevo **también** negocia 100 Mb/s (no anuncia 1000 aunque lo soporta: *speed-down* del PHY Realtek ante pares que fallan) y tuvo cortes en sus primeros 20 min. Con dos adaptadores, dos cables y dos puertos con el mismo síntoma, el sospechoso pasa a ser el **módem** (chip de switch dañado por el evento eléctrico). Pendiente confirmar conectando adaptador + cable al switch TP-Link (sin módem).
- El forzado a 100 Mb/s (`Advertise=100baset-full`) se quitó: no evitó el flapping.

## Adenda (2026-12-03): WAN a 1 Gbps y DNS de los pods

- Tras cambiar el cable y reconectar todo, la WAN negoció **1000 Mb/s** (antes siempre 100) y quedó estable. rp1-node volvió Ready (100 Mb/s, 0 errores).
- Con CoreDNS corriendo en pc1, **todo el DNS de los pods hacía timeout** (incluido el Watchdog → `hc-ping.com`): dnsmasq filtra por la interfaz de *entrada* y los pods de pc1 llegan a `10.0.0.1` por `cni0`, no por `enp2s0`. Se agregó `interface=cni0` + `no-dhcp-interface=cni0`.
- Eso destapó otro fallo: con `search … homelab.local` y `ndots:5`, el comodín `address=/.homelab.local/10.0.0.1` respondía a los nombres de búsqueda (`mosquitto.cameras.svc.cluster.local.homelab.local` → `10.0.0.1`) → `alarma-visual` y `frigate-estado` en CrashLoop ("Connection refused"). Antes quedaba oculto porque esas consultas morían por timeout y el resolver seguía con el nombre real. Se **quitó el comodín** (apuntaba al Traefik Docker de rp1, no migrado); `homelab.local` conserva los `host-record` de los nodos y `*.k8s.homelab.local`.
- Limitación: dnsmasq responde NXDOMAIN al AAAA de `*.k8s.homelab.local` → los pods con musl (Alpine) no lo resuelven. Sin uso actual.

## Adenda (2026-12-03, noche): WAN de respaldo por WiFi y *speed-down* del PHY

**Corrección de la conclusión "era el cable".** Tras una desconexión manual de 6 h, al reconectar el mismo cable la WAN volvió a negociar **100 Mb/s**: el módem ofrecía `1000baseT/Full`, pero el adaptador **había dejado de anunciarlo**. Es el *speed-down* del PHY Realtek: si el entrenamiento a gigabit falla al conectar (p. ej. un conector que entra en ángulo y los 4 pares no tocan a la vez), baja a 100 y se queda ahí hasta que algo lo reinicie. `ethtool -s enxec1ac301530a advertise 0x03f autoneg on` lo devolvió a 1000 Mb/s (3 s de corte, estable después). Parte del "100 Mb/s con dos adaptadores y dos cables" de las adendas anteriores pudo ser este estado pegado; el flapping de 475 cortes/día sí apuntaba a un problema físico (cable/conectores), y desapareció con el cable nuevo.

- `/etc/systemd/network/05-wan.link` ahora tiene `AutoNegotiation=yes` y `Advertise=… 1000baset-full`: cubre arranque y reconexión del adaptador, **no** la reconexión del cable (para eso, el `ethtool` de arriba). Alerta `WanVelocidadReducida` (info) si queda bajo 1 Gb/s por 30 min.

**WAN de respaldo por WiFi.** pc1 tiene una tarjeta PCIe **Realtek RTL8192CE** (`wlp3s0`, 802.11n, solo 2.4 GHz, driver `rtl8192ce`). Señal desde el rack: **-48/-50 dBm** a la red **LaCasona** del módem (canal 11), tx ~144 Mb/s.

| | Cable (principal) | WiFi (respaldo) |
|---|---|---|
| Interfaz | `enxec1ac301530a` | `wlp3s0` → LaCasona |
| IP | 192.168.1.89 fija | DHCP (192.168.1.164), métrica **600** |
| Config | `/etc/netplan/01-network.yaml` | `/etc/netplan/02-wifi-respaldo.yaml` (600, PSK hex de `wpa_passphrase`, no la clave) |

- **Failover sin daemon**: al perder carrier, networkd retira la ruta por defecto del cable y queda la de métrica 600. Prueba real (cable desconectado/reconectado): cambio en < 2 s en ambos sentidos, **0 pérdidas** de ping a internet ni del NAT de la LAN; Tailscale pasó a conexión directa por `.164` y volvió a `.89` solo.
- Solo detecta **pérdida de enlace físico**: con enlace pero sin tráfico (módem colgado) no conmuta.
- `before.rules`: MASQUERADE `-o wlp3s0` y FORWARD `enp2s0 ↔ wlp3s0`. Sin DNAT por WiFi: los Ingress `*.k8s.homelab.local` apuntan a `.89` y **no funcionan desde la casa en respaldo** (Tailscale Services sí).
- `/etc/sysctl.d/99-wan-respaldo.conf`: `arp_ignore=1`/`arp_announce=2` en ambas WAN (dos interfaces en la misma subred → evitar *ARP flux*) e `ignore_routes_with_linkdown=1`.
- `/etc/modprobe.d/rtl8192ce.conf`: `ips=0 fwlps=0 swlps=0` (ahorro de energía del driver `rtlwifi`, causa conocida de cortes) + `iw … power_save off`.
- dnsmasq **no** escucha en `wlp3s0` (lista `interface=`): nunca sirve DHCP/DNS a la casa por la WiFi.
- Alerta `WanEnRespaldo` (warning): cable sin enlace > 5 min con la WiFi arriba.
- Aprendizajes de la aplicación: netplan con backend networkd **no acepta `match:` en `wifis`** (solo nombre de interfaz); `before.rules` (formato `iptables-restore`) **no admite comentarios al final de línea**; cada `ufw reload` **duplica** las reglas de la tabla `nat` (limpiarlas a mano). Todo se aplicó con `systemd-run --on-active=300` de reversión, cancelada tras verificar. Respaldos y scripts en `/root/wifi-respaldo/` (pc1).

## Adenda (2026-12-03): playbooks del gateway adaptados a pc1 (seguro quitado)

`gateway.yml`, el play del server de `k3s.yml` y el del gateway de `firewall.yml` se reescribieron para **reproducir exactamente** la configuración real de pc1: los templates se generaron desde los archivos de pc1, con variables en `inventory/group_vars/gateway.yml`. Prueba: `--check --diff` contra pc1 da 0 cambios en netplan, WiFi, `.link`, sysctl, dnsmasq, `before.rules`, las 11 reglas de UFW y `config.yaml` de k3s. Lo que habrían roto las versiones de rp1:

| Playbook | Daño evitado |
|---|---|
| `gateway.yml` (rol dnsmasq) | Reescribía `/etc/netplan/01-network.yaml` con la WAN por DHCP y sin `10.0.0.4`; detenía dnsmasq en cada ejecución; instalaba WireGuard/NFS (no corren en pc1) |
| `firewall.yml` (gateway) | `ufw --force reset` (restaura `before.rules` de fábrica → sin NAT); segundo bloque `*nat`; abría 80/443/6443 a la WAN |
| `firewall.yml` (nodos) | pc1 también está en `nodes` → `ufw reset` con reglas de worker |
| `k3s.yml` (server) | Editaba `/boot/firmware/cmdline.txt` (no existe en x86), `netfilter-persistent save` (contradice UFW) |
| `k3s.yml` (agentes) | Pisaba el `config.yaml` del server de pc1; dependía de `rp1-master` (agregar un nodo fallaba) |
| `dns-client.yml` | Detenía `systemd-resolved` en pc1 (Tailscale lo usa) |

- Red: rol nuevo `gateway_red`. Un cambio de netplan se aplica con reversión automática (`systemd-run --on-active`) y `rescue` que restaura de inmediato si falla la validación o la verificación de salida a internet.
- UFW: handler `/usr/local/sbin/ufw-recargar` (`ufw reload` duplica las reglas nat; el script deja una copia de cada una). Probado: 4 reglas → `ufw reload` 8 → script 4.
- Limitaciones: el módulo `ufw` no borra reglas que sobren; la PSK de la WiFi no está en git (sin `-e wifi_respaldo_psk` ese archivo no se toca); los roles `wireguard` y `nfs` quedan en el repo sin usarse.
