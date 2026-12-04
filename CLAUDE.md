# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

Homelab con Raspberry Pi 5 (arm64) y una PC x86_64. **`pc1-node` (x86, i7-4770, HDD 1 TB) es gateway/router + k3s control plane + worker** desde nov 2026 (ADR-021). `rp1-node`, `rp2-node` y `rp3-node` son workers con SSD local → **cluster multi-arquitectura**. rp1 fue el gateway hasta ADR-021 (su `eth0` quedó dañado: ahora negocia solo 100 Mbps) y volvió como worker `rp1-node`.

**Usuario:** Experiencia sólida en Docker, aprendiendo Kubernetes paso a paso. Migra servicios Docker → k3s de forma gradual.

---

## Comandos comunes

```bash
# Ansible — correr desde homelab-ansible/
cd homelab-ansible
ansible-playbook playbooks/<playbook>.yml --check   # dry-run
ansible-playbook playbooks/<playbook>.yml --limit gateway
ansible-playbook playbooks/<playbook>.yml --tags nat,forward

# kubectl
kubectl get pods -A
kubectl logs -n <ns> <pod> --tail=50
kubectl rollout restart deployment/<name> -n <ns>
kubectl apply -f k8s-apps/<app>/

# SSH a nodos (con Tailscale activo, vía subnet router de pc1)
ssh admin@10.0.0.2                            # directo
ssh -J admin@100.107.98.121 admin@10.0.0.2    # fallback si la ruta no está activa

# Verificar estado del cluster
kubectl get nodes -o wide
kubectl get svc -A | grep LoadBalancer
```

---

## Arquitectura de red

```
Internet (CGNAT)
      │
 Modem ISP (192.168.1.x/24)
      │
 enxec1ac301530a  ← WAN: adaptador USB Realtek, IP FIJA 192.168.1.89 (netplan)
 wlp3s0           ← WAN de RESPALDO: WiFi LaCasona, DHCP (.164), métrica 600
      │
 pc1-node  (10.0.0.1 + 10.0.0.4) ← Gateway + k3s control plane + worker (ADR-021)
      │
 enp2s0 LAN 10.0.0.0/24
      │
 Switch TP-Link (10.0.0.5)
      ├── rp1-node  10.0.0.6  k3s worker, SSD 240GB (ex gateway; eth0 a 100 Mbps)
      ├── rp2-node  10.0.0.2  k3s worker, SSD 500GB
      └── rp3-node  10.0.0.3  k3s worker, SSD 500GB

Tailscale VPN: 100.x.x.x (mesh, bypasses CGNAT)
  Gateway Tailscale IP: 100.107.98.121  (identidad heredada de rp1; nombre visible pc1-node)
  Mac Tailscale IP:        100.70.50.39
```

| Device | IP LAN | MAC | Rol |
|--------|--------|-----|-----|
| pc1-node | 10.0.0.4 + **10.0.0.1** | 44:8a:5b:5b:0e:4f | **Gateway + k3s control plane** + worker x86_64 (`enp2s0`) |
| rp2-node | 10.0.0.2 | 2c:cf:67:a9:b9:13 | k3s worker |
| rp3-node | 10.0.0.3 | 2c:cf:67:88:9e:f5 | k3s worker |
| rp1-node | 10.0.0.6 | 2c:cf:67:a9:b8:51 | k3s worker (ex rp1-master, ADR-021). `eth0` solo funciona a **100 Mbps** (a 1 Gbps: errores masivos de RX) |
| switch | 10.0.0.5 | ec:75:0c:ff:fc:d6 | TP-Link SG105PE |

**Red de la casa (módem Movistar 192.168.1.0/24, WiFi "casona") — fuera del homelab:**

| Device | IP | MAC | Rol |
|--------|----|-----|-----|
| Módem Movistar (MitraStar) | 192.168.1.1 | 44:3b:14:fc:15:c0 | Router ISP, DHCP de la casa |
| Gateway WAN (pc1) | 192.168.1.89 (fija) | ec:1a:c3:01:53:0a | Adaptador USB RTL8153 `enxec1ac301530a` (nuevo, 30-nov-2026) |
| Gateway WAN respaldo (pc1) | 192.168.1.164 (DHCP) | 00:25:18:00:0f:df | WiFi PCIe RTL8192CE `wlp3s0` → LaCasona (solo 2.4 GHz) |
| Cámara Tapo C110 | 192.168.1.162 (reservada en el módem) | 3c:78:95:4c:6b:a4 | WiFi 2.4 "casona", RTSP :554, consumida por go2rtc |
| Foco WiZ **living** (`ESP25_SHRGB_01`, fw 1.38.0) | 192.168.1.165 (DHCP) | 98:77:d5:23:1f:1e | WiFi "casona", control local UDP :38899 ✅ |
| Foco WiZ **habitación principal** (`ESP25_SHRGB_01`, fw 1.30.40) | 192.168.1.166 (DHCP) | 98:77:d5:23:3b:66 | WiFi "casona", control local UDP :38899 ✅ |

**Focos WiZ:** control local `{"method":"setPilot","params":{"state":true,"r":255,"g":0,"b":0,"dimming":100}}` por UDP :38899 (`getPilot` para leer). Desde fw ~1.30 requiere en la app WiZ → *Local communication settings* → **Allow local** + la opción **sin** "Only verified controls": con "verified" el foco exige órdenes firmadas (HMAC con clave de la nube) y responde `Invalid params` a todo, aunque `getPilot` siga funcionando. Sin firma = cualquiera en "casona" puede controlarlos. El ajuste llega a cada foco desde la nube (puede tardar o requerir cortar la luz: así se aplicó al de la habitación). Apagado en el **interruptor de pared** = sin red, ni la app ni el homelab lo controlan.

Los pods alcanzan 192.168.1.x vía el MASQUERADE del gateway (pc1). Para ver equipos WiFi de la casa, escanear desde pc1 (cableado) — desde la Mac por WiFi se pierden dispositivos 2.4 GHz en ahorro de energía.

| Red | Rango | Uso |
|-----|-------|-----|
| LAN | 10.0.0.0/24 | Red física |
| DHCP | 10.0.0.100-200 | Clientes dinámicos |
| MetalLB | 10.0.0.50-60 | LoadBalancer IPs |
| Pods | 10.42.0.0/16 | Flannel |
| Services | 10.43.0.0/16 | ClusterIPs |

**WAN: adaptador USB RTL8153 reemplazado el 30-nov-2026** (el anterior, MAC `00:e0:4c:68:3d:a2`, tuvo ~475 cortes en 24 h). `/etc/systemd/network/05-wan.link` en pc1 fija el nombre (va **antes** del `.link` de netplan: systemd aplica solo el primero que coincide). Al cambiar de adaptador cambian nombre y MAC: actualizar netplan, `/etc/ufw/before.rules`, `user.rules`/`user6.rules`, `/etc/dnsmasq.conf` y ese `.link`, borrar las reglas iptables vivas del nombre viejo (`ufw reload` no limpia nat) y mandar ARP gratuito. Alerta `EnlaceInestable` (`node_network_carrier_changes_total`). **Speed-down del PHY Realtek:** tras una reconexión defectuosa del cable el adaptador deja de anunciar 1000baseT y queda en 100 Mb/s aunque el módem ofrezca gigabit (alerta `WanVelocidadReducida`). Arreglo: `sudo ethtool -s enxec1ac301530a advertise 0x03f autoneg on` (3 s de corte; seguro con el respaldo WiFi). `05-wan.link` tiene `Advertise=` con 1000baset-full para arranque/reconexión del adaptador. **Nunca forzar `speed 1000`** (sin autoneg): el enlace no levantó y pc1 quedó sin WAN 20 h (29-nov).

