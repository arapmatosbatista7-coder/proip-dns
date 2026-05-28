# 08 - Cierre Fase 1

## Resumen Ejecutivo

La Fase 1 del proyecto PROIP DNS Infrastructure finalizó con la puesta en producción de una plataforma DNS centralizada para el ISP PROIP.

La solución fue desplegada sobre Ubuntu Server utilizando Docker y herramientas de monitoreo modernas, permitiendo administrar, supervisar y registrar consultas DNS provenientes de clientes reales.

---

## Objetivos Cumplidos

### Infraestructura

- Ubuntu Server instalado y operativo.
- Docker instalado y operativo.
- Portainer implementado.
- Gestión centralizada de contenedores.

### DNS Producción

- AdGuard Home implementado.
- Unbound Producción implementado.
- Resolución DNS operativa.
- Caché DNS operativa.
- DNS Redirect implementado desde MikroTik.

### Monitoreo

- Prometheus operativo.
- Grafana operativo.
- Node Exporter operativo.
- cAdvisor operativo.
- Blackbox Exporter operativo.

### Laboratorio

- Unbound LAB desplegado.
- Recursión DNS real validada.
- Root Hints funcionales.
- DNSSEC funcional.
- Caché DNS funcional.

---

## Resultados Obtenidos

### Producción

Se logró centralizar las consultas DNS de los clientes del ISP mediante redirección DNS desde MikroTik.

Resultado:

```text
Cliente
↓
MikroTik
↓
AdGuard Home
↓
Unbound
↓
Internet
```

---

### Visibilidad DNS

La plataforma permite visualizar:

- IP real del cliente.
- Dominio consultado.
- Tiempo de resolución.
- Historial DNS.
- Estadísticas DNS.

---

### Rendimiento

Durante las validaciones se observaron consultas DNS procesadas en:

```text
0.05 ms
0.07 ms
0.09 ms
0.10 ms
0.22 ms
```

Lo que confirma un procesamiento DNS extremadamente rápido dentro de la infraestructura.

---

## Validaciones Realizadas

### DNS Producción

```bash
dig google.com @127.0.0.1
```

Resultado:

```text
NOERROR
```

---

### DNSSEC

```bash
dig dnssec-failed.org @127.0.0.1 -p 5535
```

Resultado:

```text
SERVFAIL
```

Confirmando validación DNSSEC funcional.

---

### Caché DNS

Se verificó que las consultas posteriores fueran atendidas desde caché reduciendo significativamente el tiempo de respuesta.

---

## Estado Final de los Servicios

### Producción

```text
AdGuard Home
Unbound Producción
Grafana
Prometheus
Node Exporter
Blackbox Exporter
cAdvisor
Portainer
```

Estado:

```text
Operativos
```

---

### Laboratorio

```text
Unbound LAB
PowerDNS Recursor
```

Estado:

```text
Operativos para pruebas
```

---

## Lecciones Aprendidas

Durante la Fase 1 se validó:

- Implementación DNS en entorno ISP.
- Integración MikroTik + AdGuard.
- Monitoreo DNS.
- Recursión DNS.
- DNSSEC.
- Docker aplicado a infraestructura.
- Observabilidad mediante Grafana.

---

## Próximas Fases

### Fase 2

- Alta Disponibilidad DNS (HA).
- DNS-over-HTTPS (DoH).
- DNS-over-TLS (DoT).
- Dashboard DNS avanzado.
- Métricas específicas de Unbound.
- Failover DNS.

### Fase 3

- Integración BGP.
- Segmentación mediante VLAN.
- Balanceo DNS.
- DNS Anycast.
- Automatización avanzada.

---

## Conclusión

La Fase 1 concluyó exitosamente con una plataforma DNS funcional, monitoreada y preparada para crecimiento futuro.

La infraestructura quedó operativa para soportar servicios DNS centralizados dentro de la red del ISP PROIP y servir como base para futuras mejoras orientadas a escalabilidad, redundancia y alta disponibilidad.
