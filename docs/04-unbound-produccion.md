# 04 - Unbound Producción

## Descripción

Unbound fue implementado como resolver upstream principal de la plataforma DNS de producción.

Su función es recibir consultas provenientes de AdGuard Home y resolverlas utilizando resolvers externos mediante DNS-over-TLS (DoT), manteniendo validación DNSSEC y caché local.

Durante la Fase 1 se validó que Unbound permaneciera estable bajo carga real y procesando consultas de clientes del ISP.

---

## Estado del Servicio

Verificación:

```bash
sudo systemctl status unbound
```

Resultado esperado:

```text
active (running)
```

Estado observado:

```text
Active: active (running)
since Tue May 26
```

---

## Verificación de Escucha

Comando:

```bash
sudo ss -tulpn | grep unbound
```

Permite verificar los puertos donde escucha el servicio.

---

## Componentes Activos

Durante la validación se observaron los siguientes módulos:

```text
validator
iterator
```

Lo que confirma:

- DNSSEC Validation
- Resolución DNS
- Caché DNS

---

## Configuración Principal

Archivo:

```bash
/etc/unbound/unbound.conf
```

Características implementadas:

```text
DNS-over-TLS
DNSSEC
Caching
Forwarding
Validator
Iterator
```

---

## Validación Operativa

Consulta DNS:

```bash
dig google.com @127.0.0.1 -p 5335
```

Pruebas adicionales:

```bash
dig youtube.com @127.0.0.1 -p 5335
dig netflix.com @127.0.0.1 -p 5335
dig facebook.com @127.0.0.1 -p 5335
dig instagram.com @127.0.0.1 -p 5335
```

---

## Resultados Observados

Durante las pruebas:

```text
0 ms
1 ms
```

En algunos dominios específicos:

```text
154 ms
```

sin afectar la operación general.

---

## Comparación con Unbound LAB

Producción:

```text
0 ms
1 ms
```

LAB Recursivo:

```text
70 ms
90 ms
850 ms
1280 ms
```

para consultas iniciales sin caché.

Conclusión:

El resolver de producción presentó mejor rendimiento durante la Fase 1.

---

## Integración con AdGuard Home

Flujo:

Cliente

↓

MikroTik

↓

AdGuard Home

↓

Unbound Producción

↓

Resolvers externos

↓

Internet

---

## Estado Final

Unbound Producción quedó operativo, estable y funcionando como resolver upstream principal de la infraestructura DNS del ISP.
