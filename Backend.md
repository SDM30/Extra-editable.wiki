# Backend — Documentación de estructura

## Arquitectura general del sistema

Extra-editable es una plataforma colaborativa de edición de código para **Python, C++ y TypeScript**. La pila completa consiste en:

| Componente | Tecnología | Puerto |
|---|---|---|
| **Frontend** | Angular 21 | 4200 |
| **Backend (REST API)** | Django 4.2 + Django REST Framework | 8000 |
| **Base de datos** | PostgreSQL (producción) / SQLite (desarrollo) | 5432 |
| **API Gateway** | Nginx (Docker) | 8080 |
| **Servicio colaborativo** | Hocuspocus/Yjs (Node.js) | 1234, 1235, 1236 |
| **Balanceador colaborativo** | Nginx (Docker) | 8083 |
| **Ejecución de código** | FastAPI (Docker) | 8081 |
| **Servicio LSP** | FastAPI (Python) | 8135 |
| **Balanceador LSP** | Nginx (Docker) | 8085 |

---

## Estructura de directorios

```
backend/
├── manage.py                    # Punto de entrada de Django
├── requirements.txt             # Dependencias Python
├── .env                         # Variables de entorno (gitignored)
├── .env.example                 # Plantilla para .env
├── config/                      # Configuración del proyecto Django
│   ├── settings.py              # Configuración principal
│   ├── urls.py                  # Enrutamiento raíz
│   └── wsgi.py                  # Entrada WSGI
├── users/                       # App Django: autenticación y usuarios
│   ├── models.py                # Modelo User personalizado
│   ├── views.py                 # Vistas: registro, perfil, CRUD de usuarios
│   ├── urls.py                  # Rutas de autenticación y usuarios
│   ├── serializers.py           # Serializadores de usuario
│   ├── permissions.py           # IsAdmin, IsOwnerOrAdmin
│   └── management/commands/
│       └── seed.py              # Comando seed: crea usuarios iniciales
├── projects/                    # App Django: proyectos y archivos
│   ├── models.py                # Proyecto, Archivo, CollabSession
│   ├── views.py                 # ProyectoViewSet, ArchivoViewSet, ValidateCollabTokenView
│   ├── urls.py                  # Rutas anidadas para proyectos/archivos
│   ├── serializers.py           # Serializadores con validación de extensión
│   ├── permissions.py           # IsProjectOwner
│   └── migrations/
│       └── 0001_initial.py      # Migración inicial (managed=False)
├── db/
│   └── esquema.sql              # Esquema de referencia para PostgreSQL
└── scripts/
    └── dump_sqlite_utf8.py      # Utilidad: exportar SQLite a JSON UTF-8
```

---

## Apps de Django y su propósito

### `config` — Configuración del proyecto

- **Propósito:** Configuración estándar de Django (settings, URLs, WSGI).
- **Configuraciones clave en `settings.py`:**
  - Autenticación JWT vía `djangorestframework-simplejwt` (tokens de acceso: 1 hora, refresh: 7 días)
  - CORS para el servidor de desarrollo Angular (`http://localhost:4200`)
  - Base de datos: SQLite por defecto, PostgreSQL mediante variables de entorno
  - Integración colaborativa: `DEFAULT_MAX_COLLAB_USERS=4`, `DEFAULT_COLLAB_SESSION_TIMEOUT_SECONDS=60s`, `COLLAB_JWT_SECRET`
  - Paginación DRF: 20 elementos por página
  - `AUTH_USER_MODEL = 'users.User'` (modelo de usuario personalizado)
  - Idioma: español/Colombia (`es-co`), zona horaria: `America/Bogota`

### `users` — Autenticación y gestión de usuarios

- **Propósito:** Modelo de usuario personalizado con roles, registro, inicio de sesión y CRUD administrativo.
- **Modelo:** `User(AbstractUser)` con campos `nombre`, `bio`, `rol` (`USUARIO`/`ADMIN`), `email` (único).

### `projects` — Gestión de proyectos y archivos

- **Propósito:** Lógica de negocio principal — proyectos, archivos y sesiones de colaboración en tiempo real.
- **Modelos:** `Proyecto`, `Archivo`, `CollabSession`.

---

## Modelos y relaciones

### `User` (`users.models`)