**WAN de respaldo por WiFi** (3-dic-2026, ADR-021): `wlp3s0` (RTL8192CE, solo 2.4 GHz) conectada a **LaCasona** con DHCP y ruta por defecto de **métrica 600**; el cable tiene métrica 0. Si el cable pierde enlace, networkd retira su ruta y todo sale por la WiFi (< 2 s, probado sin pérdidas); al volver el cable, regresa solo. Solo detecta pérdida de enlace físico. En respaldo: Tailscale y salida de los nodos funcionan; los Ingress desde la casa **no** (apuntan a `.89`). Alerta `WanEnRespaldo`. Archivos en pc1: `/etc/netplan/02-wifi-respaldo.yaml` (PSK hex, permisos 600; **netplan+networkd no acepta `match:` en `wifis`**), `/etc/sysctl.d/99-wan-respaldo.conf` (`arp_ignore`/`arp_announce`, `ignore_routes_with_linkdown`), `/etc/modprobe.d/rtl8192ce.conf` (sin ahorro de energía), MASQUERADE/FORWARD de `wlp3s0` en `before.rules`. dnsmasq **no** escucha en `wlp3s0`. ⚠️ Cada `ufw reload` duplica las reglas de la tabla `nat`: revisar `iptables -t nat -S` y borrar duplicados.

**IP WAN del gateway: `192.168.1.89` fija** en netplan (antes DHCP en rp1). El módem tiene esa IP asociada a la MAC del adaptador. Si se cambia de adaptador o de IP, mandar ARP gratuito (`arping -U -I <wan> -s <ip> <ip>`): el módem y la Mac quedan con la MAC vieja en caché y el tráfico se pierde.

---

## Configuraciones críticas

### k3s server en pc1 (ADR-021)

`/etc/rancher/k3s/config.yaml` en pc1-node (template `playbooks/templates/k3s-server-config.yaml.j2`, play del server de `k3s.yml`):
```yaml
node-ip: 10.0.0.4            # nombre de nodo pc1-node: Frigate y su PV están fijados a él
flannel-iface: enp2s0        # OBLIGATORIO: con WAN + LAN, sin esto Flannel puede elegir la WAN
write-kubeconfig-mode: "0644"
disable: [servicelb]
tls-san: [10.0.0.1, 10.0.0.4, 192.168.1.89, 100.107.98.121]
```
Los agentes usan `K3S_URL=https://10.0.0.1:6443` (IP heredada de rp1). SQLite en `/var/lib/rancher/k3s/server/db/state.db` (+ `-wal`/`-shm`: copiar los tres juntos y con k3s detenido).

### dnsmasq: interfaces

dnsmasq escucha en **tres interfaces** — si falta alguna, el DNS falla para ese cliente:

```ini
interface=enp2s0         # LAN — DHCP + DNS
interface=enxec1ac301530a  # WAN — solo DNS (la casa resuelve *.k8s.homelab.local)
interface=tailscale0     # Tailscale — solo DNS (Mac y otros clientes VPN)
interface=cni0           # pods de pc1 (CoreDNS) — llegan a 10.0.0.1 por cni0, no por enp2s0
no-dhcp-interface=enxec1ac301530a
no-dhcp-interface=tailscale0
no-dhcp-interface=cni0
```

Sin `cni0`, cuando CoreDNS cae en pc1 **todo** el DNS externo de los pods hace timeout (incluido el Watchdog → `hc-ping.com`). Se manifestó el 3-dic-2026.

**Sin comodín `*.homelab.local`** (quitado 3-dic-2026): los pods tienen `search … homelab.local` y `ndots:5`, y `address=/.homelab.local/10.0.0.1` respondía `10.0.0.1` a `mosquitto.cameras.svc.cluster.local.homelab.local` o `hc-ping.com.homelab.local` → "Connection refused" (apuntaba al Traefik Docker de rp1, no migrado). Ahora `homelab.local` solo tiene los `host-record` (rp1/rp2/rp3/pc1/gateway) y `*.k8s.homelab.local`. **No volver a poner un comodín en un dominio de `search`.** Limitación conocida: dnsmasq responde NXDOMAIN (no NODATA) al AAAA de `*.k8s.homelab.local` y musl (Alpine) descarta el nombre → desde pods Alpine no resuelve (no se usa: los Ingress son para la casa).

En pc1: `/etc/dnsmasq.conf` generado por `roles/dnsmasq/templates/dnsmasq.conf.j2` (`gateway.yml --tags dnsmasq`); DHCP solo con `dhcp-range=enp2s0,...`. Reservas DHCP y `host-record` en `inventory/group_vars/gateway.yml`.

### DNS desde Mac (Tailscale)

Los archivos `/etc/resolver/` deben apuntar a la IP Tailscale del gateway (pc1, heredada de rp1), no a 10.0.0.1:
```
/etc/resolver/homelab.local      → nameserver 100.107.98.121
/etc/resolver/k8s.homelab.local  → nameserver 100.107.98.121
```
Si la IP Tailscale cambia (reinstalación): `tailscale status | grep 100.107.98.121` / el nodo `pc1-node`, y actualizar ambos archivos.

### Firewall: UFW + k3s no usar netfilter-persistent

Tres componentes modifican iptables al arrancar: **UFW**, **k3s** (kube-router + Flannel), **Tailscale**. Pueden pisarse entre sí.

**Regla**: nunca usar `netfilter-persistent` junto con UFW. Son mecanismos de persistencia incompatibles — `netfilter-persistent save` guarda un snapshot que sobrescribe las reglas de UFW en el próximo boot.

Las reglas NAT/FORWARD van en `/etc/ufw/before.rules` (gestionado por `playbooks/firewall.yml`). Las reglas FORWARD deben ser **explícitas** — no confiar solo en `DEFAULT_FORWARD_POLICY="ACCEPT"` porque kube-router se inserta primero en la cadena.

Si se ejecutó `netfilter-persistent save` por error:
```bash
sudo systemctl disable netfilter-persistent
sudo rm -f /etc/iptables/rules.v4 /etc/iptables/rules.v6
ansible-playbook playbooks/firewall.yml --limit gateway --tags nat
```

### IPs estáticas en nodos (netplan)

rp2 y rp3 usan IP estática via netplan — **no dependen de DHCP** (ADR-015). **Sin batería de RTC** arrancan con la fecha del último apagado: si es muy vieja, chrony con NTS no valida TLS y k3s falla con errores de certificado → `sudo date -s @$(date +%s)` desde la Mac y reiniciar chrony + k3s-agent.

`/etc/netplan/01-network.yaml` en cada nodo:
```yaml
network:
  version: 2
  ethernets:
    eth0:
      dhcp4: false
      addresses: [10.0.0.X/24]
      routes: [{to: default, via: 10.0.0.1}]
      nameservers:
        addresses: [10.0.0.1]
        search: [homelab.local]
```

---

## Flujo de tráfico k8s

