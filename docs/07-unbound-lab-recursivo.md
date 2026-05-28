# 07 - Unbound LAB Recursivo

## Descripción

Con el objetivo de evaluar una futura migración hacia resolución DNS completamente local, se construyó un laboratorio independiente basado en Unbound ejecutándose dentro de Docker.

Este laboratorio fue desplegado de forma aislada para evitar cualquier impacto sobre la plataforma DNS de producción.

---

## Objetivo

Validar:

- Recursión DNS real.
- Funcionamiento de Root Hints.
- Validación DNSSEC.
- Caché DNS.
- Comportamiento de consultas sin utilizar Cloudflare, Google o Quad9 como forwarders.

---

## Contenedor Docker

Verificación:

```bash
sudo docker ps | grep unbound-lab
```

Resultado esperado:

```text
unbound-lab
Up (healthy)
```

---

## Puerto Utilizado

```text
5535 TCP
5535 UDP
```

Consultas de prueba:

```bash
dig google.com @127.0.0.1 -p 5535
```

---

## Configuración Principal

Archivo:

```bash
~/dns-lab/unbound/unbound.conf
```

Componentes principales:

```text
validator
iterator
root-hints
trust-anchor
cache
```

---

## Root Hints

Configuración:

```conf
root-hints: "/opt/unbound/etc/unbound/root.hints"
```

Objetivo:

Permitir que Unbound consulte directamente los servidores raíz de Internet.

---

## DNSSEC

Configuración:

```conf
module-config: "validator iterator"

trust-anchor-file: "/opt/unbound/etc/unbound/root.key"
```

Objetivo:

Validar firmas DNSSEC y rechazar respuestas inválidas.

---

## Validación DNSSEC

Prueba realizada:

```bash
dig dnssec-failed.org @127.0.0.1 -p 5535
```

Resultado:

```text
status: SERVFAIL
```

Interpretación:

DNSSEC funcionando correctamente.

---

## Validación de Caché

Prueba:

```bash
for i in {1..10}; do
dig google.com @127.0.0.1 -p 5535 | grep "Query time"
done
```

Resultado observado:

```text
594 ms
1 ms
0 ms
0 ms
1 ms
```

Interpretación:

- Primera consulta ejecuta recursión.
- Consultas posteriores son atendidas desde caché.

---

## Comparación con Producción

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

en consultas iniciales sin caché.

---

## Dominios Probados

```text
google.com
youtube.com
facebook.com
instagram.com
netflix.com
tiktok.com
whatsapp.net
```

---

## Hallazgos

Se confirmó que:

- La recursión DNS funciona correctamente.
- DNSSEC valida correctamente.
- El caché reduce drásticamente los tiempos de respuesta.
- Algunas consultas iniciales pueden ser significativamente más lentas que el resolver de producción.

---

## Estado Final

El laboratorio quedó operativo y disponible para futuras pruebas de:

- Alta disponibilidad DNS.
- DNSSEC avanzado.
- DNS-over-TLS.
- DNS-over-HTTPS.
- Migración parcial hacia recursión local.
