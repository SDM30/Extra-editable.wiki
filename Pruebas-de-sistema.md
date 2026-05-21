# Pruebas de Sistema — Componentes implementados

Documentación de los componentes de prueba correspondientes al
[Plan de Pruebas v3.0](../PLAN_PRUEBAS_SISTEMA.md).

---

## 2. ASR-001 / NF-001: Health polling (capa API)

**Componente:** `availability-test/health_poll.py`

**Métrica:** Tasa de éxito de health checks sobre ventana de 2-6 horas. Objetivo ≥90%.

### 2.1 Arquitectura

```
                         health_poll.py
                              │
                    cada N segundos
                    ┌───────┴───────┐
                    ▼               ▼
            ┌─────────────┐ ┌─────────────┐
            │ Collab LB   │ │  LSP LB     │
            │ :8083/health│ │ :8085/health│
            └──────┬──────┘ └──────┬──────┘
                   │               │
              proxy_pass      proxy_pass
                   │               │
                   ▼               ▼
         ┌──────────────┐ ┌──────────────┐
         │health_sidecar│ │health_sidecar│
         │    :9091      │ │    :9090      │
         │poll :1234-1236│ │lee Redis      │
         └──────────────┘ └──────────────┘
```

### 2.2 Servicios monitoreados

| # | Endpoint | Método | Dev | Prod |
|---|----------|--------|-----|------|
| 1 | Collab LB `/health` | GET | `localhost:8083` | `10.43.98.3:8083` |
| 2 | LSP LB `/health` | GET | `localhost:8085` | `10.43.99.20:8085` |

### 2.3 Configuración (`.env`)

```bash
MODE=dev
HEALTH_COLLAB_LB=http://localhost:8083/health
HEALTH_LSP_LB=http://localhost:8085/health
POLL_DURATION=14400
POLL_INTERVAL=30
OUTPUT_DIR=results/
AVAILABILITY_THRESHOLD=90.0
```

Para producción:

```bash
MODE=prod
HEALTH_COLLAB_LB=http://10.43.98.3:8083/health
HEALTH_LSP_LB=http://10.43.99.20:8085/health
```

### 2.4 Uso

#### Instalación y dependencias

```bash
cd availability-test/
pip install -r requirements.txt
```

Los paquetes requeridos son `python-dotenv` (carga de `.env`) y `requests` (HTTP).

#### Parámetros CLI

| Flag | Tipo | Default | Descripción |
|------|------|---------|-------------|
| `--duration` | float | `14400` | Duración total del sondeo en segundos (4h = 14400, 6h = 21600) |
| `--interval` | float | `30` | Segundos entre cada ronda de sondeos |
| `--mode` | `dev`|`prod` | `dev` | Modo de operación: `dev` usa localhost, `prod` usa IPs de VMs |
| `--threshold` | float | `90.0` | Porcentaje mínimo de disponibilidad para considerar aprueba |
| `--output-dir` | str | `results` | Directorio donde se guarda el reporte JSON |
| `--timeout` | float | `5` | Timeout HTTP por request en segundos |

Las variables de entorno del `.env` (`POLL_DURATION`, `POLL_INTERVAL`, etc.) tienen prioridad sobre los defaults de CLI.

#### Ejemplos de ejecución

```bash
# Desarrollo — sondeo de 4 horas, cada 30 segundos
python3 health_poll.py --duration 14400 --interval 30 --mode dev

# Producción — sondeo de 6 horas con IPs de VMs
python3 health_poll.py --duration 21600 --interval 30 --mode prod

# Prueba rápida en desarrollo (2 minutos, cada 10s)
python3 health_poll.py --duration 120 --interval 10

# Umbral personalizado (80%) con timeout HTTP más laxo
python3 health_poll.py --duration 7200 --interval 60 --threshold 80 --timeout 10

# Usar .env sin flags — todas las opciones se leen del archivo
python3 health_poll.py
```

#### Salida durante la ejecución

```
=================================================================
HEALTH POLLING — Monitor de disponibilidad
=================================================================
Inicio    : 2026-05-20 15:30:00
Duración  : 14400.0s (4.0h)
Intervalo : 30.0s
Umbral    : 90.0%
Servicios : 2
  - collab_lb: http://localhost:8083/health
  - lsp_lb: http://localhost:8085/health
-----------------------------------------------------------------
  [15:30:00] #0001 [collab_lb]    OK    5.23ms
  [15:30:00] #0001 [   lsp_lb]    OK    8.41ms
  [15:30:30] #0002 [collab_lb]    OK    4.89ms
  [15:30:30] #0002 [   lsp_lb]    OK    7.12ms
  [15:31:00] #0003 [collab_lb] FALLO   2.34ms | HTTP 502
  [15:31:00] #0003 [   lsp_lb]    OK    8.90ms
  ...
```

Cada línea muestra: timestamp, número de sondeo, servicio, estado (OK/FALLO), latencia y causa del fallo si lo hay.