```
Cliente → DNS → *.k8s.homelab.local → 192.168.1.89 (WAN del gateway)
       → DNAT :80/:443 → 10.0.0.50 (MetalLB)
       → Traefik k3s → Ingress → Service → Pod
```

- `*.homelab.local`: sin comodín desde 3-dic-2026 (solo `rp1/rp2/rp3/pc1/gateway.homelab.local`); los servicios legacy de Traefik Docker no se migraron
- `*.k8s.homelab.local` → IP WAN del gateway → DNAT → MetalLB 10.0.0.50

⚠️ **El DNAT solo aplica a tráfico que entra por la WAN** (`-i enxec1ac301530a`). Consecuencias:
- Todo Ingress es visible para **cualquiera en el WiFi "casona"** (invitados incluidos). No exponer por Ingress apps sin login.
- Desde fuera de casa (Tailscale) los Ingress **no** funcionan.

### Dos formas de exponer un servicio

| | Ingress (Traefik) | **Tailscale Services** en el gateway (ADR-017) |
|---|---|---|
| URL | `http://miapp.k8s.homelab.local` | `https://<nombre>.tailb0ca85.ts.net` (sin puerto) |
| Quién accede | Cualquiera en "casona" | Solo dispositivos del tailnet |
| Desde fuera de casa | ❌ | ✅ |
| TLS | ❌ (Cert-Manager pendiente) | ✅ Let's Encrypt automático, un certificado por servicio |
| Usar para | Apps no sensibles o con login propio | Apps sensibles / sin auth (cámara, notificaciones) |

**Ingress:** `Service` (ClusterIP) + `Ingress` con host `miapp.k8s.homelab.local`. DNS ya resuelve.

**Tailscale Service** (cada uno recibe su propia IP virtual del tailnet y su nombre):
1. Fijar `spec.clusterIP` en el Service de k8s (el host de Tailscale no resuelve el DNS del cluster)
2. Admin Tailscale → **Services → Define a Service**: nombre + endpoint `tcp:443`
3. Política (Access controls): agregar `svc:<nombre>` al grant de `autogroup:member` (ip `443`) y a `autoApprovers.services` → `["tag:homelab"]`
4. Agregar `{name, target}` a `tailscale_services` en `homelab-ansible/playbooks/tailscale.yml` y correr `--tags serve`
5. ⚠️ El nombre debe coincidir **exactamente** en consola, política y playbook (ej. `camera` ≠ `camara`): si no, el DNS no resuelve o la conexión no llega (timeout), sin ningún error

Requisito: el gateway (pc1, identidad heredada de rp1) tiene **`tag:homelab`** (los hosts de Services deben tener tag; además desactiva el vencimiento de la llave).

| Servicio | URL | ClusterIP destino |
|---|---|---|
| `svc:camera` (go2rtc) | `https://camera.tailb0ca85.ts.net` | 10.43.92.177:1984 |
| `svc:ntfy` | `https://ntfy.tailb0ca85.ts.net` | 10.43.200.10:80 |
| `svc:frigate` | `https://frigate.tailb0ca85.ts.net` | 10.43.200.11:5000 |
| `svc:prometheus` | `https://prometheus.tailb0ca85.ts.net` | 10.43.200.12:9090 |
| `svc:grafana` | `https://grafana.tailb0ca85.ts.net` | 10.43.200.13:3000 |
| `svc:alertmanager` | `https://alertmanager.tailb0ca85.ts.net` | 10.43.200.14:9093 |
| `svc:casa` (PWA) | `https://casa.tailb0ca85.ts.net` | 10.43.200.15:80 |


---

## Storage

| StorageClass | Provisioner | Uso |
|---|---|---|
| `local-path` (default) | rancher.io/local-path | Todas las apps stateful |

- **Longhorn removido** (ADR-016) — causaba bloqueos de kernel en rp3 (iSCSI). StorageClasses `longhorn`/`longhorn-static`, PVs huérfanos y CSIDriver eliminados (nov 2026). `local-path` es la **única** StorageClass default.
- **Siempre declarar `storageClassName: local-path`** en PVCs y en values de Helm (ej. Redis de falcosidekick, Loki) — no depender del default.
- **local-path** usa `WaitForFirstConsumer` — el PVC permanece Pending hasta que un Pod lo use, esto es normal.
- Los pods stateful tienen `nodeSelector` explícito — si se mueven de nodo pierden sus datos. Preferir workers con SSD (rp2/rp3) salvo I/O secuencial (pc1, HDD).
- Paths en workers: `/mnt/ssd` (SSD montado), `/mnt/ssd/rancher`, `/mnt/ssd/docker`
- **pc1-node:** LV `ubuntu-vg/rancher` (600 G, HDD) montado directo en `/var/lib/rancher` → imágenes y PVs local-path no llenan `/`. ~228 G libres en el VG (`lvextend -r`). HDD: bueno para grabaciones, malo para I/O aleatorio (Prometheus sigue en rp2).
- Si un PV/namespace queda en `Terminating` por finalizers de un driver que ya no existe: `kubectl patch pv <pv> --type merge -p '{"metadata":{"finalizers":null}}'` (solo si el driver fue removido).

| App | Nodo pinado | Tamaño | Estado |
|-----|-------------|--------|--------|
| ntfy | rp3-node | 2Gi | Desplegado |
| Frigate | pc1-node | 100Gi (solo eventos) | Desplegado (PVC viejo `frigate-data` en rp2 se mantiene para rollback) |
| Prometheus | rp2-node | 20Gi | Desplegado |
| Grafana | rp3-node | 5Gi | Desplegado |
| Alertmanager | rp3-node | 2Gi | Desplegado |
| n8n | rp3-node | 5Gi | Manifiestos, no desplegado |

---

## Servicios en el gateway (pc1-node, ADR-021)

| Servicio | Tipo | Función |
|----------|------|---------|
| dnsmasq | systemd | DHCP (solo LAN `enp2s0`) + DNS (.homelab.local, .k8s.homelab.local) en LAN, WAN y Tailscale |
| k3s server | systemd | Kubernetes control plane (pc1 también es worker) |
| Tailscale | systemd | VPN mesh (`tag:homelab`, IP 100.107.98.121 heredada de rp1) + subnet router 10.0.0.0/24 + 7 Tailscale Services |
| UFW | systemd | Firewall — NAT/DNAT/FORWARD en /etc/ufw/before.rules (WAN `enxec1ac301530a` + respaldo `wlp3s0`, LAN `enp2s0`) |

**No migrados desde rp1** (sus datos siguen en el SSD de rp1): PostgreSQL en Docker (para n8n, no desplegado), Traefik en Docker (servicios legacy `*.homelab.local`), WireGuard, NFS/TFTP.

pc1 tiene `/run/systemd/network/zzzz-dracut-default.network` (DHCP en **cualquier** interfaz nueva): una NIC que se conecte pide IP sola. Para probar una NIC sin IP: un `.network` propio con `DHCP=no` y `arping -D -I <nic> <ip>`.

**iSCSI desactivado** en los 3 nodos (`playbooks/disable-iscsi.yml`): `iscsid.socket`, `iscsid.service` y `open-iscsi.service` enmascarados + `blacklist iscsi_tcp`. Reversible con `systemctl unmask`. Resto de Longhorn (ADR-016).