```
User (hereda de AbstractUser)
├── id: BigAutoField (PK)
├── username: CharField(150, único)
├── password: CharField(128)
├── email: EmailField(254, único, obligatorio)
├── nombre: CharField(255)
├── bio: TextField(500)
├── rol: CharField(10, choices=[USUARIO, ADMIN], default=USUARIO)
├── is_active: BooleanField
├── is_staff: BooleanField
├── is_superuser: BooleanField
├── date_joined: DateTimeField
└── last_login: DateTimeField
```

**Propiedad:** `is_admin` → `self.rol == Role.ADMIN`

### `Proyecto` (`projects.models`)

```
Proyecto
├── id: BigAutoField (PK)
├── nombre: CharField(255)
├── descripcion: TextField
├── fecha_creacion: DateTimeField (auto_now_add, db_column='fechaCreacion')
├── lenguaje: CharField(10, choices=[CPP, PYTHON, TYPESCRIPT])
├── usuario: ForeignKey → User (CASCADE, related_name='proyectos')  ← DUEÑO
└── Meta: db_table='projects_proyecto', managed=False
```

**Relaciones:**
- `Proyecto.usuario` → `User` (varios-a-uno: un usuario puede tener varios proyectos)
- `Proyecto.archivos` → `Archivo` (FK inversa, uno-a-varios)
- `Proyecto.collab_sessions` → `CollabSession` (FK inversa, uno-a-varios)

### `Archivo` (`projects.models`)

```
Archivo
├── id: BigAutoField (PK)
├── nombre: CharField(255)
├── contenido: TextField
├── proyecto: ForeignKey → Proyecto (CASCADE, related_name='archivos')
├── fecha_creacion: DateTimeField (auto_now_add, db_column='fechaCreacion')
├── fecha_actualizacion: DateTimeField (auto_now, db_column='fechaActualizacion')
└── Meta: db_table='projects_archivo', unique_together=('proyecto','nombre'), managed=False
```

**Restricción única:** No puede haber dos archivos con el mismo nombre dentro del mismo proyecto.

### `CollabSession` (`projects.models`)

```
CollabSession
├── id: BigAutoField (PK)
├── proyecto: ForeignKey → Proyecto (CASCADE)
├── usuario: ForeignKey → User (SET_NULL, nullable)
├── token: CharField(512) — JWT para autenticación WebSocket
├── last_seen: DateTimeField (auto_now) — heartbeat de actividad
└── Meta: ordering=['-last_seen']
```

### `ProyectoColaborador` (`projects.models`)

```
ProyectoColaborador
├── id: BigAutoField (PK)
├── proyecto: ForeignKey → Proyecto (CASCADE, related_name='colaboraciones')
├── usuario: ForeignKey → User (CASCADE, related_name='colaboraciones')
├── fecha_agregado: DateTimeField (auto_now_add)
└── Meta: db_table='proyecto_colaboradores', unique_together=('proyecto','usuario'), managed=False
```

Registra qué usuarios pueden colaborar en un proyecto. Creado al especificar `colaboradores` en `POST /api/projects/`. Usado por `IsProjectOwner` y `collab_join` para verificar acceso.

### Diagrama de relaciones

```
usuarios (1) ────< (N) proyectos ────< (N) archivos
    │                    │
    │                    ├──< (N) proyecto_colaboradores
    │                    └──< (N) collab_sessions
    │
    └──< (N) proyecto_colaboradores (vía usuario)
    └──< (N) collab_sessions (vía usuario)
```

### Nota sobre `managed = False`

Los modelos `Proyecto` y `Archivo` usan `managed = False`, lo que significa que Django **no gestiona el esquema** de estas tablas. Las tablas deben crearse externamente (vía SQL o migración manual). Los valores `db_table` y `db_column` mapean nombres snake_case de Django a nombres camelCase de la base de datos (ej: `fecha_creacion` → `fechaCreacion`).

---

## Endpoints de la API

### Enrutamiento raíz (`config/urls.py`)

```
/admin/              → Django admin
/api/auth/           → users.urls
/api/                → projects.urls
```

### Autenticación (`/api/auth/`)

