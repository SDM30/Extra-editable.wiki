# Editor

Editor de código colaborativo con CodeMirror 6, LSP y sincronización en tiempo real vía Hocuspocus/Yjs.

**Ruta:** `/editor/:projectId`  
**Componente:** `Editor`

---

## Funcionalidades del editor

### Gestión de archivos

| Acción | UI | Comportamiento |
|---|---|---|
| **Crear** | Botón "+ Nuevo" en sidebar | Genera nombre único con extensión según lenguaje del proyecto |
| **Renombrar** | Botón ✎ (hover) → input inline | Enter/Blur guarda, Escape cancela. Valida nombre único y extensión |
| **Eliminar** | Botón × (hover) → `confirm()` | Si era el archivo activo, selecciona el primero restante. Si era el último, proyecto queda vacío |

### Proyecto vacío

Si un proyecto no tiene archivos, el editor muestra un mensaje "No hay archivos en este proyecto. Use '+ Nuevo' para crear uno." Ya no se auto-crea un archivo default al abrir un proyecto sin archivos.

### Colaboración en tiempo real

- Conexión WebSocket a `ws://localhost:8083` vía Hocuspocus provider v2
- Sincronización de documentos Yjs entre colaboradores
- Awareness: muestra cursores y nombres de colaboradores conectados
- Lista de archivos se actualiza automáticamente cuando un peer crea/renombra/elimina

### Header

- **Selector de lenguaje**: bloqueado al cargar un proyecto real (el lenguaje es propiedad del proyecto). Solo editable en modo fallback.
- **Selector de tema**: light, dark, One Dark, Dracula, Solarized, Nord, Kimbie
- **Run**: ejecuta el código en el servicio de ejecución
- **Salir**: cierra sesión colaborativa y redirige a `/auth`

---

## Propiedades y métodos clave

```typescript
// Estado del editor
projects: WorkspaceProyecto[]     // proyectos cargados
selectedProjectId: number         // proyecto activo
selectedArchivoId: number         // archivo activo
fallbackMode: boolean             // true si el backend no responde
languageDisabled: boolean         // true si hay proyecto real cargado

// Gestión de archivos
createFileInSelectedProject()     // POST /api/.../archivos/ → crea y notifica peers
startRename(archivo)              // activa modo inline-rename
cancelRename()                    // cancela edición inline
commitRename(archivoId)           // PATCH nombre → notifica peers
deleteArchivo(archivoId)          // DELETE → notifica peers

// Rename: propiedades de estado
renamingArchivoId: number | null  // archivo en modo edición
renamingName: string              // valor del input inline

// Colaboración
selectProject(projectId)          // carga proyecto, conecta collab, observa Y.Array('files')
selectArchivo(archivoId)          // cambia archivo activo, conecta room específico

// Sesión
onLogout()                        // guarda estado, desconecta collab, logout
```

## Flujo de carga

1. Lee `projectId` de la ruta (`/editor/:projectId`)
2. Si no hay `projectId` → redirige a `/projects`
3. `GET /api/projects/{id}/` → carga proyecto con archivos
4. Si falla → modo fallback local
5. Conecta WebSocket al room del proyecto y del archivo seleccionado