⚠️ **El GitHub Actions runner no está instalado** (estaba previsto en rp1, retirado) (no hay unit `actions.runner.*` ni `~/actions-runner`).

---

## Apps k8s desplegadas

Estado real del cluster (nov 2026). Verificar con `kubectl get ns` y `kubectl get pods -A` — **no asumir** que una app corre solo porque tiene manifiestos.

| App | Namespace | Storage | Acceso |
|-----|-----------|---------|--------|
| go2rtc (cámara C110) | cameras | — (stateless) | `https://camera.tailb0ca85.ts.net` (Tailscale Service) |
| ntfy | ntfy | local-path (2Gi, rp3) | `https://ntfy.tailb0ca85.ts.net` (Tailscale Service) |
| Frigate | cameras | local-path (100Gi, pc1-node) | `https://frigate.tailb0ca85.ts.net` (Tailscale Service) |
| Prometheus | monitoring | local-path (20Gi, rp2) | `https://prometheus.tailb0ca85.ts.net` |
| Grafana | monitoring | local-path (5Gi, rp3) | `https://grafana.tailb0ca85.ts.net` (login) |
| Alertmanager | monitoring | local-path (2Gi, rp3) | `https://alertmanager.tailb0ca85.ts.net` |
| casa (PWA cámara/focos/homelab) | casa | — (stateless) | `https://casa.tailb0ca85.ts.net` (Tailscale Service) |
| Blackbox Exporter, kube-state-metrics | monitoring | — | interno |
| MetalLB | metallb-system | — | — |
| kite | kube-system | — | sin Ingress |

**Con manifiestos en `k8s-apps/` pero NO desplegadas** (borradas a propósito junto con Longhorn): `n8n/`, `registry/`. Al redesplegarlas, revisar los Ingress (ver "Dos formas de exponer un servicio").

**Sin desplegar aún:** `argocd/` (solo namespace + Ingress), `falco/` (Helm values; tiene un `TODO(human)` en `sockets:` — en k3s es `/run/k3s/containerd/containerd.sock`).

### go2rtc
- Credenciales RTSP en el Secret `camera-credentials` (ns `cameras`), creado con `kubectl create secret` — **no está en git**. Comando en el header de `02-go2rtc-deployment.yml`.
- Streams: `casona` (2304x1296 + audio AAC) y `casona_sub` (baja resolución). Ver: `.../stream.html?src=casona`
- Sin auth en go2rtc a propósito: no tiene Ingress, el acceso lo controla Tailscale.
- La imagen usa ENTRYPOINT `tini`: en `args` hay que incluir el binario (`["go2rtc", "-config", ...]`).

### Frigate
- v0.18.2 en **pc1-node** (ADR-019), detector **OpenVINO sobre CPU** (`ssdlite_mobilenet_v2` de la imagen amd64): inferencia ~15-25 ms en Frigate (en rp2 con TFLite eran ~63 ms). OpenVINO GPU no soporta Haswell. La config `openvino` **no funciona en arm64**: Frigate queda fijo en x86.
- **AppArmor propio `k8s-frigate`** (`playbooks/apparmor.yml`, ADR-019 adenda): en Ubuntu 26.04 el perfil de containerd impide señales entre procesos del contenedor (etiqueta apilada `//&unconfined`) → Frigate no podía matar su ffmpeg colgado y la cámara quedaba "offline" tras un corte. Sin el perfil cargado en el nodo, el pod no arranca.
- VAAPI (HD 4600, driver `LIBVA_DRIVER_NAME=i965`) probado y funcional, **no activado**: requiere `privileged` o Intel GPU device plugin y con el stream de 720p ahorra poco (9 % → 6 % de un core).
- Consume los streams de **nuestro go2rtc** (`go2rtc.cameras.svc:8554`) — la Tapo mantiene una sola conexión. Detecta en `casona_sub` (1280x720), graba `casona` (copia sin recodificar).
- **Máscaras** (cámara apunta a una TV): motion mask sobre la pantalla y el reloj OSD; object filter mask person/dog/cat sobre la pantalla (filtra por centro inferior del bounding box → personas reales frente a la TV siguen detectándose). Si se mueve la cámara, redibujar en la UI (Settings → Masks/Zones) y **copiar coordenadas al ConfigMap**.
- Grabación **solo eventos**: continuous/motion = 0 días; alerts (person) 30 días, pre 5s/post 10s; detections (dog, cat) 7 días.
- `/config` escribible vía `initContainer` que copia el ConfigMap en cada arranque → **cambios hechos en la UI de Frigate se pierden al reiniciar; editar `01-frigate-config.yml`**.
- `/dev/shm` (256Mi) y `/tmp/cache` (1Gi) son `emptyDir` en memoria (equivalente a `--shm-size`/tmpfs).
- Puerto 5000 = UI sin auth; acceso solo por Tailscale (ADR-017).
- **Armar/desarmar según presencia** (Atajos de iOS: "Al llegar" → desarmar, "Al salir" → armar; el iPhone necesita Tailscale con VPN On Demand). **Usar la API de casa** (booleano, 400 si el body es inválido):
  ```bash
  curl -X POST https://casa.tailb0ca85.ts.net/api/camara/deteccion \
    -H 'Content-Type: application/json' -d '{"activa":false}'   # o true
  ```
  En Atajos: POST, cuerpo JSON con `activa` de tipo **Booleano**. Llamada directa a Frigate (lo que hace casa por dentro; legacy):
  ```bash
  curl -X PUT https://frigate.tailb0ca85.ts.net/api/camera/casona/set/detect \
    -H 'Content-Type: application/json' -d '{"value":"OFF"}'   # o "ON"
  ```
  - `detect` OFF corta detección, alerts, grabación de eventos y notificaciones, y baja el detector OpenVINO de ~1 core a 0. Solo silenciar avisos sin dejar de grabar: `review_alerts`. Otras funciones (`motion`, `recordings`, `snapshots`, …) y `camera_name='*'` en `/api/openapi.json`.
  - El estado vive **solo en memoria**: al reiniciar Frigate vuelve a lo que dice el ConfigMap (`detect` ON). Falla segura, pero si Frigate se reinicia estando en casa, vuelve a notificar.
  - ⚠️ **Valores en MAYÚSCULAS** (`ON`/`OFF`). Frigate compara exacto: `off`/`On` no hace nada, pero igual responde `{"success":true}` y publica el valor en MQTT `detect/state` → parece apagado sin estarlo. Pasó con los Atajos del iPhone (nov 2026).
  - Estado real: `detection_enabled` en `/api/stats` (`kubectl exec -n cameras deploy/frigate -c frigate -- curl -s localhost:5000/api/stats`). **No confiar** en MQTT `detect/state` (repite el payload recibido), en `detection_fps` (0 también = escena sin movimiento) ni en `/api/config` (muestra el YAML cargado).
  - **Aviso de cada cambio** (`07-frigate-estado.yml`): pod que escucha MQTT `frigate/+/detect/state` (`mosquitto_sub -R`, ignora retenidos) y publica en ntfy `camara` con el token de frigate-notify: ON → "Cámara armada" (prio 3), OFF → "Cámara desarmada" (prio 4), otro valor → "Orden ignorada" (prio 4). Avisa en cada orden recibida, aunque no cambie el estado (OFF estando en OFF también notifica).
  - **Alarma visual** (`08-alarma-visual.yml`): review `alert` (persona) en MQTT `frigate/reviews` → foco WiZ del living (192.168.1.165) parpadea y queda en rojo 3 min, luego restaura su estado previo. Solo 19-07 h (`ALARMA_DESDE/HASTA`) y solo con la cámara armada (detect OFF = sin alerts). Python stdlib (MQTT mínimo propio, sin pip). Probar de día: `kubectl set env deploy/alarma-visual -n cameras ALARMA_DESDE=0 ALARMA_HASTA=24 ALARMA_SEGUNDOS=20` + evento manual; volver con `kubectl apply -f 08-alarma-visual.yml`.
  - La presencia por WiFi desde el gateway no es confiable (los equipos 2.4 GHz desaparecen en ahorro de energía) → usar la geocerca del teléfono.

