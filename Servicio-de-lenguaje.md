# 📡 Endpoints de la API

### Crear Contenedor LSP

```bash
POST /lsp/{project_id}
Content-Type: application/json

{
    "language": "python",     # python | cpp | typescript
    "max_clients": 4          # opcional, default: 4
}
```

**Respuesta:**
```json
{
    "message": "Contenedor LSP creado exitosamente (máx 4 clientes)",
    "project_id": "test-project",
    "container_id": "1c9a1d4353db",
    "language": "python",
    "ws_url": "ws://127.0.0.1:32768",
    "ws_port": 32768,
    "max_clients": 4
}
```

### Consultar Estado

```bash
GET /lsp/{project_id}
```

### Listar Contenedores Activos

```bash
GET /lsp/
```

### Eliminar Contenedor

```bash
DELETE /lsp/{project_id}
```

### Ver Logs del Contenedor

```bash
GET /lsp/{project_id}/logs?tail=100
```

### Limpiar Contenedores Inactivos

```bash
POST /lsp/cleanup?idle_timeout=1800
```

## 🔐 Autenticación JWT

Todos los endpoints REST y conexiones WebSocket del Servicio de Lenguaje requieren
autenticación. El token es emitido por el backend y validado localmente sin llamadas
adicionales al backend en cada request.

### Flujo de autenticación

```
Frontend                    Backend Django              LSP Service (FastAPI)
  │                           │                           │
  ├─ POST /auth/login/ ──────►│                           │
  │◄─ access_token ──────────┤                           │
  │                           │                           │
  ├─ POST /projects/{id}/lsp/token/ ─►│                   │
  │  Authorization: Bearer access     │                   │
  │◄─ { token, room } ───────────────┤                   │
  │                           │                           │
  ├─ POST /lsp/{id} ───────────────────────────────►     │
  │  Authorization: Bearer lsp_token                     │
  │  → Valida JWT (HS256, JWT_SECRET)                    │
  │  → Valida room == project_id                         │
  │◄─ { container_id, ws_url } ───────────────────────┤  │
  │                           │                           │
  ├─ WebSocket ws://host:port?token=lsp_token ───────────►│
  │  → Multiplexor valida JWT + room == PROJECT_ID        │
  │◄─ Connected ──────────────────────────────────────┤   │
```

### Endpoint de token LSP

| Método | Ruta | Auth | Body | Respuesta |
|--------|------|------|------|-----------|
| `POST` | `/api/projects/{id}/lsp/token/` | `Bearer <access_token>` | `{}` | `{token, room}` |

El token LSP tiene lifetime 1h y payload con los claims:

| Claim | Ejemplo | Descripción |
|-------|---------|-------------|
| `sub` | `"3"` | ID del usuario |
| `username` | `"samuel"` | Nombre de usuario |
| `room` | `"2"` | ID del proyecto (usado para validar pertenencia) |
| `exp` | `1779250430` | Expiración (epoch) |

### Validación en el LSP Service

| Capa | Archivo | Mecanismo |
|------|---------|-----------|
| **REST** | `app/auth.py` | `verify_lsp_token_for_project(project_id)` — dependencia FastAPI que decodifica el JWT con `JWT_SECRET` (HS256) y valida que `payload.room == project_id`. |
| **REST** | `routers/lsp.py` | `Depends(verify_lsp_token_for_project)` en todos los endpoints con `{project_id}` en la URL. `Depends(verify_lsp_access)` en `list_all` y `cleanup`. |
| **WebSocket** | `lsp-container/server.js` | `jwt.verify(token, JWT_SECRET)` en el handler `on("connection")`. Extrae `?token=` del query param. Valida `payload.room == PROJECT_ID` (variable de entorno del contenedor multiplexor). |

### Endpoints públicos (sin auth)

| Endpoint | Motivo |
|----------|--------|
| `GET /health` | Health check del balanceador y Docker |
| `GET /ready` | Readiness probe |
| `GET /health/containers` | Estado de contenedores LSP (debug) |
| `DELETE .../_internal/destroy` | Comunicación cross-machine (autenticado con `X-LSP-Internal`) |

### Variables de entorno compartidas

| Variable | Usada por | Propósito |
|----------|-----------|-----------|
| `JWT_SECRET` | LSP Service, Multiplexor, Backend | Secreto compartido para firmar/validar tokens HS256 |
| `PROJECT_ID` | Multiplexor (`server.js`) | ID del proyecto dueño del contenedor, inyectado por `lifecycle.py` al crear el contenedor |

### Prueba rápida

```bash
ACCESS=$(curl -s -X POST http://localhost:8000/api/auth/login/ \
  -H "Content-Type: application/json" \
  -d '{"username":"samuel","password":"User1234!"}' | \
  python3 -c "import sys,json; print(json.load(sys.stdin)['access'])")

LSP_TOKEN=$(curl -s -X POST http://localhost:8000/api/projects/2/lsp/token/ \
  -H "Authorization: Bearer $ACCESS" | \
  python3 -c "import sys,json; print(json.load(sys.stdin)['token'])")

# Sin token → 401
curl -i http://localhost:8080/lsp/2

# Con token → 200
curl -s http://localhost:8080/lsp/2 \
  -H "Authorization: Bearer $LSP_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"language":"python"}' | python3 -m json.tool

# WebSocket con token
WS_URL=$(curl -s http://localhost:8080/lsp/2 \
  -H "Authorization: Bearer $LSP_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"language":"python"}' | \
  python3 -c "import sys,json; print(json.load(sys.stdin)['ws_url'])")
npx wscat -c "${WS_URL}?token=${LSP_TOKEN}"
```

