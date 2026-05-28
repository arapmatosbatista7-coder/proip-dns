# 05 - MikroTik DNS Redirect

## Descripción

Con el objetivo de centralizar las consultas DNS de los clientes del ISP, se implementó un mecanismo de redirección DNS forzada utilizando reglas NAT en MikroTik.

Esta configuración permite que los clientes continúen utilizando cualquier DNS configurado manualmente en sus dispositivos, mientras que las consultas son interceptadas y enviadas al servidor DNS interno de PROIP.

---

## Objetivo

Garantizar que todas las consultas DNS de los clientes sean procesadas por la infraestructura DNS del ISP.

Beneficios:

- Visibilidad de consultas DNS.
- Estadísticas centralizadas.
- Monitoreo DNS.
- Control de tráfico DNS.
- Posibilidad de aplicar filtrado DNS.
- Registro de actividad DNS.

---

## Topología

Cliente

↓

DNS configurado por el cliente
(8.8.8.8 / 1.1.1.1 / otros)

↓

MikroTik Producción

↓

Reglas NAT DNS Redirect

↓

Servidor DNS PROIP

↓

AdGuard Home

↓

Unbound

↓

Internet

---

## Regla NAT UDP

```routeros
/ip firewall nat
add chain=dstnat protocol=udp dst-port=53 \
action=dst-nat to-addresses=IP_SERVIDOR_DNS to-ports=53 \
comment="DNS TO ADGUARD"
```

---

## Regla NAT TCP

```routeros
/ip firewall nat
add chain=dstnat protocol=tcp dst-port=53 \
action=dst-nat to-addresses=IP_SERVIDOR_DNS to-ports=53 \
comment="DNS TO ADGUARD TCP"
```

---

## Exclusión del Servidor DNS

Durante las pruebas se detectó que el servidor DNS podía quedar atrapado por las mismas reglas de redirección.

Para evitar bucles DNS se implementó una lista de exclusión.

Ejemplo:

```routeros
/ip firewall address-list
add list=DNS-BYPASS address=IP_SERVIDOR_DNS
```

Posteriormente las reglas NAT fueron ajustadas para excluir esta lista.

Resultado:

- El servidor resuelve normalmente.
- Los clientes son redirigidos.
- No existen bucles DNS.

---

## Validación

Verificación de consultas DNS:

```bash
dig google.com @192.168.120.254
```

Prueba desde clientes:

```cmd
nslookup google.com
```

Resultado esperado:

```text
Respuesta DNS correcta.
```

---

## Identificación de Clientes

Inicialmente AdGuard mostraba únicamente la IP del router.

Posteriormente se realizaron ajustes para permitir visualizar las IP reales de los clientes.

Resultado:

- Identificación individual de clientes.
- Estadísticas por dispositivo.
- Historial de consultas.
- Auditoría DNS.

---

## Comportamiento Observado

Clientes con DNS configurados manualmente:

```text
8.8.8.8
1.1.1.1
9.9.9.9
```

continuaron siendo procesados por la infraestructura DNS interna gracias al DNS Redirect.

---

## Estado Final

El sistema de redirección DNS quedó operativo y funcionando en producción.

Las consultas DNS de los clientes son interceptadas por MikroTik y procesadas por la plataforma DNS de PROIP.