| Método | Endpoint | Vista | Autenticación | Descripción |
|---|---|---|---|---|
| POST | `/api/auth/register/` | `RegisterView` | No | Registra un nuevo usuario (rol=USUARIO) |
| POST | `/api/auth/login/` | `TokenObtainPairView` | No | Obtiene tokens JWT (access + refresh) |
| POST | `/api/auth/refresh/` | `TokenRefreshView` | No | Refresca un token de acceso expirado |
| GET | `/api/auth/me/` | `me` | Sí | Perfil del usuario autenticado |
| GET | `/api/auth/usuarios/` | `UserViewSet.list` | Admin | Lista todos los usuarios |
| POST | `/api/auth/usuarios/` | `UserViewSet.create` | Admin | Crea un usuario |
| GET | `/api/auth/usuarios/{id}/` | `UserViewSet.retrieve` | Admin | Detalle de usuario |
| PUT | `/api/auth/usuarios/{id}/` | `UserViewSet.update` | Admin | Actualización completa |
| PATCH | `/api/auth/usuarios/{id}/` | `UserViewSet.partial_update` | Admin | Actualización parcial |
| DELETE | `/api/auth/usuarios/{id}/` | `UserViewSet.destroy` | Admin | Elimina usuario |
| GET | `/api/auth/search/?q=...` | `search_usuarios` | Sí | Busca usuarios por username/email (mín 2 chars) |

### Proyectos (`/api/projects/`)

| Método | Endpoint | Vista | Autenticación | Permiso | Descripción |
|---|---|---|---|---|---|
| GET | `/api/projects/` | `list` | Sí | IsAuthenticated | Lista proyectos del usuario actual y compartidos con él |
| POST | `/api/projects/` | `create` | Sí | IsAuthenticated | Crea proyecto. Body: `{nombre, descripcion, lenguaje, colaboradores?: [id]}` |
| GET | `/api/projects/{id}/` | `retrieve` | Sí | IsAuthenticated | Detalle del proyecto (incluye archivos) |
| PUT | `/api/projects/{id}/` | `update` | Sí | IsProjectOwner | Actualización completa (dueño o colaborador) |
| PATCH | `/api/projects/{id}/` | `partial_update` | Sí | IsProjectOwner | Actualización parcial (dueño o colaborador) |
| DELETE | `/api/projects/{id}/` | `destroy` | Sí | IsProjectOwner | Elimina proyecto y todos sus archivos |
| POST | `/api/projects/{id}/collab/join/` | `collab_join` | Sí | IsAuthenticated | Unirse a sesión colaborativa. Verifica acceso (dueño o colaborador). Retorna JWT |
| GET | `/api/projects/{id}/collaborators/` | `collaborators` | Sí | IsAuthenticated | Lista colaboradores permanentes + activos, con campo `activo` |
| GET | `/api/projects/validate-collab-token/` | `ValidateCollabTokenView` | No | AllowAny | Valida JWT colaborativo |

### Archivos — anidados bajo proyectos (`/api/projects/{proyecto_pk}/archivos/`)

| Método | Endpoint | Vista | Autenticación | Permiso | Descripción |
|---|---|---|---|---|---|
| GET | `.../archivos/` | `list` | Sí | IsAuthenticated | Lista archivos del proyecto |
| POST | `.../archivos/` | `create` | Sí | IsAuthenticated | Crea archivo (valida extensión vs lenguaje) |
| GET | `.../archivos/{id}/` | `retrieve` | Sí | IsAuthenticated | Detalle del archivo |
| PUT | `.../archivos/{id}/` | `update` | Sí | IsProjectOwner | Actualización completa |
| PATCH | `.../archivos/{id}/` | `partial_update` | Sí | IsProjectOwner | Actualización parcial (ej: renombrar) |
| DELETE | `.../archivos/{id}/` | `destroy` | Sí | IsProjectOwner | Elimina archivo |

---

## Lógica de negocio clave

### Flujo de autenticación

1. Los usuarios se registran con `username`, `email`, `password`, `nombre` (rol = USUARIO).
2. El login retorna token JWT de acceso (1 hora) y refresh (7 días).
3. Todos los endpoints excepto `register`, `login`, `refresh` y `validate-collab-token` requieren `IsAuthenticated`.
4. Los endpoints de administración (`/api/auth/usuarios/`) requieren el permiso `IsAdmin` (`user.rol == ADMIN`).

### Validación de extensión de archivo (`serializers.py`)

El método `ArchivoSerializer.validate_nombre()` fuerza que las extensiones de archivo coincidan con el lenguaje del proyecto:

| Lenguaje del proyecto | Extensiones permitidas |
|---|---|
| **CPP** | `.cpp`, `.hpp`, `.h`, `.c`, `.cc`, `.cxx` |
| **PYTHON** | `.py`, `.pyw` |
| **TYPESCRIPT** | `.ts`, `.tsx` |

