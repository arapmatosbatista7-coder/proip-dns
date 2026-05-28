# PROIP DNS Infrastructure

Infraestructura DNS de producción para ISP PROIP.

## Estado del Proyecto

Fase 1 completada.

La plataforma DNS quedó operativa en producción utilizando:

- Ubuntu Server
- AdGuard Home
- Unbound
- MikroTik DNS Redirect
- Docker
- Prometheus
- Grafana
- Blackbox Exporter
- Node Exporter
- cAdvisor
- Portainer

## Documentación

### Fase 1

- 01-resumen-proyecto.md
- 02-arquitectura-produccion.md

### Fase 2 (Pendiente)

- 03-adguardhome-produccion.md
- 04-unbound-produccion.md
- 05-mikrotik-dns-redirect.md
- 06-monitoreo-alertas.md
- 07-unbound-lab-recursivo.md
- 08-cierre-fase1.md

## Estado Actual

Producción operativa.

Las consultas DNS de clientes son procesadas por AdGuard Home y monitoreadas desde Grafana y Prometheus.

Laboratorio DNS independiente disponible para pruebas de recursión y DNSSEC.