### casa (PWA)
- `apps/casa`: API Go (solo stdlib) que embebe la PWA React (`go:embed web/dist`). Un binario, imagen distroless nonroot, multi-arch. ADR-020.
- Endpoints: `GET /api/estado` (cámara + focos + homelab en paralelo; cada fuente falla por separado), `POST /api/camara/deteccion {"activa":bool}`, `GET /api/camara/imagen`, `GET /api/camara/eventos/{id}/foto`, `GET /api/camara/vivo?calidad=sub|hd` (WebSocket → go2rtc `/api/ws`, MSE solo video; sub ~400 kbps, HD ~1 Mbps; la PWA lo corta a los 10 min), `POST /api/focos/{id} {"encendido","brillo","color":"#rrggbb","temp"}`.
- Estado de la cámara = `detection_enabled` de `/api/stats` (real). Tarda ~15 s en reflejar un cambio: la PWA muestra "Aplicando…" hasta confirmarlo.
- Video en vivo: proxy WebSocket en `vivo.go` (borra el header `Origin`: go2rtc rechaza orígenes distintos a su Host). Reproductor `VideoRTC` copiado de go2rtc v1.9.15 en `web/src/vendor/` — al actualizar go2rtc, volver a copiarlo. Sin WebRTC (necesita UDP directo al pod) ni audio (PCMA no va por MSE).
- Eventos: `GET /api/camara/eventos`, `/eventos/{id}/miniatura`, `/eventos/{id}/clip`. Frigate arma el mp4 al vuelo y **responde 200 aunque se pida Range**; Safari no reproduce sin 206 → casa baja el clip a un `emptyDir` `/clips` (máx. 15) y lo sirve con `http.ServeContent`.
- Salud 24 h: `GET /api/camara/salud` → 288 tramos de 5 min (`min_over_time` de fps/ping: rojo = cayó el video, ámbar = pérdida de ping) + disponibilidad exacta (subquery 30 s) + cortes.
- **Protección de origen** (`origen.go`): POST con `http.NewCrossOriginProtection` (Go 1.25) y el WebSocket del vivo con el mismo criterio (un GET que esa protección deja pasar; sin esto una web maliciosa podría leer el video). Atajos/curl (sin `Sec-Fetch-Site` ni `Origin`) pasan.
- Frigate 0.18: el alto de `latest.jpg` es `height=` (un `h=` se ignora en silencio).
- Focos por env `FOCOS=id:nombre:ip,...`. Imagen: `ghcr.io/krlosaren/aren-house-casa:<sha>`, la construye `.github/workflows/casa.yml` (runners de GitHub) en cada push a `apps/casa/**`. **Desplegar** = poner el SHA en `k8s-apps/casa/01-casa-deployment.yml` + `kubectl apply`, y **verificar que `/api/estado` devuelva ese SHA antes de commitear el tag** (un `apply` fallido por un corte del API dejó git diciendo "desplegado" sin estarlo).
- Desarrollo local: `cd apps/casa/web && npm run build`, luego `FRIGATE_URL=https://frigate.tailb0ca85.ts.net PROMETHEUS_URL=https://prometheus.tailb0ca85.ts.net FOCOS=... go run .` (Go ≥1.25; los focos solo si la Mac está en "casona"). Con `npm run dev` (proxy `/api` → :8080) para hot reload.

### Notificaciones (Frigate → ntfy)
```
Frigate --MQTT frigate/reviews--> Mosquitto --> frigate-notify --HTTP + snapshot--> ntfy topic "camara" --> 📱
```
- **Mosquitto** (`05-mosquitto.yml`): solo ClusterIP, anónimo (solo pods del cluster llegan).
- **frigate-notify** v0.5.4 (`06-frigate-notify.yml`): modo `reviews` → solo **alerts** (person), `min_score: 0.7`, `notify_once`, prioridad ntfy **5** (header `X-Priority`). Perros/gatos no notifican.
- Usuario ntfy `frigate`: **write-only** en `camara`. Token en Secret `frigate-notify-ntfy` (ns cameras, no en git); un `initContainer` lo inyecta reemplazando `__NTFY_TOKEN__` del ConfigMap en un `emptyDir` en memoria.
- ntfy tiene adjuntos habilitados (`attachment-cache-dir`, 5M/archivo, 72h).
- Probar sin pasar frente a la cámara (los eventos manuales tienen score 0 → usar `score`, y cerrarlos después):
  ```bash
  kubectl exec -n cameras deploy/frigate -c frigate -- curl -s -X POST -H 'Content-Type: application/json' \
    -d '{"duration":10,"score":0.95,"draw":{}}' localhost:5000/api/events/casona/person/create
  kubectl exec -n cameras deploy/frigate -c frigate -- curl -s -X PUT -H 'Content-Type: application/json' -d '{}' localhost:5000/api/events/<id>/end
  ```