También impide renombrar un archivo a un nombre que ya existe en el mismo proyecto (búsqueda case-insensitive).

### Propiedad de proyecto (`permissions.py`)

- `IsProjectOwner`: las operaciones de **lectura** (GET/HEAD/OPTIONS) son permitidas para cualquier usuario autenticado.
- Las operaciones de **escritura** (PUT/PATCH/DELETE) requieren que `proyecto.usuario == request.user`.
- Para objetos `Archivo`, el permiso navega `obj.proyecto.usuario` para verificar propiedad.

### Flujo de colaboración

1. **Unirse a sesión:** `POST /api/projects/{id}/collab/join/` (opcionalmente con `archivo_id` en el cuerpo).
2. **Límite de capacidad:** Máximo `DEFAULT_MAX_COLLAB_USERS` (4 por defecto) sesiones activas por proyecto. Las sesiones expiran tras `DEFAULT_COLLAB_SESSION_TIMEOUT_SECONDS` (60s) de inactividad.
3. **Generación de token:** El backend crea/actualiza un `CollabSession`, genera un JWT con payload `{sub, room, username, exp}`, firmado con `COLLAB_JWT_SECRET`.
4. **Formato de sala:** `project:{proyecto_id}` o `project:{proyecto_id}:archivo:{archivo_id}` si es específico de archivo.
5. **Validación de token:** `GET /api/projects/validate-collab-token/` es llamado por el API Gateway (Nginx) para verificar el token colaborativo antes de enrutar conexiones WebSocket. Retorna headers `X-Auth-User-Id`, `X-Auth-Username`, `X-Auth-Room`.
6. **Listado de colaboradores:** `GET /api/projects/{id}/collaborators/` retorna todos los colaboradores con indicador `activo` (activo si `last_seen` < 60s).

### Mapeo camelCase en la API

La API usa `camelCase` en las respuestas JSON (ej: `fechaCreacion`, `fechaActualizacion`) mientras que los modelos Django usan `snake_case` internamente (ej: `fecha_creacion`, `fecha_actualizacion`). Esto se maneja mediante declaraciones explícitas con `source=` en los serializadores:

```python
fechaCreacion = serializers.DateTimeField(source='fecha_creacion', read_only=True)
fechaActualizacion = serializers.DateTimeField(source='fecha_actualizacion', read_only=True)
```

---

## Datos semilla (`seed`)

Ejecutar con: `python manage.py seed` o `python manage.py seed --force`

| Flag | Efecto |
|---|---|
| *(sin flag)* | Crea solo usuarios que no existen. Los existentes se saltan |
| `--force` | Crea nuevos usuarios y resetea el password de los existentes al valor por defecto |

Crea 7 usuarios iniciales:

| Usuario | Rol | Contraseña |
|---|---|---|
| admin1 | ADMIN | Admin1234! |
| david | USUARIO | User1234! |
| samuel | USUARIO | User1234! |
| santiago | USUARIO | User1234! |
| simon | USUARIO | User1234! |
| melissa | USUARIO | User1234! |
| gabriel | USUARIO | User1234! |

El administrador también recibe `is_staff=True` e `is_superuser=True` para acceder al panel de administración de Django.

---

## Dependencias (`requirements.txt`)

| Paquete | Propósito |
|---|---|
| **Django** 4.2 | Framework web |
| **djangorestframework** 3.14 | API REST |
| **djangorestframework-simplejwt** 5.3 | Autenticación JWT |
| **django-cors-headers** 4.3 | Soporte CORS |
| **python-decouple** 3.8 | Variables de entorno |
| **psycopg2-binary** 2.9 | Adaptador PostgreSQL |
| **drf-nested-routers** 0.93 | Rutas anidadas (projects/{id}/archivos/) |
| **PyJWT** 2.8 | Codificación/decodificación JWT |
| **psycopg** >=3.2 | Adaptador PostgreSQL moderno |

---

## Comandos de gestión

| Comando | Archivo | Descripción |
|---|---|---|
| `seed` | `users/management/commands/seed.py` | Crea 5 usuarios iniciales en la base de datos |

**Script de utilidad:** `scripts/dump_sqlite_utf8.py` — Exporta datos SQLite como JSON UTF-8 usando `manage.py dumpdata`.
