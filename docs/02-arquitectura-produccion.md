# 02 - Arquitectura de Producción

## Flujo DNS en Producción

```text
Cliente ISP
    ↓
MikroTik Producción
    ↓
Reglas NAT DNS Redirect
    ↓
AdGuard Home
    ↓
Unbound Producción
    ↓
Resolvers externos mediante DNS-over-TLS
    ↓
Internet