### Monitoring (ns monitoring)
- Sin Ingress: todo por tailscale serve (8446-8448). Imágenes fijadas: Prometheus v3.13.5, Grafana 13.1.10, Alertmanager v0.34.2, KSM v2.20.0.
- Targets: apiserver, kubelet, cAdvisor, pods anotados, node-exporter (systemd en los 4 nodos, :9100), blackbox ICMP/SSH, ping a la cámara (job `blackbox-icmp-camara`, cada 10 s, excluido de `ProbeFallido`, para diagnosticar los cortes de WiFi), **Frigate** (`/api/metrics`), Prometheus, Alertmanager.
- Alertmanager → ntfy self-hosted, topic **`alertas`**, `?template=alertmanager` (plantilla nativa de ntfy). Usuario ntfy `alertmanager` write-only; token en Secret `alertmanager-ntfy` (montado como `credentials_file`). Antes usaba un topic público de ntfy.sh.
- Grafana secret cifrado con SOPS: `sops -d k8s-apps/monitoring-stack/grafana/secrets/05-grafana-secrets.yml | kubectl apply -f -` (llave age en `~/.sops/age-key.txt`, **no** en la ruta por defecto: requiere `export SOPS_AGE_KEY_FILE=~/.sops/age-key.txt` en `~/.zshrc`. Pública `age1rtc6c98…`, la de `.sops.yaml`. Es la única llave: si se pierde, los secrets cifrados no se recuperan → copia en el gestor de contraseñas).
- **Alertas** (`prometheus/09-prometheus-rules.yml`, 26 reglas en 5 grupos): nodos (caído, CPU, memoria, disco `/` y `/var/lib/rancher` + predicción 24h, temperatura Pi `cpu-thermal` 75/82 °C · x86 `x86_pkg_temp` 85/95 °C, PSI I/O y memoria, NTP, reinicio, enlace inestable, WAN en respaldo WiFi, WAN bajo 1 Gb/s), servicios (systemd caído/failed, probes blackbox), kubernetes (CrashLoop >3 reinicios/15m, pod no listo excl. Succeeded, nodo NotReady, PVC >85%), frigate (cámara sin video, frames saltados, inferencia lenta), monitoreo (target caído).
- **Dead man's switch:** regla `Watchdog` (`vector(1)`, siempre disparada) → Alertmanager la envía **solo** a Healthchecks.io cada 5 min (nunca a ntfy). Si deja de llegar (corte de luz, gateway (pc1) o rp2 caído, sin internet, Prometheus/Alertmanager rotos), Healthchecks avisa por canal externo. URL de ping (UUID = credencial) en Secret `alertmanager-healthchecks` (no en git), montado junto al token ntfy vía `projected`. **No silenciar ni borrar `Watchdog`.**
- Ruteo por severidad → prioridad ntfy: `critical` = 5 (repite c/1h), `warning` = 3 (c/4h), `info` = 2 (sin "resolved"). Inhibiciones: NodoSinRespuesta silencia el resto del nodo; TemperaturaCritica silencia TemperaturaAlta.
- Validar antes de aplicar: `promtool check rules` (en el pod de Prometheus) y `amtool check-config` (en el de Alertmanager). Tras aplicar, esperar sync del ConfigMap y `POST /-/reload` en ambos.
- Prueba de alerta: `kubectl exec -n monitoring deploy/alertmanager -- wget -qO- --header='Content-Type: application/json' --post-data='[{"labels":{"alertname":"Prueba","severity":"warning"}}]' http://localhost:9093/api/v2/alerts`
- `spec.clusterIP` es inmutable: para fijarla en un Service existente hay que borrarlo y recrearlo.
- Dashboards en carpeta "Homelab", montados juntos vía volumen `projected`: `Pods Monitor` (09), **`Frigate`** (10) y **`Nodos`** (11: hardware, PSI, servicios systemd, kernel/SO, red). Frigate y Nodos se **generan** con `grafana/dashboards/gen-*-dashboard.py` — editar el script y regenerar, no el YAML.
- node-exporter (systemd, no k8s) tiene `--collector.systemd` limitado a los units de `node_exporter_systemd_units` en `playbooks/node-exporter.yml`. Agregar un servicio a vigilar = agregarlo a esa lista. El job de Prometheus pone el label `node` (pc1-node/rp1-node/rp2-node/rp3-node).
- Scrape de Frigate descarta series `type="Other"` y las labels `cmdline`/`pid` (cambian en cada reinicio → alta cardinalidad).
- Prometheus recarga config con `wget -qO- --post-data='' http://localhost:9090/-/reload`, pero el ConfigMap tarda ~1 min en llegar al pod: esperar antes de recargar.

### ntfy
- `auth-default-access: deny-all`. Usuario `admin`, password en el Secret `ntfy-admin` (ns `ntfy`, no está en git): `kubectl get secret ntfy-admin -n ntfy -o jsonpath='{.data.password}' | base64 -d`
- `upstream-base-url: https://ntfy.sh` es necesario para push instantáneo en iOS (solo envía el ID del mensaje, no el contenido).
- Publicadores dentro del cluster: `http://ntfy.ntfy.svc.cluster.local/<topic>`.
- Topics: `camara` (Frigate), `alertas` (Alertmanager), `homelab` (pruebas). Usuarios: `admin` (todo), `frigate` y `alertmanager` (write-only en su topic), `krlosaren` (read-only en los 3 topics; el del iPhone).
- **iOS:** la app recibe solo el ID vía ntfy.sh y descarga el mensaje de este servidor con el usuario configurado **para esa URL exacta** (`https://ntfy.tailb0ca85.ts.net`). Usuario inexistente/sin permiso (401/403) o URL distinta (cambia el hash del topic upstream) → la notificación se descarta **en silencio**. Si se cambia `base-url`, hay que re-suscribir el iPhone.
- **Diagnóstico iOS sin banner** (nov 2026): (1) escuchar en vivo `https://ntfy.sh/<sha256("https://ntfy.tailb0ca85.ts.net/<topic>")>/json` y publicar → si llega un `poll_request`, el servidor está bien; (2) publicar directo a un topic aleatorio de ntfy.sh → si tampoco hay banner, el problema es la app: **reinstalar ntfy** (re-registra el token de push) y re-suscribir. Fue la causa real, además de la URL vieja y el usuario inexistente.

---

## CI/CD

`.github/workflows/test-app.yml` — build y push al registry local en cada push a `main` que modifica `apps/**`.

- Corre en self-hosted runner (`[self-hosted, homelab]`) — no instalado (era rp1, retirado)
- Security gate previo verifica que el actor sea el owner del repo (protección contra fork PRs maliciosos)
- Pushea a `registry.k8s.homelab.local` con tags: SHA completo, SHA corto, `latest`
- ⚠️ El registry **no está desplegado** actualmente → el workflow fallará hasta redesplegar `k8s-apps/registry/`
- Para agregar una nueva app: agregar detección en `detect-changes` y un nuevo job `build-<app>`

---

## Docker Stacks → k8s

| Stack | Estado |
|-------|--------|
| `stacks/observability/` | Manifiestos en `k8s-apps/monitoring-stack/` (no desplegado) |
| `stacks/n8n/` | Manifiestos en `k8s-apps/n8n/` (no desplegado) |
| `stacks/registry/` | Manifiestos en `k8s-apps/registry/` (no desplegado) |
| `stacks/pihole/` | En Docker, pendiente migrar |
| `stacks/router/` | Traefik Docker, coexiste con Traefik k3s |
| `stacks/storage-apps/` | PostgreSQL en Docker+systemd (ADR-013, fuera del cluster) |

---

## Ansible

Ansible corre desde Mac **por Tailscale** (dentro y fuera de casa): pc1 en `100.107.98.121` y rp1/rp2/rp3 con ProxyJump por esa misma IP. Todo sale de la variable `gateway_ssh_host` (`inventory/inventory.yml`). Sin Tailscale, desde "casona": `-e gateway_ssh_host=192.168.1.89` (WAN; SSH con rate limit → pocas conexiones seguidas).

**Playbooks del gateway adaptados a pc1** (3-dic-2026): `gateway.yml`, el play del server de `k3s.yml` y el del gateway de `firewall.yml` **reproducen exactamente** la configuración real de pc1 (verificado con `--check --diff`: 0 cambios). Variables en `inventory/group_vars/gateway.yml`. **Siempre `--check --diff` primero**: si muestra cambios que no esperabas, alguien tocó pc1 a mano → actualizar el template, no aplicar a ciegas.
- `gateway.yml`: roles `gateway_red` (netplan LAN + WAN + WiFi de respaldo, `05-wan.link`, sysctl, driver WiFi; **un cambio de netplan se aplica con reversión automática** y `rescue` que restaura de inmediato) y `dnsmasq` (con `validate: dnsmasq --test`). La WiFi solo se gestiona con `-e wifi_respaldo_psk=<64 hex>` (no está en git).
- `firewall.yml` (gateway): **sin `ufw reset`**; reglas declaradas una a una (no borra las que sobren) y `before.rules` como template. Handler `/usr/local/sbin/ufw-recargar`: `ufw reload` + una sola copia de cada regla nat.
- `k3s.yml` (server): `config.yaml` como template, versión fijada (`v1.34.6+k3s1`; no actualiza sola), sin `netfilter-persistent`. Agentes: leen token/versión de `groups['gateway'][0]` y solo escriben `config.yaml` al instalar.
- pc1 está en `gateway` **y** en `nodes`: los plays de workers que lo pisarían usan `hosts: nodes:!gateway` (firewall, agentes k3s, `dns-client.yml`, `local-storage.yml`).