#### Reporte final en consola

```
=================================================================
REPORTE DE DISPONIBILIDAD
=================================================================

  Servicio       : collab_lb
  Sondeos totales: 480
  Exitosos       : 475
  Fallidos       : 5
  Disponibilidad : 98.96%
  Latencia media : 6.10ms
  Estado          : CUMPLE
-----------------------------------------------------------------

  Servicio       : lsp_lb
  Sondeos totales: 480
  Exitosos       : 470
  Fallidos       : 10
  Disponibilidad : 97.92%
  Latencia media : 8.40ms
  Estado          : CUMPLE
-----------------------------------------------------------------

  Sondeos globales : 960
  Exitosos global  : 945
  Fallidos global  : 15
  Disponibilidad   : 98.44%
  P50 latencia     : 5.20ms
  P95 latencia     : 18.30ms
  P99 latencia     : 45.70ms
  Umbral requerido : 90.0%
-----------------------------------------------------------------
CUMPLE el requisito de disponibilidad.
```

#### Códigos de salida

| Código | Significado |
|--------|-------------|
| `0` | La tasa de disponibilidad global alcanza o supera el umbral |
| `1` | La tasa de disponibilidad global no alcanza el umbral |

Apto para integración en CI/CD o scripts de monitoreo.

#### Ejecución prolongada con nohup / systemd

Para ventanas de 2-6 horas conviene ejecutar en segundo plano:

```bash
nohup python3 health_poll.py --duration 21600 --interval 30 --mode prod \
  > logs/health_poll.out 2>&1 &
echo $! > health_poll.pid
```

O como servicio systemd (`/etc/systemd/system/health-poll.service`):

```ini
[Unit]
Description=Health Polling — Collab + LSP Load Balancers
After=network.target

[Service]
Type=oneshot
WorkingDirectory=/ruta/a/Proyecto_ARQ/availability-test
ExecStart=/usr/bin/python3 health_poll.py --duration 21600 --interval 30 --mode prod
RemainAfterExit=yes

[Install]
WantedBy=multi-user.target
```

#### Configuración previa para modo producción

Antes de ejecutar en producción, verificar que los sidecars de health están corriendo en las máquinas correspondientes:

```bash
# En la máquina del Collab LB (10.43.98.3)
curl http://localhost:9091

# En la máquina del LSP LB (10.43.99.20)
curl http://localhost:9090
```

Ambos deben responder con JSON indicando `alive_instances` > 0. Si no responden,
ejecutar `start-all.sh` en la máquina correspondiente para levantar el sidecar.

### 2.5 Reporte generado

Archivo `results/availability_<timestamp>.json`:

```json
{
  "timestamp": "2026-05-20T15:30:00",
  "config": {
    "duration_s": 14400,
    "interval_s": 30,
    "threshold_pct": 90.0,
    "endpoints": {
      "collab_lb": "http://localhost:8083/health",
      "lsp_lb": "http://localhost:8085/health"
    }
  },
  "summary": {
    "total": 960,
    "success": 945,
    "error": 15,
    "success_rate": 98.44,
    "p50_ms": 5.2,
    "p95_ms": 18.3,
    "p99_ms": 45.7,
    "by_service": {
      "collab_lb": {
        "total": 480,
        "success": 475,
        "error": 5,
        "success_rate": 98.96,
        "avg_ms": 6.1
      },
      "lsp_lb": {
        "total": 480,
        "success": 470,
        "error": 10,
        "success_rate": 97.92,
        "avg_ms": 8.4
      }
    }
  }
}
```

Código de salida: `0` si la tasa global ≥ umbral; `1` si no cumple.

### 2.6 Sidecars de health mejorado

Los `/health` de nginx son estáticos. Para que reporten instancias vivas reales,
se despliegan sidecars agregadores que nginx consulta vía `proxy_pass`:

| LB | Sidecar | Puerto | Fuente de datos |
|----|---------|--------|-----------------|
| Collab (`:8083`) | `collab-load-balancer/health_sidecar.py` | 9091 | Poll HTTP a collab `:1234-1236/health` |
| LSP (`:8085`) | `lsp-load-balancer/health_sidecar.py` | 9090 | Redis (`SMEMBERS lsp:instances` + heartbeat TTL) |

Respuesta del `/health` mejorado (ej. LSP LB):

```json
{
  "status": "ok",
  "total_instances": 3,
  "alive_instances": 2,
  "instances": ["10.43.100.88:8135", "10.43.99.67:8135"]
}
```

### 2.7 Dependencias

```
pip install python-dotenv requests
```

### 2.8 Referencia

- **ASR-001 / NF-001:** Disponibilidad ≥90%, ventana 2-6h
- **Fuentes:** `nginx.config` (:8083/health), `nginx.conf` (:8085/health), `start-all.sh` (orquestación)
- **Patrón:** `monitor-lsp/monitor.py` (StatsCollector, percentile, request_with_metrics)
