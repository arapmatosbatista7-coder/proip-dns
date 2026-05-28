# 06 - Monitoreo y Alertas

## Descripción

Se implementó una plataforma de monitoreo para supervisar el estado del servidor DNS, servicios Docker y disponibilidad de los componentes críticos de la infraestructura.

El objetivo fue disponer de visibilidad en tiempo real sobre el comportamiento del sistema y detectar fallos antes de que impactaran a los clientes.

---

## Componentes Implementados

### Prometheus

Función:

- Recolección de métricas.
- Almacenamiento de series temporales.
- Fuente principal de datos para Grafana.

Verificación:

```bash
sudo docker ps | grep prometheus
```

Acceso:

```text
http://IP_SERVIDOR:9090
```

---

### Grafana

Función:

- Visualización de métricas.
- Dashboards operativos.
- Supervisión de infraestructura.

Verificación:

```bash
sudo docker ps | grep grafana
```

Acceso:

```text
http://IP_SERVIDOR:3001
```

---

### Node Exporter

Función:

- Métricas del sistema operativo.
- CPU.
- RAM.
- Disco.
- Interfaces de red.

Verificación:

```bash
sudo docker ps | grep node-exporter
```

Puerto:

```text
9100
```

---

### cAdvisor

Función:

- Monitoreo de contenedores Docker.
- CPU por contenedor.
- Memoria por contenedor.
- Consumo de red.

Verificación:

```bash
sudo docker ps | grep cadvisor
```

Puerto:

```text
8080
```

---

### Blackbox Exporter

Función:

- Monitoreo activo de servicios.
- Verificación DNS.
- Verificación HTTP.
- Disponibilidad de aplicaciones.

Verificación:

```bash
sudo docker ps | grep blackbox
```

Puerto:

```text
9115
```

---

## Servicios Monitoreados

### Producción

```text
AdGuard Home
Unbound Producción
Prometheus
Grafana
Docker
Servidor Ubuntu
```

### Laboratorio

```text
Unbound LAB
PowerDNS Recursor
```

---

## Dashboard DNS

Se construyó un dashboard centralizado para supervisar:

- Estado DNS.
- Latencia DNS.
- Estado de servicios.
- Consumo de recursos.
- Disponibilidad de contenedores.

---

## Métricas Observadas

Durante la fase de validación se observaron consultas DNS procesadas en:

```text
0.05 ms
0.07 ms
0.09 ms
0.10 ms
0.22 ms
```

Estas métricas fueron registradas desde AdGuard Home.

---

## Alertas

La plataforma fue preparada para emitir alertas cuando:

- Un servicio deja de responder.
- Un contenedor se detiene.
- Un servicio DNS deja de resolver.
- Un endpoint monitoreado deja de estar disponible.

---

## Estado Final

La plataforma de monitoreo quedó operativa y supervisando los servicios principales de la infraestructura DNS de producción.