| Playbook | Función | Target |
|----------|---------|--------|
| `gateway.yml` | Red del gateway (netplan, WiFi de respaldo, sysctl) + dnsmasq. WireGuard/NFS ya no (roles conservados) | gateway |
| `common.yml` | Timezone, NTP, paquetes base | all |
| `firewall.yml` | UFW + NAT rules en before.rules | all |
| `k3s.yml` | Instalar k3s server y agents | all |
| `docker.yml` | Instalar Docker | nodes |
| `local-storage.yml` | Montar SSD en /mnt/ssd | nodes |
| `dns-client.yml` | resolv.conf estático en workers (10.0.0.1) | nodes |
| `tailscale.yml` | VPN mesh, subnet router (`--tags routes`), Tailscale Services (`--tags serve`, lista `tailscale_services`) | gateway |
| `node-exporter.yml` | Prometheus metrics + collector systemd (`node_exporter_systemd_units`) | all |
| `registry.yml` | Registry privado + registries.yaml en nodos | gateway |
| `github-runner.yml` | Self-hosted CI/CD runner | gateway |
| `disable-iscsi.yml` | Enmascara iSCSI (resto de Longhorn); aborta si hay sesiones activas | all |
| `apparmor.yml` | Perfiles AppArmor para contenedores (`k8s-frigate`) | pc1-node |
| `update-nodes.yml` | apt upgrade | nodes |
| `reboot-nodes.yml` | Reinicio controlado | all |

**Obsoletos:** `setup-netboot-server.yml`, `prepare-node.yml`, `update-kernel.yml`, `install-basic-tools-nodes.yml`, `longhorn.yml`, `longhorn-storage.yml`

---

## Reglas de desarrollo

### Código y configuración
- Manifiestos k8s van en `k8s-apps/<nombre-app>/` con archivos numerados (`01-`, `02-`, etc.)
- Playbooks Ansible se prueban con `--check` antes de aplicar en producción (ojo: `command`/`shell` se saltan en `--check`; tareas de solo lectura llevan `check_mode: false`)
- Imágenes con versión fija (no `latest`), preferir releases con ≥2 semanas
- **Deployments con PVC `ReadWriteOnce` → `strategy: Recreate`**. Con `RollingUpdate` el pod nuevo arranca antes de que muera el viejo, ambos montan el mismo directorio (local-path, mismo nodo) y el nuevo choca con el lock (Prometheus: `lock DB directory: resource temporarily unavailable`; SQLite: database locked) → CrashLoop. Ya aplicado en prometheus, grafana, alertmanager, ntfy, frigate, go2rtc, frigate-notify.
- Secrets: o cifrados con **SOPS + age** (`.sops.yaml` cifra todo `*secret*.yml`; ej. grafana, n8n) o creados con `kubectl create secret` fuera de git. Nunca en texto plano.
- Todos los nodos usan usuario `admin` con UID 1000
- **Multi-arquitectura** (arm64 + amd64): imágenes multi-arch (`docker manifest inspect`) o `nodeSelector: kubernetes.io/arch`. En playbooks, la arquitectura sale de `ansible_facts['architecture']` (nunca `arm64` fijo)
- `ansible.cfg` tiene `INJECT_FACTS_AS_VARS = False` → usar `ansible_facts['hostname']`, no `ansible_hostname`
- Agregar un agent k3s: `--limit <nodo>` (el play del server tiene `netfilter-persistent save`); versión fijada a la del server; `k3s_flannel_iface` en inventario si tiene varias interfaces
- Commits en español

### Documentación
- Nuevas configuraciones se documentan en `docs/`
- Decisiones arquitectónicas → ADR en `docs/decisions/` (nunca borrar, solo marcar superseded)
- Guías de operación → `docs/guides/`
- Runbooks para procedimientos → `docs/runbooks/`
- Referencia rápida (IPs, URLs, comandos) → `docs/reference/`

### Cuando agregar un ADR
Siempre que se tome una decisión que afecte la arquitectura: cambio de tecnología, decisión de dónde correr un servicio, cambio en networking, storage, boot, etc.

---

## Troubleshooting rápido

### Pods en Pending — PVC no se bindea
```bash
kubectl describe pvc <nombre> -n <namespace>
# local-path usa WaitForFirstConsumer — el PVC queda Pending hasta que un Pod lo use, es normal
# Si el pod también está en Pending: kubectl describe pod <nombre> -n <namespace>
```

### k3s: pods no se comunican entre nodos
```bash
# Verificar que Flannel usa eth0 (no WAN)
kubectl get nodes -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{.metadata.annotations.flannel\.alpha\.coreos\.com/public-ip}{"\n"}{end}'
# Fix: flannel-iface: eth0 en /etc/rancher/k3s/config.yaml + restart k3s
```

### Nodos sin internet después de reboot del gateway
Causa probable: `netfilter-persistent` sobrescribió reglas UFW.
```bash
# Diagnóstico (debe mostrar src 10.0.0.0/24)
ssh admin@10.0.0.1 "sudo iptables -t nat -L POSTROUTING -n -v | grep enx"
# Fix temporal
ssh admin@10.0.0.1 "sudo iptables -t nat -A POSTROUTING -s 10.0.0.0/24 -o enxec1ac301530a -j MASQUERADE"
# Fix permanente
ansible-playbook playbooks/firewall.yml --limit gateway --tags nat
ssh admin@10.0.0.1 "sudo systemctl disable netfilter-persistent; sudo rm -f /etc/iptables/rules.v4"
```

### DNS no resuelve desde Mac via Tailscale
```bash
tailscale status | grep 100.107.98.121   # gateway (pc1)
dig @100.107.98.121 grafana.k8s.homelab.local  # probar directo
# Si timeout: dnsmasq no escucha en tailscale0 → ansible-playbook playbooks/gateway.yml
# Si IP cambió: actualizar /etc/resolver/homelab.local y /etc/resolver/k8s.homelab.local
```

### Prometheus no responde HTTP (acepta TCP pero cuelga)
Causa: goroutines acumuladas esperando timeouts al k8s API (`10.43.0.1:443`). Ocurre si el cluster arrancó con conectividad inestable.
```bash
kubectl rollout restart deployment/prometheus -n monitoring
# Si se repite frecuentemente: aumentar scrape_timeout en 02-prometheus-config.yml
```
El config tiene `scrape_timeout: 10s` para limitar el bloqueo. Sin este valor, el default es igual al `scrape_interval` (30s) y los goroutines se acumulan hasta saturar el runtime.

### LoadBalancer en pending
```bash
kubectl get pods -n metallb-system
ansible-playbook playbooks/metallb.yml
```

### Probe falla tras agregar auth a una app
`httpGet` a un endpoint autenticado devuelve 401 → readiness falla → rollout se cuelga. Usar `tcpSocket` o un endpoint de health sin auth.

