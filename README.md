# HomeLab Modbus Exporter <img src="docs/logos/modbus.svg" alt="Modbus" width="80" align="right">

Prometheus exporter para dispositivos Modbus TCP. Este repositorio contiene la configuración del exporter usada con el inversor Ingeteam.

## Contenido

- `modbus.yml`: módulo con registros, tipos y nombres de métricas.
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

## Arquitectura y relaciones

![Diagrama de arquitectura y relaciones del HomeLab](docs/architecture.svg)
