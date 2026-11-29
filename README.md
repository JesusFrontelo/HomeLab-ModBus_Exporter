# HomeLab Modbus Exporter <img src="docs/logos/png/Modbus.svg" alt="Modbus" width="180" align="right">

Prometheus exporter para dispositivos Modbus TCP. Este repositorio contiene la configuración del exporter usada con el inversor Ingeteam.


## Arquitectura y relaciones

```mermaid
flowchart LR
  subgraph Sources[Fuentes de datos]
    INV[Inversor Ingeteam]
    HOST[Host Linux]
  end
  subgraph Collection[Recolección]
    MODBUS[modbus_exporter :9602]
    NODE[node_exporter :9100]
  end
  subgraph Monitoring[Observabilidad]
    PROM[Prometheus]
    GRAF[Grafana]
    ALERT[Alertmanager]
  end
  subgraph Notifications[Notificaciones]
    POSTFIX[Postfix relay :25]
    GMAIL[Gmail SMTP TLS :587]
  end
  INV -->|Modbus TCP 502| MODBUS
  HOST -->|Métricas del host| NODE
  MODBUS -->|/modbus| PROM
  NODE -->|/metrics| PROM
  PROM -->|PromQL| GRAF
  PROM -->|Alertas firing/resolved| ALERT
  ALERT -->|SMTP localhost:25| POSTFIX
  POSTFIX -->|SMTP TLS 587| GMAIL
```

![Diagrama de arquitectura y relaciones del HomeLab](docs/architecture.svg)

## Contenido

- `modbus.yml`: módulo con registros, tipos y nombres de métricas.
- `modbus_exporter`: binario Linux ARM64/AArch64, versión 0.4.1, incluido para conservar esta versión del exporter.
- `systemd/modbus_exporter.service`: unidad systemd.

## Configuración

El exporter escucha en:

```text
127.0.0.1:9602
```

El dispositivo Modbus configurado es:

```text
10.48.1.173:502
Unit ID: 1
```

La configuración activa debe instalarse en:

```text
/opt/modbus_exporter/modbus.yml
```

## Binario e instalación

El repositorio conserva el binario 0.4.1 para no depender de que futuras versiones o descargas del proyecto sigan disponibles. Está compilado para Linux ARM64/AArch64; no es compatible con sistemas x86_64.

Desde la raíz del repositorio, instala el binario y la configuración:

```bash
sudo install -d -o root -g root -m 0755 /opt/modbus_exporter
sudo install -o root -g root -m 0755 modbus_exporter /opt/modbus_exporter/modbus_exporter
sudo install -o root -g root -m 0644 modbus.yml /opt/modbus_exporter/modbus.yml
```

## Servicio

```bash
sudo cp systemd/modbus_exporter.service /etc/systemd/system/modbus_exporter.service
sudo systemctl daemon-reload
sudo systemctl enable --now modbus_exporter
sudo systemctl status modbus_exporter --no-pager
```

## Consulta manual

```bash
curl --max-time 30 \
  'http://127.0.0.1:9602/modbus?module=start&sub_target=1&target=10.48.1.173:502'
```

Endpoint interno de Go del proceso:

```bash
curl http://127.0.0.1:9602/metrics
```

## Operación

Las métricas mantienen nombres `modbus_*` para conservar compatibilidad con las consultas y dashboards existentes.

Los registros están derivados del bloque de 81 registros leído previamente por Node-RED. No cambiar direcciones o tipos sin validar la respuesta real del dispositivo.

## Consideraciones

- `scrape_interval` y `scrape_timeout` deben permitir que una consulta complete sin solapamientos.
- Evitar Node-RED y modbus_exporter consultando simultáneamente el mismo puerto si el inversor limita conexiones.
- Prometheus consulta el exporter local y no el inversor directamente.

