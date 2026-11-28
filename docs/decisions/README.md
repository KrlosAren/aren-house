# Architecture Decision Records (ADRs)

Documentación de decisiones técnicas importantes del homelab.

## ¿Qué es un ADR?

Un ADR es un documento corto que captura una decisión arquitectónica importante junto con su contexto y consecuencias. Útil para recordar el "por qué" detrás de cada decisión.

## Formato

Cada ADR sigue esta estructura:

```markdown
# [Número]. [Título]

**Fecha:** YYYY-MM-DD
**Estado:** Propuesto | Aceptado | Deprecado | Reemplazado

## Contexto
¿Qué problema estamos tratando de resolver?

## Decisión
¿Qué decidimos hacer?

## Consecuencias
¿Qué implica esta decisión? (positivo y negativo)
```

## Índice

| # | Decisión | Estado | Fecha |
|---|----------|--------|-------|
| 001 | [WireGuard sobre OpenVPN](001-wireguard-over-openvpn.md) | Aceptado | 2025-12-06 |
| 002 | [Segmentación de red con Raspberry Pi](002-network-segmentation.md) | Aceptado | 2025-12-06 |
| 003 | [dnsmasq como DHCP, DNS y TFTP](003-dnsmasq-dhcp-dns-tftp.md) | Aceptado | 2025-12-06 |
| 004 | [IP Forwarding y NAT](004-ip-forwarding-nat.md) | Aceptado | 2025-12-06 |
| 005 | [UFW como Firewall](005-ufw-firewall.md) | Aceptado | 2025-12-06 |
| 006 | [Netboot vs Boot Local](006-netboot-vs-local.md) | Aceptado | 2025-12-15 |
| 007 | [Docker Storage: overlay2 en disco local](007-docker-storage-overlay.md) | Aceptado | 2025-12-15 |
| 008 | [Tailscale vs WireGuard (CGNAT)](008-tailscale-cgnat.md) | Aceptado | 2025-12-15 |
| 009 | [Workaround para CGNAT](009-cgnat-workaround.md) | Aceptado | 2025-12-15 |
| 010 | [K3s Storage en Discos Locales](010-k3s-storage-on-nfs.md) | Aceptado | 2026-01-23 |
| 011 | [MetalLB para LoadBalancer](011-metallb.md) | Aceptado | 2026-01-31 |
| 012 | [K3s sobre Kubernetes Vanilla](012-k3s-over-k8s.md) | Aceptado | 2026-01-23 |
| 017 | [tailscale serve en vez de Ingress para servicios sensibles](017-tailscale-serve-para-servicios-sensibles.md) | Aceptado | 2026-11-21 |
| 018 | [Primer nodo x86_64 (pc1-node) en el cluster arm64](018-nodo-x86-pc1.md) | Aceptado | 2026-11-22 |
| 019 | [Frigate en pc1-node con detector OpenVINO](019-frigate-en-pc1-openvino.md) | Aceptado | 2026-11-23 |
| 020 | [PWA propia casa en vez de Home Assistant](020-pwa-casa-sobre-home-assistant.md) | Aceptado | 2026-11-26 |
| 021 | [pc1 asume gateway y control plane (rp1 retirado)](021-pc1-gateway-y-control-plane.md) | Aceptado | 2026-11-28 |