## Monitoreo contenedor

# 1. Ver logs del contenedor (follow mode)
docker logs -f nombre_del_contenedor

# 2. Ver logs con timestamps
docker logs -t nombre_del_contenedor

# 3. Ver últimos N líneas
docker logs --tail 100 nombre_del_contenedor

# 4. Ver logs con detalles adicionales
docker logs --details nombre_del_contenedor

### Recursos

# 5. Estadísticas de CPU/Memoria del contenedor
docker stats nombre_del_contenedor

# 6. Todos los contenedores LSP
docker stats --filter "name=lsp"

# 7. Ver procesos dentro del contenedor
docker exec nombre_del_contenedor ps aux

# 8. Ver procesos LSP específicos
docker exec nombre_del_contenedor ps aux | grep -E "pylsp|clangd|typescript"

## 🧪 Pruebas

### Scripts de Prueba Disponibles

| Script | Propósito |
|--------|-----------|
| `test_single_client.py` | Cliente interactivo para pruebas manuales |
| `test_clients.py` | Script principal con modos `-p` (persistente), `-e` (extra), `-m` (múltiple) |
| `test_conect_limits.sh` | Prueba automatizada de límites de conexiones |

### Ejemplos de Uso

```bash
cd tests/

# Cliente interactivo (modo manual con menú)
python3 test_single_client.py ws://127.0.0.1:32768

# Cliente persistente individual
python3 test_clients.py -p 32768 1

# Probar conexión extra (verificar límite)
python3 test_clients.py -e 32768

# Lanzar múltiples clientes persistentes
python3 test_clients.py -m 32768 4

# Prueba completa de límites
./test_conect_limits.sh 32768 4
```

### Prueba Rápida con cURL

```bash
# Crear contenedor
curl -X POST http://localhost:8135/lsp/test-project \
  -H "Content-Type: application/json" \
  -d '{"language": "python", "max_clients": 4}'

# Conectar vía WebSocket (usar ws_url de la respuesta)
wscat -c ws://127.0.0.1:32768

# Enviar mensajes LSP
{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"processId":null,"rootUri":"file:///workspace","capabilities":{}}}
{"jsonrpc":"2.0","method":"initialized","params":{}}
{"jsonrpc":"2.0","method":"textDocument/didOpen","params":{"textDocument":{"uri":"file:///workspace/test.py","languageId":"python","version":1,"text":"import os\nos.path."}}}
{"jsonrpc":"2.0","id":2,"method":"textDocument/completion","params":{"textDocument":{"uri":"file:///workspace/test.py"},"position":{"line":1,"character":8}}}
```


## 🔧 Lenguajes Soportados

| Lenguaje | Servidor LSP | Comando | Puerto |
|----------|-------------|---------|--------|
| Python | `pylsp` | `pylsp` | 3000 |
| C++ | `clangd` | `clangd --compile-commands-dir=/workspace` | 3000 |
| TypeScript | `typescript-language-server` | `typescript-language-server --stdio` | 3000 |

## 📊 Características Principales

- **Multiplexor WebSocket**: Un solo puerto expuesto (3000) maneja hasta 4 clientes concurrentes
- **Instancia LSP compartida**: Todos los clientes comparten el mismo proceso LSP
- **Aislamiento por proyecto**: Un contenedor por `project_id`
- **Mapeo dinámico de puertos**: El host asigna puertos aleatorios automáticamente
- **Limpieza automática**: Contenedores inactivos se detienen tras timeout configurable
- **Traducción de rutas**: Manejo automático de `file:///workspace` ↔ `/workspace`

# Conexión con el Frontend

## 📋 Descripción General

El frontend de la aplicación se conecta con el **Servicio de Lenguaje (LSP)** a través de una arquitectura en capas que abstrae la complejidad del protocolo LSP y proporciona características como autocompletado, diagnósticos en tiempo real y resaltado de errores.

## 🏗️ Arquitectura de Integración

```
.
└── frontend/
    └── src/
        └── app/
            ├── editor/
            │   ├── editor.ts                        # Componente principal del editor
            │   └── code-section/
            │       └── code-section.ts              # Envoltorio de CodeMirror con LSP
            └── services/
                ├── lsp-types.ts                     # Tipos de datos LSP
                ├── lsp-service.ts                   # Comunicación HTTP + WebSocket con API
                └── codemirror-lsp-service.ts        # Adaptador LSP para CodeMirror
```

## 📄 Archivos Clave

### 1. **lsp-types.ts** — Interfaces de Tipos LSP
**Responsabilidad**: Definir las interfaces TypeScript que corresponden al protocolo LSP

- **`LSPDiagnostic`**: Representa un problema de código (error, warning, info)
  - `range`: Posición del problema en el archivo
  - `severity`: Nivel de severidad (error=1, warning=2, info=3)
  - `message`: Descripción del problema
  - `code` / `source`: Referencia del problema

- **`LSPPosition`**: Define una posición en el código (línea y carácter)
  - `line`: Número de línea (0-indexado)
  - `character`: Posición del carácter en la línea

- **`LSPRange`**: Define un rango de texto con `start` y `end`

- **`LSPCompletionItem`**: Representa un item de autocompletado
  - `label`: Texto que se muestra
  - `kind`: Tipo de item (function, class, variable, etc.)
  - `insertText`: Texto a insertar
  - `documentation`: Descripción del item

