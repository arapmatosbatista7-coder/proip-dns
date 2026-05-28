# 01 - Resumen del Proyecto

## Objetivo

Implementar una plataforma DNS centralizada para la red del ISP PROIP, capaz de recibir consultas DNS de clientes reales, aplicar redirección DNS desde MikroTik, monitorear el estado del servicio y mantener un laboratorio separado para pruebas de recursión DNS.

## Alcance de la Fase 1

Durante esta fase se implementó:

- Servidor Ubuntu Server como plataforma DNS.
- AdGuard Home como frontend DNS de producción.
- Unbound como resolver upstream de producción.
- Redirección DNS forzada desde MikroTik.
- Bypass para evitar que el servidor DNS se redirija a sí mismo.
- Monitoreo con Prometheus y Grafana.
- Alertas por Telegram.
- Watchdog local para autorecuperación.
- Laboratorio Unbound recursivo con DNSSEC.
- Validación de tiempos de consulta DNS.
- Documentación de estado final de producción.

## Estado Final

La plataforma quedó operativa en producción y procesando consultas DNS reales de clientes del ISP.

## Capacidad Estimada

La solución fue preparada como primera fase para una operación ISP con aproximadamente 4000 clientes.

## Resultado Principal

Los clientes pueden tener configurados DNS externos como 8.8.8.8 o 1.1.1.1, pero MikroTik redirige las consultas DNS hacia el servidor DNS interno de PROIP.
