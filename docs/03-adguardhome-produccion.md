# 03 - AdGuard Home Producción

## Descripción

AdGuard Home fue implementado como el frontend DNS principal de la infraestructura DNS de PROIP.

Su función es recibir las consultas DNS provenientes de los clientes, registrar estadísticas, aplicar filtros DNS, generar métricas y reenviar las consultas a los resolvers upstream configurados.

Durante la Fase 1 del proyecto, AdGuard Home fue integrado con MikroTik mediante redirección DNS forzada, permitiendo que los clientes utilizaran la plataforma DNS del ISP independientemente del DNS configurado en sus dispositivos.

---

## Contenedor Docker

Verificación:

```bash
sudo docker ps | grep adguardhome
```

Estado esperado:

```text
Up
```

---

## Puertos Utilizados

### DNS

```text
53 TCP
53 UDP
```

### Administración Web

```text
3000 TCP
```

Acceso:

```text
http://IP-SERVIDOR:3000
```

---

## Funciones Implementadas

- Resolución DNS para clientes.
- Registro de consultas DNS.
- Estadísticas DNS.
- Identificación de clientes.
- Reenvío hacia Unbound.
- Integración con Grafana y Prometheus.
- Visualización de actividad DNS en tiempo real.

---

## Validación de Consultas

Prueba local:

```bash
dig google.com @127.0.0.1
```

Prueba desde red:

```bash
dig google.com @192.168.120.254
```

Resultado esperado:

```text
status: NOERROR
```

---

## Query Log

El Query Log permitió verificar:

- IP del cliente.
- Dominio consultado.
- Tipo de registro.
- Tiempo de procesamiento.
- Estado de la consulta.

Ejemplos observados:

```text
google.com
facebook.com
netflix.com
youtube.com
android.googleapis.com
```

---

## Rendimiento Observado

Durante las pruebas en producción se observaron tiempos de procesamiento como:

```text
0.05 ms
0.07 ms
0.09 ms
0.10 ms
0.22 ms
```

Estos tiempos indican procesamiento DNS local extremadamente rápido.

---

## Integración con MikroTik

Las consultas DNS generadas por los clientes fueron redirigidas desde MikroTik hacia AdGuard Home mediante reglas NAT.

Resultado:

- Los clientes podían mantener configuraciones DNS externas.
- Las consultas eran procesadas por la plataforma DNS interna.
- Se obtuvo visibilidad completa del tráfico DNS.

---

## Estado Final

AdGuard Home quedó operativo en producción procesando consultas DNS reales provenientes de clientes del ISP.