### 2. **lsp-service.ts** — Servicio HTTP + WebSocket LSP
**Responsabilidad**: Comunicarse con la API de Lenguaje Service (LSP) y gestionar sesiones WebSocket

**Flujo Principal**:
```
Frontend → [HTTP POST] → API (/lsp/{projectId}) 
        ↓ Recibe WebSocket URL
Frontend → [WebSocket] → Multiplexor LSP en Contenedor Docker
```

**Métodos Principales**:
- **`getOrCreateContainer()`**: Crea o recupera un contenedor LSP para un proyecto
  - Envía petición HTTP POST a `/lsp/{projectId}`
  - Devuelve URL de WebSocket y configuración del contenedor

- **`initializeSession()`**: Inicializa una sesión LSP
  - Conecta WebSocket al multiplexor
  - Envía mensaje `initialize` para establecer el protocolo
  - Retorna objeto `LSPSession` con referencia al socket

- **`openDocument()`**: Abre un archivo en el servidor LSP
  - Notificación `textDocument/didOpen`
  - El servidor comienza a analizar el archivo

- **`updateDocument()`**: Sincroniza cambios de código con el servidor
  - Envía `textDocument/didChange` cuando el usuario escribe
  - Envía `textDocument/didSave` cada 600ms (debounced)

- **`requestCompletion()`**: Solicita autocompletado en una posición
  - Envía `textDocument/completion` con línea y carácter
  - Retorna lista de sugerencias

- **`shutdownSession()`**: Cierra la conexión WebSocket y limpia recursos

**Gestión de Sesiones**:
- Mantiene un `Map` de sesiones activas por `projectId:language`
- Una sesión = un proyecto + un lenguaje
- Reutiliza sesiones existentes si ya están conectadas
- Maneja débouncing para evitar saturar el servidor LSP

### 3. **codemirror-lsp-service.ts** — Adaptador LSP para CodeMirror
**Responsabilidad**: Adaptar el protocolo LSP genérico a las características de CodeMirror

**Componentes Principales**:
- **`attachLSPToEditor()`**: Conecta LSP a una instancia de CodeMirror
  - Inicializa sesión LSP
  - Configura linting (diagnósticos)
  - Configura autocompletado
  - Retorna extensiones de CodeMirror para agregar al editor

- **`createUpdateListener()`**: Crea una Extension de CodeMirror que escucha cambios
  - Incrementa versión del documento
  - Sincroniza cambios con `updateDocument()`
  - Activa autocompletado automático al escribir (opcional)

- **`createLintExtension()`**: Crea extensión de linting para mostrar diagnósticos
  - Consume diagnósticos del `LSPService`
  - Los transforma al formato de CodeMirror (`Diagnostic[]`)
  - Muestra errores/warnings en el editor

- **`createCompletionExtension()`**: Crea extensión de autocompletado
  - Escucha cuando el usuario abre el menú (Ctrl+Space) o escribe
  - Solicita completions al LSP
  - Filtra y muestra items disponibles

- **`detachLSP()`**: Desconecta LSP de un editor
  - Cierra el documento en el servidor
  - Limpia referencias locales

- **`shutdownProject()`**: Cierra todas las sesiones de un proyecto
  - Cierra todos los documentos abiertos
  - Detiene sesiones LSP por lenguaje

**Conversión de Coordenadas**:
- Convierte posiciones LSP (línea, carácter) a offsets de CodeMirror
- Maneja clamping para evitar índices fuera de rango

### 4. **editor.ts** — Componente Principal del Editor
**Responsabilidad**: Orquestar la interfaz del editor y la integración con LSP

**Características**:
- **Lenguajes Soportados**: Python, C++, TypeScript, JavaScript
- **Temas de Código**: OneDark, Dracula, Solarized, Nord, Kimbie
- **Ejecución de Código**: Integra con `ExecutionService` para ejecutar código
- **Colaboración**: Conecta con `CollabService` para edición colaborativa
- **LSP**: Usa `CodeMirrorLspService` para proporcionar asistencia de código

**Métodos Clave**:
- **`ngOnInit()`**: Inicializa el componente
  - Obtiene `projectId` de parámetros de URL
  - Conecta con el servicio de colaboración

- **`onLanguageChange()`**: Maneja cambio de lenguaje
  - Actualiza código por defecto
  - Nota: Idealmente debería reinicializar la sesión LSP

- **`onRunCode()`**: Ejecuta el código
  - Llama a `ExecutionService`
  - Muestra resultado y tiempo de ejecución

- **`ngOnDestroy()`**: Limpia recursos
  - Cierra sesión LSP al destruir componente

### 5. **code-section.ts** — Componente Envoltorio del Editor CodeMirror
**Responsabilidad**: Renderizar CodeMirror e integrar LSP a nivel de instancia del editor

**Características**:
- Renderiza el editor CodeMirror con el lenguaje especificado
- Gestiona cambios de código y emite eventos al componente padre
- Integra Language Server Protocol (LSP) automáticamente
- Soporta cambios dinámicos de lenguaje, tema y proyecto
- Sincroniza estado entre componente padre y CodeMirror

**Inputs (Propiedades que recibe)**:
- `value`: Código actual del editor
- `theme`: Tema de colores (light, dark, o extensión personalizada)
- `language`: Lenguaje actual (python, cpp, typescript, javascript)
- `projectId`: ID del proyecto para asociar con servidor LSP
- `filePath`: Nombre base del archivo sin extensión
- `lspEnabled`: Habilita/deshabilita soporte LSP
- `resultado`: Resultado de la última ejecución
- `resultadoOk`: Indicador de éxito/error de ejecución
- `cargando`: Indicador de carga durante ejecución