### Nodo sin IP
Los nodos usan netplan (no DHCP). Verificar `/etc/netplan/01-network.yaml` y `sudo netplan apply`.

### SSH a nodos desde Mac
```bash
ssh admin@10.0.0.2                            # directo vía subnet router (preferido)
# Si falla: ¿el gateway anuncia la ruta? ssh admin@100.107.98.121 'tailscale debug prefs | grep -A2 AdvertiseRoutes'
#   → ansible-playbook playbooks/tailscale.yml --tags routes  (usa `tailscale set`, NO `tailscale up` que resetea flags)
ssh -J admin@100.107.98.121 admin@10.0.0.2   # fallback
ssh -J admin@192.168.1.89 admin@10.0.0.2     # via WAN (si IP conocida)
```

---

## Estructura del repositorio

```
aren-house/
├── CLAUDE.md
├── .github/workflows/         # CI/CD (build & push al registry local)
├── apps/
│   ├── casa/                  # PWA (React) + API (Go): cámara, focos, homelab (ADR-020)
│   └── test-app/              # Express app de prueba
├── certifications/            # Roadmap y materiales KCNA
├── homelab-ansible/
│   ├── inventory/inventory.yml
│   ├── playbooks/
│   └── roles/                 # dnsmasq, wireguard, nfs
├── k8s-apps/
│   ├── argocd/                # namespace + ingress (no desplegado)
│   ├── casa/                  # PWA casa (ns casa, imagen GHCR)
│   ├── falco/                 # Helm values (no desplegado)
│   ├── frigate/               # NVR + detección IA (desplegado, ns cameras, pc1-node)
│   ├── go2rtc/                # cámara Tapo C110 (desplegado, ns cameras)
│   ├── kite/
│   ├── longhorn/              # restos, obsoleto (ADR-016)
│   ├── metallb/               # IP pool config
│   ├── monitoring-stack/      # Prometheus, Grafana, Alertmanager, Blackbox (desplegado)
│   ├── n8n/                   # (no desplegado)
│   ├── ntfy/                  # desplegado
│   ├── registry/              # (no desplegado)
│   ├── storage-learning/
│   └── test-app/
├── stacks/                    # Docker Compose (migración en curso)
└── docs/
    ├── decisions/             # ADRs 001-021
    ├── concepts/
    ├── guides/                # firewall.md, k3s-guide.md, network-troubleshooting.md
    ├── reference/             # IPs, URLs, comandos
    └── runbooks/
```

---

## Pending

- [x] k3s cluster
- [x] MetalLB
- [x] CI/CD con GitHub Actions (self-hosted runner) — roto: falta el registry y el runner no está instalado
- [x] ntfy (via tailscale serve)
- [x] go2rtc para cámara Tapo C110 (via tailscale serve)
- [x] Limpieza de restos de Longhorn (StorageClasses, PV, CSIDriver)
- [x] ADR-017: servicios sensibles via `tailscale serve` en vez de Ingress
- [x] Monitoring (Prometheus, Grafana, Alertmanager → ntfy, Blackbox, KSM, scrape Frigate)
- [ ] Redesplegar n8n, registry (revisar exposición de Ingress)
- [ ] Migrar Secrets creados a mano (camera-credentials, ntfy-admin, frigate-notify-ntfy, alertmanager-ntfy, alertmanager-healthchecks) a SOPS
- [x] Dashboard Grafana para Frigate
- [x] Panel "CPU Usado por Pod" completado
- [x] Dashboard Nodos + collector systemd en node-exporter
- [x] iSCSI desactivado y enmascarado en los 3 nodos
- [x] rp1 de vuelta como worker `rp1-node` (10.0.0.6): SSD limpiado (sin Tailscale/k3s server/dnsmasq/Docker), cloud-init sin red ni hostname
- [ ] Migrar o descartar PostgreSQL/Traefik de Docker que vivían en rp1 (n8n apunta a 10.0.0.1:5432)
- [x] Adaptar `gateway.yml`, `k3s.yml` (server) y `firewall.yml` (gateway) a pc1 y quitar el seguro (ADR-021)
- [ ] Batería RTC para las Pi + protector de sobretensiones en módem y rack
- [ ] Adaptador USB-Ethernet de repuesto o NIC PCIe de 2 puertos en pc1
- [ ] Borrar `/var/lib/rancher/migracion-rp1/` en pc1 cuando ya no haga falta (tiene token de k3s y estado de Tailscale)
- [ ] Reinstalar GitHub Actions runner (`playbooks/github-runner.yml`) + registry para que el CI/CD vuelva a funcionar
- [x] Alertas Prometheus (22 reglas) → ntfy `alertas` con prioridad por severidad
- [x] Dead man's switch: Watchdog → Healthchecks.io
- [ ] Actualizar node_exporter (1.7.0 en el playbook)
- [ ] Falco (completar `sockets:` en values) + falcosidekick → ntfy
- [x] Frigate (detección por CPU, grabación solo eventos)
- [x] Alertas de Frigate → ntfy (Mosquitto + frigate-notify, topic `camara`)
- [ ] Evaluar acelerador (Hailo-8L AI Kit / Coral) si se agregan cámaras
- [x] pc1-node (x86, ADR-018): worker k3s, monitoreo y alertas
- [x] Frigate movido a pc1-node con OpenVINO CPU (ADR-019)
- [ ] Borrar PVC `frigate-data` (rp2) tras unos días de validación de Frigate en pc1-node
- [ ] Activar VAAPI en Frigate si se detecta sobre el stream principal o se agregan cámaras
- [x] Quitar `netfilter-persistent save` del play del server en `k3s.yml` (contradice la regla de UFW)
- [ ] Router/AP en modo bridge (Archer C6 o Mercusys MR30G) para red IoT en 10.0.0.x → bloquear internet a la cámara con UFW
- [ ] Loki (logs centralizados)
- [ ] Cert-Manager (TLS)
- [ ] Migrar Pi-hole al cluster
- [ ] Split DNS en Tailscale Admin (eliminar /etc/resolver/ manual)
- [x] IP estática WAN para el gateway (192.168.1.89 en pc1)

---

## Historial de decisiones clave

| ADR | Decisión |
|-----|----------|
| 001 | Tailscale sobre WireGuard (CGNAT del ISP) |
| 007 | Docker storage local (overlay2) sobre NFS (vfs) |
| 011 | MetalLB para LoadBalancer real sobre NodePort |
| 012 | k3s sobre k8s completo (ARM, menor consumo) |
| 013 | PostgreSQL fuera del cluster (Docker+systemd) |
| 014 | Boot desde SSD local sobre netboot PXE/NFS |
| 015 | IPs estáticas via netplan sobre DHCP en nodos |
| 016 | local-path sobre Longhorn (iSCSI causaba bloqueos de kernel en rp3) |
| 017 | `tailscale serve` en vez de Ingress para servicios sensibles (cámara, ntfy) |
| 018 | Primer nodo x86_64 (pc1-node) en el cluster arm64 |
| 019 | Frigate en pc1-node con detector OpenVINO (CPU) |
| 020 | PWA propia `casa` (Go + React) en vez de Home Assistant |
| 021 | pc1-node asume gateway + control plane; rp1 retirado (eth0 dañado) |
