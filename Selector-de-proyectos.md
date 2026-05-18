# Selector de proyectos

Pantalla intermedia post-login donde el usuario elige qué proyecto abrir.

**Ruta:** `/projects`  
**Componentes:** `ProjectSelector`, `ProjectForm`

---

## Flujo

```
Login → /projects → [click en carta] → /editor/:id
                  → [+ Nuevo proyecto] → modal → /editor/:id
```

---

## Componente `ProjectSelector`

### Propósito

Muestra los proyectos del usuario en un grid de cartas. Cada carta contiene:
- Nombre, lenguaje (badge), descripción
- Número de archivos
- Botón "Ver colaboradores" → abre overlay de detalle
- Botón × para eliminar (visible al hover, con confirmación)

### Estados

| Estado | Vista |
|---|---|
| `loading` | "Cargando proyectos..." |
| `error` | Mensaje de error en rojo |
| `projects.length === 0` | "No tienes proyectos aún" + botón crear |
| `projects.length > 0` | Grid de cartas |

### Propiedades y métodos clave

```typescript
projects: ProjectCard[]          // lista de proyectos
loading: boolean                 // true mientras carga
selectedProject: ProjectCard     // proyecto abierto en overlay de detalle
detailCollaborators: CollaboratorInfo[]  // lista de colaboradores (activos + inactivos)
showForm: boolean                // true → modal de creación visible

openDetail(project, event)       // abre overlay con detalle de colaboradores
closeDetail()                    // cierra overlay
openProject(projectId)           // navega a /editor/:id
deleteProject(project, event)    // elimina con confirm()
onProjectCreated(projectId)      // callback del modal → cierra y navega al editor
onFormCancelled()                // callback del modal → cierra sin acción
logout()                         // cierra sesión → /auth
```

### Endpoints consumidos

| Método | Endpoint | Uso |
|---|---|---|
| GET | `/api/projects/` | Carga inicial (scoped al usuario) |
| GET | `/api/projects/{id}/collaborators/` | Overlay de detalle |
| DELETE | `/api/projects/{id}/` | Eliminar proyecto |

---

## Componente `ProjectForm` (modal)

### Propósito

Modal para crear un proyecto con colaboradores. Se abre al presionar "+ Nuevo proyecto".

### Formulario

| Campo | Tipo | Validación |
|---|---|---|
| Nombre | `input text` | Requerido, máx 255 chars |
| Descripción | `textarea` | Opcional |
| Lenguaje | `radio` (C++, Python, TypeScript) | Requerido, default C++ |
| Colaboradores | Búsqueda asíncrona + pills | Máximo 4 |

### Selector de colaboradores

- Input de texto con búsqueda debounced
- Llama a `GET /api/auth/search/?q=...` (mín 2 caracteres)
- Resultados en dropdown debajo del input
- Click en resultado → se agrega como pill con botón ×
- Máximo 4 colaboradores; input se deshabilita al llegar al límite

### Propiedades y métodos clave

```typescript
nombre: string                     // nombre del proyecto
descripcion: string                // descripción
lenguaje: 'CPP' | 'PYTHON' | 'TYPESCRIPT'
colaboradores: UserSuggestion[]    // usuarios seleccionados (pills)
searchQuery: string                // texto de búsqueda
suggestions: UserSuggestion[]      // resultados del dropdown

addColaborador(user)               // agrega usuario a la lista de pills
removeColaborador(userId)          // quita usuario de la lista
onSearchInput()                    // búsqueda asíncrona debounced
create()                           // POST /api/projects/ con colaboradores
cancel()                           // cierra modal sin crear
```

### Endpoints consumidos

| Método | Endpoint | Uso |
|---|---|---|
| POST | `/api/projects/` | Crear proyecto con `colaboradores: [id, ...]` |
| GET | `/api/auth/search/?q=...` | Búsqueda de usuarios |