**Outputs (Eventos que emite)**:
- `valueChange`: Emitido cuando el usuario escribe (envía nuevo contenido)

**Métodos Clave**:
- **`ngAfterViewInit()`**: Obtiene referencia a EditorView e inicializa LSP
  - Con delay de 100ms para asegurar renderizado completo
  - Inicia sesión LSP si está habilitado

- **`ngOnChanges()`**: Reinicializa LSP cuando cambia lenguaje o proyecto
  - Detecta cambios en language, projectId, lspEnabled
  - Desconecta LSP anterior y conecta con nueva configuración
  - Permite cambiar dinámicamente sin perder la referencia al editor

- **`editorExtensions`** (getter): Construye array de extensiones CodeMirror
  - Incluye extensión de sintaxis del lenguaje
  - Añade extensiones LSP si están disponibles
  - Fallback a autocompletado genérico si LSP no está listo

- **`mapLanguageToLSP()`**: Convierte nombre de lenguaje a formato LSP
  - 'javascript' → 'typescript' (usa TypeScript LSP)
  - 'python' → 'python' (usa Python LSP)
  - 'cpp' → 'cpp' (usa C++ LSP)

- **`getFullPath()`**: Construye ruta completa del archivo
  - 'main' + 'python' → 'main.py'
  - Se usa para identificar el archivo en el servidor LSP

- **`onValueChange()`**: Maneja cambios de contenido del editor
  - Emite evento valueChange para padre

- **`toggleProblem()`**: Alterna visibilidad de sección de diagnósticos

**Ciclo de Vida**:
```
1. ngOnInit()
   ↓
2. (100ms delay)
3. ngAfterViewInit() → obtiene EditorView → initializeLSP()
   ↓
4. EditorView renderizado + extensiones aplicadas
   ↓
5. Usuario escribe → onValueChange() → valueChange event
   ↓
6. ngOnChanges() (si cambia language/projectId)
   → Desconecta LSP anterior
   → initializeLSP() con nueva configuración
   ↓
7. ngOnDestroy() → Desconecta LSP y limpia recursos
```

**Flujo de LSP en code-section**:
```
CodeSection
    ↓
ngAfterViewInit()
    ↓
initializeLSP()
    ↓
CodeMirrorLspService.attachLSPToEditor()
    ↓
Obtiene extensiones: [linting, autocompletado, updateListener]
    ↓
EditorView.dispatch() → Aplica extensiones
    ↓
Usuario escribe → updateListener detecta cambios → LSP sincroniza
                → LspService.updateDocument() → Server analiza
                → publishDiagnostics → Linting muestra errores
                
Usuario presiona Ctrl+Space → autocompletado activa
                             → requestCompletion() → Server devuelve items
                             → Popup de sugerencias
```

## 🔄 Flujo de Interacción Completo

```
1. Usuario abre el editor
   ↓
2. editor.ts → ngOnInit()
   ├─ Obtiene projectId de URL
   └─ Inicia colaboración
   
3. Usuario cambia lenguaje → onLanguageChange()
   ├─ Actualiza código por defecto
   └─ (Debería inicializar LSP aquí)
   
4. CodeSection carga CodeMirror
   ├─ code-section.ts → ngAfterViewInit()
   ├─ Obtiene referencia a EditorView
   └─ (delay 100ms para renderizado completo)
   
5. CodeSection inicializa LSP
   ├─ code-section.ts → initializeLSP()
   ├─ CodeMirrorLspService.attachLSPToEditor()
   ├─ LspService.initializeSession()
   │  ├─ HTTP POST → API para crear contenedor
   │  ├─ WebSocket → Multiplexor LSP
   │  └─ Envía initialize
   ├─ Abre documento (didOpen)
   └─ Adjunta extensiones (linting, autocompletado, updateListener)
   
6. Usuario escribe código
   ├─ updateListener detecta cambios
   ├─ code-section.ts → onValueChange()
   ├─ Emite valueChange → editor.ts actualiza código
   ├─ LspService.updateDocument() sincroniza
   ├─ Servidor LSP analiza código
   ├─ Servidor publica diagnósticos (publishDiagnostics)
   └─ CodeMirror muestra errores/warnings
   
7. Usuario presiona Ctrl+Space o escribe
   ├─ createCompletionExtension() activa
   ├─ LspService.requestCompletion() solicita items
   ├─ Servidor LSP devuelve sugerencias
   └─ CodeMirror muestra popup de completado
   
8. Usuario cambia de lenguaje
   ├─ editor.ts → onLanguageChange()
   ├─ code-section.ts → ngOnChanges()
   ├─ Desconecta LSP anterior
   └─ Reinicializa LSP con nuevo lenguaje
   
9. Usuario ejecuta código → onRunCode()
   ├─ ExecutionService.runCode()
   └─ Muestra resultado
   
10. Usuario cierra editor → ngOnDestroy()
    ├─ code-section.ts → ngOnDestroy()
    ├─ CodeMirrorLspService.detachLSP()
    └─ Cierra sesión LSP
```

## 🌐 Flujo de WebSocket

```
Cliente (Frontend)          Multiplexor WebSocket          Servidor LSP
       ↓                           ↓                           ↓
       └──── initialize ───────────→ ─────────────────────────→
       ←──── initialized ───────────── ←──────────────────────┘
       
       └─ didOpen, didChange ──────→ ─────────────────────────→
       ←─ publishDiagnostics ──────────←──────────────────────┘
       
       └─ completion request ──────→ ─────────────────────────→
       ←─ completion response ──────────←──────────────────────┘
       
       └─ didClose ────────────────→ ─────────────────────────→
```

