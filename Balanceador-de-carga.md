# Balanceadores de Carga

## Servicio de Lenguaje (LSP LB)

> **¿Por qué balancear el Servicio de Lenguaje y no los contenedores LSP?**
> Cada contenedor LSP es efímero y específico de un proyecto: el multiplexor interno está
> diseñado para ser usado por un solo proyecto a la vez. El Servicio de Lenguaje (FastAPI)
> es quien gestiona qué contenedor corresponde a cada `project_id`, por lo que es la capa
> correcta para escalar horizontalmente.

### Arquitectura

```
Gateway (nginx :8080)
  │  location /lsp/ → proxy_pass http://172.17.0.1:8085
  ▼
LSP LB (nginx :8085, contenedor lsp-lb)
  │  location /lsp/ → proxy_pass http://lsp_service_backend
  │  location = /health → proxy_pass http://host.docker.internal:9090
  ▼
lsp_service_backend (upstream dinámico, generado por watcher)
  ├── 172.18.0.4:8135  (language-service-1)
  ├── 172.18.0.5:8135  (language-service-2)
  └── 172.18.0.6:8135  (language-service-3)
```

| Componente | Ubicación | Puerto | Rol |
|---|---|---|---|
| `lsp-lb` | Contenedor Docker, red `lsp-service_lsp-network` + `bridge` | 8085 | Nginx que balancea requests REST y `/health` |
| `update_nginx.py` | Host (lsp-load-balancer/) | — | Watcher que lee Redis y regenera `nginx.conf` dinámicamente |
| `health_sidecar.py` | Host (lsp-load-balancer/) | 9090 | Expone estado de instancias LSP desde Redis |
| `nginx.conf` | Host, montado en `lsp-lb:/etc/nginx/nginx.conf:ro` | — | Configuración generada por el watcher |

### Upstream dinámico

El archivo `nginx.conf` incluye un bloque `upstream` con las IPs de las instancias
LSP service vivas. El watcher `update_nginx.py` consulta Redis cada 2s y regenera
el archivo cuando detecta cambios en las instancias registradas:

```
Redis lsp:instances  →  watcher filtra por heartbeat  →  escribe nginx.conf  →  docker exec lsp-lb nginx -s reload
```

### Dummy server

El archivo inicial montado en el contenedor incluye un servidor marcador `down`
para que nginx arranque incluso si no hay backends:

```nginx
upstream lsp_service_backend {
    server 127.0.0.1:1 down;  # dummy — reemplazado por update_nginx.py
}
```

Nginx rechaza iniciar con un `upstream` completamente vacío. El dummy permite
el arranque inicial; el watcher lo reemplaza por backends reales al detectar
instancias LSP.

### Health endpoint

```
GET :8085/health → lsp-lb → proxy_pass http://host.docker.internal:9090 → health_sidecar.py → Redis
```

El sidecar en :9090 consulta `SMEMBERS lsp:instances` y filtra por `EXISTS lsp:heartbeat:<id>`.
Retorna JSON con `alive_instances`, `total_instances` y lista de instancias.

### Resiliencia del watcher

Si el contenedor `lsp-lb` muere (crash, reinicio del host), el watcher lo revive
con `docker start` antes de validar o recargar la configuración (`ensure_nginx_running()`).
Si detecta 0 instancias por 3 polls consecutivos (6s), publica `SPAWN` en Redis Pub/Sub
para que los agentes sidecar en cada nodo re-levanten sus contenedores.

### Redes Docker

El contenedor `lsp-lb` pertenece a dos redes:
- `lsp-service_lsp-network`: para alcanzar los contenedores language-service
- `bridge`: para que el gateway principal (`extra-editable-gateway`) lo alcance vía `172.17.0.1:8085`

---

## Colaboración (Collab LB)

| Componente | Ubicación | Puerto | Rol |
|---|---|---|---|
| `collab-lb` | Contenedor Docker, red `bridge` | 8083 | Nginx que balancea WebSocket con sticky sessions (ip_hash) |
| `health_sidecar.py` | Host (collab-load-balancer/) | 9091 | Expone estado de instancias collab |
| `nginx.config` | Host, montado como `/etc/nginx/nginx.conf:ro` | — | Configuración estática con upstream de 3 backends |

### Upstream

```nginx
upstream collab_backend {
    ip_hash;  # sticky sessions por IP del cliente
    server host.docker.internal:1234 max_fails=3 fail_timeout=30s;
    server host.docker.internal:1235 max_fails=3 fail_timeout=30s;
    server host.docker.internal:1236 max_fails=3 fail_timeout=30s;
}
```

### Health endpoint

```
GET :8083/health → collab-lb → proxy_pass http://host.docker.internal:9091 → health_sidecar.py → sondeo HTTP a :1234/:1235/:1236/health
```

El sidecar en :9091 sondea los endpoints `/health` de las 3 instancias collab
con un timeout de 3s y caché de 2s. Retorna `instances_alive` e `instances_dead`.

### SO_REUSEADDR

Ambos health sidecars usan `ReuseHTTPServer(allow_reuse_address=True)` para evitar
errores `[Errno 98] Address already in use` en reinicios rápidos.

---

## Estructura del directorio lsp-load-balancer

```
lsp-load-balancer/
├── nginx_template.conf        # Template con marcador # {{LSP_INSTANCES}}
├── nginx.conf                 # Archivo generado por update_nginx.py (montado en lsp-lb)
├── update_nginx.py            # Watcher: Redis → nginx.conf → docker exec reload
├── health_sidecar.py          # HTTP :9090, consulta Redis lsp:instances + heartbeat
├── install.sh                 # Instalación automatizada (systemd + nginx + watcher)
├── start_instances.sh         # Iniciar/detener/status de réplicas LSP (8135-8140)
└── README.md                  # Documentación del subsistema
```

## Estructura del directorio collab-load-balancer

```
collab-load-balancer/
├── nginx.config               # Configuración nginx (upstream con ip_hash, proxy_pass)
├── health_sidecar.py          # HTTP :9091, sondea instancias collab :1234-1236
└── README.md                  # Documentación del subsistema
```