## 🔌 Variables de Entorno Frontend

En `editor.ts`, se utiliza:
```typescript
const API_URL = enviroment.apiUrlLanguageServer || 'http://localhost:8135';
```

Asegúrate de configurar `enviroment.ts` con:
```typescript
export const enviroment = {
  apiUrlLanguageServer: 'http://localhost:8135', // URL de la API LSP Service
  // ... otras variables
};
```

## 🧪 Flujo de Prueba

1. **Inicia el API LSP Service**:
   ```bash
   cd LSP-Service/language-service
   python3 -m uvicorn app.main:app --reload --port 8135
   ```

2. **Inicia el frontend**:
   ```bash
   cd Proyecto_ARQ/frontend
   npm start
   ```

3. **Abre el editor** y verifica:
   - Diagnósticos de código (errores, warnings)
   - Autocompletado al escribir (Ctrl+Space)
   - Sincronización de cambios

## 📊 Diagrama de Componentes

```
┌─────────────────────────────────────────┐
│      Angular Frontend (editor.ts)       │
├─────────────────────────────────────────┤
│                                         │
│  ┌────────────────────────────────┐    │
│  │   CodeSection (code-section.ts)│    │
│  ├────────────────────────────────┤    │
│  │   CodeMirror Editor (UI)       │    │
│  └────────────────────────────────┘    │
│           ↓        ↓          ↓        │
│  ┌────────────────────────────────┐    │
│  │ CodeMirrorLspService           │    │
│  │ (Adaptador LSP → CodeMirror)   │    │
│  └────────────────────────────────┘    │
│           ↓                             │
│  ┌────────────────────────────────┐    │
│  │   LspService                   │    │
│  │   (Comunicación HTTP + WS)     │    │
│  └────────────────────────────────┘    │
└─────────────────────────────────────────┘
         ↓ HTTP POST / DELETE
┌─────────────────────────────────────────┐
│     API LSP Service (Python FastAPI)    │
│     :8135/lsp/{projectId}               │
└─────────────────────────────────────────┘
         ↓ WebSocket
┌─────────────────────────────────────────┐
│    Docker Container (Multiplexor LSP)   │
│    ├─ pylsp (Python)                    │
│    ├─ clangd (C++)                      │
│    └─ typescript-language-server (TS)   │
└─────────────────────────────────────────┘

---

# 🔄 Arquitectura de Recuperación Automática

## Descripción General

El Servicio de Lenguaje se despliega en múltiples máquinas nodo. Cada nodo ejecuta dos contenedores:
un `language-service` (API FastAPI que gestiona contenedores LSP) y un `lsp-agent` (sidecar de
recuperación). El balanceador de carga LSP, en una máquina separada, ejecuta `update_nginx.py`
que descubre instancias vivas vía Redis y regenera la configuración de Nginx dinámicamente.

Si todas las instancias del servicio caen, el balanceador publica un comando `SPAWN` en Redis
Pub/Sub y los agentes sidecar en cada nodo re-levantan sus contenedores automáticamente.

## Diagrama de Componentes

```
   ┌─────────────────────┐
   │   MÁQUINA LB        │             ┌──────────────────────────┐
   │                     │             │         Redis            │
   │ update_nginx.py ────┼──SMEMBERS──►│ lsp:instances            │
   │  (cada 2s)          │             │ lsp:heartbeat:<id> (TTL  │
   │                     │             │   30s, refresh cada 10s) │
   │  0 instancias ──────┼──PUBLISH───►│ lb:lsp:commands (Pub/Sub)│
   │  → "SPAWN"          │             └──┬──────┬──────┬─────────┘
   └─────────────────────┘               │      │      │
                                         │      │      │
          ┌──────────────────────────────┼──────┼──────┼───────────┐
          │                              │      │      │           │
    ┌─────▼──────┐                 ┌─────▼──────┐ ┌──▼──────────┐
    │ Máquina A  │                 │ Máquina B  │ │ Máquina C   │
    │            │                 │            │ │             │
    │ ┌────────┐ │                 │ ┌────────┐ │ │ ┌─────────┐ │
    │ │ agent  │◄┼──subscribe──────┼─┤ agent  │ │ │ │ agent   │ │
    │ │        │ │                 │ │        │ │ │ │         │ │
    │ │docker  │ │                 │ │docker  │ │ │ │docker   │ │
    │ │inspect │ │                 │ │inspect │ │ │ │inspect  │ │
    │ │+start  │ │                 │ │+start  │ │ │ │+start   │ │
    │ └───┬────┘ │                 │ └───┬────┘ │ │ └────┬────┘ │
    │     │      │                 │     │      │ │      │      │
    │ ┌───▼────┐ │                 │ ┌───▼────┐ │ │ ┌────▼────┐ │
    │ │  LSP   │ │                 │ │  LSP   │ │ │ │  LSP    │ │
    │ │ :8135  │ │                 │ │ :8136  │ │ │ │ :8137   │ │
    │ │ label: │ │                 │ │ label: │ │ │ │ label:  │ │
    │ │ lsp.svc│ │                 │ │ lsp.svc│ │ │ │ lsp.svc │ │
    │ │ =api   │ │                 │ │ =api   │ │ │ │ =api    │ │
    │ └────────┘ │                 │ └────────┘ │ │ └─────────┘ │
    └────────────┘                 └────────────┘ └─────────────┘
```

## Componentes

### `update_nginx.py` (máquina LB)

Watcher que corre en la máquina del balanceador. Cada 2 segundos:

1. **Descubre** instancias vivas vía Redis:
   - `SMEMBERS lsp:instances` — lista de `<ip>:<port>:<pid>`
   - `EXISTS lsp:heartbeat:<id>` — solo incluye las que tienen heartbeat activo (TTL 30s)
2. **Regenera** `nginx.conf` con las IPs:puertos de las instancias vivas.
3. Si detecta **cero instancias** por 3 polls consecutivos (6s), **publica** `SPAWN` en el canal Redis Pub/Sub `lb:lsp:commands`.

Variables de entorno: `REDIS_HOST`, `REDIS_PORT`, `REDIS_DB`, `POLL_INTERVAL`.

### `agent.py` (cada máquina nodo, dentro del contenedor `lsp-agent`)

Sidecar que corre en cada nodo junto al `language-service`. Dos hilos:

| Hilo | Función |
|------|---------|
| **Watchdog** (cada 10s) | `docker ps -a --filter label=lsp.service=api` → descubre contenedores LSP locales. `docker inspect` para ver `State.Status` + `State.Health.Status`. Si no healthy → `docker start`. |
| **Subscriber Redis** | Suscrito a `lb:lsp:commands`. Al recibir `SPAWN` → `docker start` de todos los contenedores LSP parados. Reconecta automáticamente si Redis cae. |

Variables de entorno: `LABEL` (default: `lsp.service=api`), `REDIS_HOST`, `REDIS_PORT`, `CHECK_SECS`.

### Redis (service registry compartido)

| Key | Tipo | Propósito |
|-----|------|-----------|
| `lsp:instances` | Set | Miembros: `<ip>:<port>:<pid>`. Escrito por `main.py:register_instance()` al arrancar. |
| `lsp:heartbeat:<id>` | String (TTL 30s) | Refrescado cada 10s por el LSP service. Si expira, la instancia se considera muerta. |
| `lsp:container:<project>:<lang>` | String (JSON) | Metadata de contenedores LSP multiplexor. |
| `lb:lsp:commands` | Pub/Sub channel | Canal de comandos del balanceador a los agentes. |

### Registro de instancias (`main.py`)

El `language-service` se registra automáticamente en Redis al arrancar (evento `startup` de FastAPI):

```python
instance_id = f"{socket.gethostbyname(socket.gethostname())}:{INSTANCE_PORT}:{os.getpid()}"
_redis.sadd("lsp:instances", instance_id)
_redis.setex(f"lsp:heartbeat:{instance_id}", 30, "alive")
# heartbeat background task refresca el SETEX cada 10s
```

Al apagarse (evento `shutdown`), se elimina del set y se borra el heartbeat.

## Flujos de Recuperación

### Crash de una instancia

1. Proceso uvicorn muere → healthcheck de Docker falla → `docker inspect` reporta `unhealthy`.
2. Agente detecta en ≤10s → `docker start`.
3. Contenedor reinicia → `main.py:register_instance()` → Redis recibe nuevo heartbeat.
4. `update_nginx.py` detecta la instancia en ≤2s → regenera nginx.

### Caída total de todas las instancias

1. Heartbeats expiran tras 30s (TTL).
2. `update_nginx.py` detecta 0 instancias por 3 polls (6s) → `PUBLISH lb:lsp:commands SPAWN`.
3. Todos los agentes reciben `SPAWN` → `docker start` de sus contenedores.
4. Instancias se registran en Redis → `update_nginx.py` regenera nginx.

**Tiempo máximo de recuperación:** ≤36s (30s TTL + 6s polls).

### Crash del agente

Docker `restart: unless-stopped` reinicia el contenedor `lsp-agent` en ~5s.

## docker-compose.yml (por nodo)

```yaml
services:
  language-service:
    build: ./language-service
    labels:
      - "lsp.service=api"
    ports:
      - "8135"
    restart: "no"                    # el agente controla el reinicio
    healthcheck:
      test: ["CMD", "curl", "-sf", "http://localhost:8135/lsp/"]
      interval: 10s
      timeout: 3s
      retries: 2

  agent:
    build: ./agent
    environment:
      - LABEL=lsp.service=api
      - REDIS_HOST=${REDIS_HOST}
      - CHECK_SECS=10
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
    restart: unless-stopped
```

## Despliegue multi-máquina

| Máquina | Qué ejecuta |
|---------|------------|
| LB | Nginx (:8085) + `update_nginx.py` |
| Redis | `redis:7-alpine` (accesible desde todos los nodos) |
| Nodo A | `docker compose up` → language-service (:8135) + agent |
| Nodo B | `docker compose up` → language-service (:8136) + agent |
| Nodo C | `docker compose up` → language-service (:8137) + agent |

Cada nodo configura `REDIS_HOST` apuntando a la IP de la máquina Redis.
El `PORT` y `WS_PUBLIC_HOST` se ajustan por máquina vía `.env`.

---

---

# 📁 Estructura del directorio LSP-Service

```
LSP-Service/
├── docker-compose.yml          # Compose: language-service + agent sidecar, red lsp-network
├── .env / .env.multi           # Variables de entorno (multi-máquina, ignoradas en dev)
├── deploy-dev.sh               # Despliegue rápido single-machine
├── deploy-multi.sh             # Despliegue multi-máquina (NFS + Redis)
├── setup-dev.sh                # Instalación completa (build + venv + deploy)
├── discover-dev.sh             # Descubre instancias API y crea contenedores LSP
├── create-lsp-dev.sh           # Crea contenedores LSP vía POST a la API
├── cleanup-dev.sh              # Elimina contenedores LSP por proyecto
├── Makefile                    # Targets: setup, deploy, build, up, down, logs, test
├── README.md                   # Documentación principal del servicio
├── CHANGES_LSP.md              # Changelog de soporte multi-máquina
│
├── language-service/           # API REST (FastAPI)
│   ├── Dockerfile              #   Python 3.10-slim + Docker CLI
│   ├── require.txt             #   Dependencias: fastapi, redis, httpx, PyJWT
│   └── app/
│       ├── main.py             #     Entrypoint, CORS, Redis, heartbeat registration
│       ├── auth.py             #     Validación JWT (room == project_id)
│       ├── routers/lsp.py      #     Endpoints: CRUD contenedores, logs, cleanup
│       └── services/
│           ├── health.py       #       Liveness / readiness / containers health
│           ├── lifecycle.py    #       Docker SDK: create, destroy, cross-machine forward
│           └── registry.py     #       Redis-backed container registry (CRUD + TTL)
│
├── lsp-container/              # Imagen del multiplexor LSP
│   ├── Dockerfile              #   Ubuntu + Node.js 20 + pylsp/clangd/typescript-ls
│   ├── entrypoint.sh           #   Valida LANGUAGE, inicia server.js
│   ├── server.js               #   WebSocket multiplexor (1 LSP process → N clientes)
│   ├── package.json            #   Dependencias: ws, jsonwebtoken
│   └── config/lsp-servers.js   #   Definiciones de servidores LSP por lenguaje
│
├── agent/                      # Sidecar de recuperación
│   ├── Dockerfile              #   Python slim + Docker CLI + redis
│   └── agent.py                #   Watchdog + suscriptor Redis Pub/Sub (SPAWN)
│
├── scripts/
│   ├── setup-nfs.sh            #   Configuración NFS (server/client)
│   └── test-multi-machine.sh   #   Runner de tests multi-máquina
│
├── docs/
│   └── multi-machine-setup.md  #   Guía de despliegue multi-máquina
│
└── tests/                      # Suite de pruebas
    ├── test_single_client.py   #   Cliente LSP interactivo
    ├── test_clients.py         #   Cliente persistente / multi-cliente / límites
    ├── test_conect_limits.sh   #   Prueba automatizada de límites
    ├── test_multi_machine.py   #   Pytest: integración cross-machine
    └── prueba_real_lsp.py      #   Stress test con failover
```

# 🌐 Variables de entorno en dev vs producción

El stack opera en dos modos con valores de red distintos. El script `start-all.sh`
(y los scripts `deploy-dev.sh`/`setup-dev.sh` que invoca) sobreescriben las variables
críticas para el modo single-machine, ignorando el archivo `LSP-Service/.env`
(usado solo en producción multi-máquina).

## Modo desarrollo (single-machine)

Ejecutado con `./start-all.sh`. Todas las variables de red se fuerzan a
localhost / gateway docker0:

| Variable | Valor en dev | Origen | Motivo |
|----------|-------------|--------|--------|
| `REDIS_HOST` | `172.17.0.1` (docker0) | `start-all.sh` → `deploy-dev.sh` | Alcanzable desde los contenedores LSP en su red aislada (`lsp-service_lsp-network`) |
| `WS_PUBLIC_HOST` | `127.0.0.1` | `start-all.sh` → `deploy-dev.sh` | URLs WebSocket retornadas al frontend deben ser `ws://127.0.0.1:PUERTO` para que el navegador local las alcance |
| `ALLOWED_HOSTS` | `localhost,127.0.0.1,172.17.0.1,host.docker.internal` | `start-all.sh` | Permite que los contenedores Docker (nginx) alcancen el backend Django |

```bash
# start-all.sh exporta estas variables antes de llamar a deploy-dev.sh:
export REDIS_HOST=$(ip addr show docker0 | ...)      # 172.17.0.1
export WS_PUBLIC_HOST=127.0.0.1
```

## Modo producción (multi-máquina)

Configurado mediante `LSP-Service/.env` (copiado desde `.env.multi`). Cada máquina
nodo debe tener un `.env` con su propia `WS_PUBLIC_HOST` (su IP ruteable):

| Variable | Valor en prod | Origen | Motivo |
|----------|-------------|--------|--------|
| `REDIS_HOST` | IP de la VM Redis | `LSP-Service/.env` | Todas las VMs deben alcanzar la misma instancia Redis |
| `WS_PUBLIC_HOST` | IP ruteable del nodo | `LSP-Service/.env` | Cada nodo expone su propia IP para que otras instancias le forwardeen operaciones cross-machine. El frontend se conecta vía gateway, no directamente. |
| `LSP_INTERNAL_SECRET` | `change-me-in-production` | `LSP-Service/.env` | Secreto compartido para forward cross-machine entre instancias |

### Regla de prioridad

```
start-all.sh exports > docker-compose env: > .env file > defaults en código
```

En dev, `start-all.sh` exporta las variables antes de invocar los scripts LSP,
por lo que el `.env` multi-máquina es ignorado. En prod, sin `start-all.sh`,
el `.env` de cada máquina es la única fuente de configuración.

---

# 🩺 Health Sidecars

Los balanceadores de carga exponen su estado a través de sidecars HTTP mínimos
que corren en el host (no en contenedores). Cada sidecar consulta su fuente de
verdad y nginx les hace `proxy_pass` desde `location = /health`.

## Sidecar LSP (puerto 9090)

| Aspecto | Detalle |
|---------|---------|
| Archivo | `lsp-load-balancer/health_sidecar.py` |
| Fuente | Redis: `SMEMBERS lsp:instances` filtrado por `EXISTS lsp:heartbeat:<id>` |
| Respuesta | `{"status":"ok","total_instances":N,"alive_instances":M,"instances":[...]}` |
| Nginx | `proxy_pass http://host.docker.internal:9090` desde el contenedor `lsp-lb` |

```python
class HealthHandler(BaseHTTPRequestHandler):
    def do_GET(self):
        instances = get_live_instances()
        body = {"status": "ok" if instances else "degraded", ...}
        self.send_response(200)
```

## Sidecar Collab (puerto 9091)

| Aspecto | Detalle |
|---------|---------|
| Archivo | `collab-load-balancer/health_sidecar.py` |
| Fuente | Sondeo HTTP a `localhost:1234/health`, `:1235`, `:1236` |
| Respuesta | `{"status":"ok","alive_instances":M,"dead_instances":D,"instances_alive":[...]}` |
| Nginx | `proxy_pass http://host.docker.internal:9091` desde el contenedor `collab-lb` |
| Caché | 2s TTL en memoria para no saturar las instancias collab |

## SO_REUSEADDR

Ambos sidecars usan un servidor HTTP con `allow_reuse_address = True` para evitar
`[Errno 98] Address already in use` cuando `start-all.sh` los reinicia y el puerto
aún está en `TIME_WAIT`:

```python
class ReuseHTTPServer(HTTPServer):
    allow_reuse_address = True

server = ReuseHTTPServer(("0.0.0.0", PORT), HealthHandler)
```

Además, `start-all.sh` incluye `sudo pkill -f health_sidecar.py` en su función
`stop_previous()` para matar instancias previas antes de arrancar.

---

# 🔧 Balanceador LSP — Diseño del Watcher

El watcher `update_nginx.py` corre en el host y mantiene la configuración de
nginx del contenedor `lsp-lb` sincronizada con las instancias LSP vivas en Redis.

## Ciclo de operación (cada 2s)

```
1. SMEMBERS lsp:instances          → lista de "<ip>:<port>:<pid>"
2. EXISTS lsp:heartbeat:<id>       → filtrar solo instancias con heartbeat vivo (TTL 30s)
3. Si hubo cambios → regenerar nginx.conf → docker exec lsp-lb nginx -t → reload
4. Si 0 instancias por 3 polls → PUBLISH lb:lsp:commands SPAWN
```

## Dummy server para arranque inicial

El archivo `lsp-load-balancer/nginx.conf` incluye un servidor marcador `down`
para que nginx pueda arrancar incluso sin backends reales:

```nginx
upstream lsp_service_backend {
    server 127.0.0.1:1 down;  # dummy — reemplazado por update_nginx.py
}
```

Sin este dummy, nginx rechaza iniciar con `[emerg] no servers are inside upstream`
y el contenedor `lsp-lb` muere inmediatamente. El watcher reemplaza el bloque
por los backends reales en su primer ciclo exitoso.

## Resiliencia: `ensure_nginx_running()`

Si el contenedor `lsp-lb` está caído (por un crash o reinicio del host), el watcher
lo revive antes de intentar validar o recargar la configuración:

```python
def ensure_nginx_running():
    result = subprocess.run(
        ["docker", "inspect", "-f", "{{.State.Running}}", NGINX_CONTAINER],
        capture_output=True, text=True
    )
    if result.stdout.strip() != "true":
        logger.warning("Contenedor %s no está corriendo, iniciando...", NGINX_CONTAINER)
        subprocess.run(["docker", "start", NGINX_CONTAINER], capture_output=True)
        time.sleep(1)
```

---

# 🌐 Frontend — Timeout y Reintentos WebSocket

El servicio `lsp-service.ts` en el frontend gestiona la conexión WebSocket al
multiplexor LSP con tolerancia a fallos.

## Timeout

El timeout de conexión es de **20 segundos** (antes 10s) para tolerar el arranque
de language servers (especialmente `typescript-language-server` que puede requerir
instalación de dependencias).

## Reintentos con backoff

3 intentos con 2 segundos de espera entre cada uno. Tanto el evento `onerror`
como el timeout disparan reintento:

```typescript
private _connectWebSocketAttempt(session: LSPSession, attempt: number): Promise<void> {
    const MAX_ATTEMPTS = 3;
    const RETRY_DELAY_MS = 2000;

    return new Promise<void>((resolve, reject) => {
        const socket = new WebSocket(wsUrl);

        const timeout = setTimeout(() => {
            if (attempt + 1 < MAX_ATTEMPTS) {
                setTimeout(() => this._connectWebSocketAttempt(session, attempt + 1)
                    .then(resolve).catch(reject), RETRY_DELAY_MS);
            } else {
                reject(new Error('Timeout conectando al LSP'));
            }
        }, 20000);

        socket.onerror = () => { /* mismo reintento si attempt < MAX_ATTEMPTS */ };
        socket.onopen = () => { /* conexión exitosa, clearTimeout, resolve */ };
    });
}
```

Tiempo máximo efectivo: **3 × 20s = 60s** antes de que el frontend reporte
"Timeout conectando al LSP".
```
