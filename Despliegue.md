# Componente de Despliegue con Ansible

Este componente centraliza la gestión y automatización del despliegue del sistema Extra-editable a través de múltiples máquinas virtuales. Utiliza **Ansible** para aprovisionar, configurar y desplegar de manera unificada y coherente cada uno de los servicios.

## Propósito y Funcionalidad

El componente permite:
1. **Automatizar** la instalación de dependencias, entornos, y servicios (Node.js, Docker, Python, etc.) en cada nodo.
2. **Estandarizar** las configuraciones a través de plantillas (Jinja2) y variables definidas.
3. **Desplegar centralizadamente** desde un "Control Node", simplificando el proceso de actualización del proyecto entero o de un único microservicio.
4. **Administrar secretos** (como contraseñas o tokens) de forma segura con `ansible-vault`.

## Arquitectura de Distribución

El despliegue está diseñado de acuerdo a la siguiente distribución de máquinas virtuales, definidos en el archivo de inventario:

| Máquina (Nodo) | IP | Responsabilidad / Servicios |
| -------------- | -- | --------------------------- |
| **Samuel** | `10.43.99.252` | **Control Node** (Ejecuta Ansible, sin servicios directos) |
| **David** | `10.43.98.3` | **Backend**, **Frontend**, **API Gateway**, **Collab LB**, **PostgreSQL** |
| **Melissa** | `10.43.100.126` | **Collab Service** (3 instancias) |
| **Chitiva** | `10.43.99.41` | **Code Execution Service** |
| **Gabriel** | `10.43.100.88` | **LSP Service** (Primario) + **Redis compartido** |
| **Simon** | `10.43.99.67` | **LSP Service** (Réplica) |
| **Campos** | `10.43.99.20` | **LSP Load Balancer** (nginx + watcher) |

---

## Estructura del repo

```
ansible/
├── ansible.cfg                       ← config global (timeouts, plugins)
├── inventory/
│   ├── hosts.yml                     ← IPs, usuarios, contraseñas (vault)
│   └── group_vars/all/
│       ├── main.yml                  ← variables globales (puertos, hosts)
│       └── vault.yml                 ← secretos cifrados (vault password)
├── playbooks/
│   └── site.yml                      ← orquestador maestro (13 plays)
└── roles/                            ← un rol por servicio
    ├── common/        backend/       collab/       collab_lb/
    ├── code_execution/ docker/       frontend/     gateway/
    ├── lsp_balancer/  lsp_service/   nodejs/       postgres/
    └── python/
```

Cada rol sigue el layout estándar de Ansible: `tasks/main.yml`, `templates/*.j2`, `handlers/main.yml`.

---

## Orden de ejecución del playbook

`playbooks/site.yml` ejecuta 13 plays en este orden (no es alfabético, importa la dependencia):

| # | Play | Hosts | Por qué este orden |
|---|------|-------|--------------------|
| 1 | common | todos | clona repo + paquetes base; antes de cualquier otra cosa |
| 2 | docker | nodos con contenedores | requerido antes de cualquier `docker build` o `docker run` |
| 3 | nodejs | nodos con Node | requerido para frontend, collab, code-exec |
| 4 | python | David, Campos | requerido para backend (venv) y watcher LSP |
| 5 | postgres | David | requerido antes de backend (migrations) y collab (persistencia) |
| 6 | backend | David | el collab y el gateway dependen de su API |
| 7 | collab | Melissa | depende de Postgres (escribe documentos compartidos) |
| 8 | collab_lb | David | depende de las 3 instancias collab estando arriba |
| 9 | code_execution | Chitiva | independiente del resto |
| 10 | lsp_service | Gabriel, Simon | levanta Redis compartido (en Gabriel) y language-service |
| 11 | lsp_balancer | Campos | depende de que Redis exista para que el watcher arranque |
| 12 | gateway | David | último entre los proxies — proxea a todo lo de arriba |
| 13 | frontend | David | último porque las URLs en `enviroment.ts` apuntan al gateway |

---

## Flujo de cambios — IMPORTANTE

El `deploy.sh` y el rol `common` **clonan el repo desde GitHub** (`branch: dev`) en `/opt/extra-editable` de cada VM. Esto significa:

> **Cualquier cambio local al repo debe hacer `git push` ANTES de re-correr el deploy.** Si no se hace push, las VMs siguen con el código viejo del remoto.

Flujo típico de cambio:

```bash
# 1. Editar archivos localmente (en la máquina de desarrollo)
vim ansible/roles/backend/templates/backend.env.j2

# 2. Commit + push a la rama ansible
git add ansible/
git commit -m "fix: corregir variable X en backend"
git push origin ansible

# 3. Desde Samuel: re-correr el deploy
ssh estudiante@10.43.99.252
cd /opt/extra-editable
bash deploy.sh
```

El `deploy.sh` hace `git fetch + reset --hard origin/dev` en cada VM, así que sobrescribe cualquier modificación local. **No editar archivos directamente en las VMs**, se pierden al siguiente deploy.

---

## Prerrequisitos de Configuración Inicial

Para que el *Control Node* pueda desplegar correctamente:

1. **Instalación de herramientas**: `ansible` y `sshpass` instalados en Samuel.
2. **Vault cifrado**: `inventory/group_vars/all/vault.yml` cifrado con `ansible-vault encrypt`.
3. **Conexión SSH**: acceso por SSH (con `sshpass`) a las 6 VMs del inventario.

### Gestión del vault

```bash
# Cifrar la primera vez (texto plano → cifrado)
ansible-vault encrypt inventory/group_vars/all/vault.yml

# Ver contenido
ansible-vault view inventory/group_vars/all/vault.yml --ask-vault-pass

# Editar contenido sin descifrar a disco
ansible-vault edit inventory/group_vars/all/vault.yml --ask-vault-pass
```

---

## Ejecución del Despliegue

### Comandos de Uso Frecuente:

- **Despliegue General**:
  ```bash
  ansible-playbook playbooks/site.yml --ask-vault-pass
  ```
- **Simulación (Dry-Run)**:
  ```bash
  ansible-playbook playbooks/site.yml --check --ask-vault-pass
  ```
- **Despliegue Específico por Componente (Tag)**:
  ```bash
  ansible-playbook playbooks/site.yml --tags backend --ask-vault-pass
  ```
- **Despliegue Específico por Nodo (Limit)**:
  ```bash
  ansible-playbook playbooks/site.yml --limit lsp_servers --ask-vault-pass
  ```
- **Despliegue de una sola corrida (one-shot)**: el script `deploy.sh` instala Ansible (si falta), sincroniza el repo y corre el playbook completo. Útil cuando se hace pull-and-deploy desde cero.

### Idempotencia y advertencias

El playbook está diseñado para correrse muchas veces sin romper. **Excepciones**:

- El rol `postgres` **borra y recrea** la base de datos (`DROP DATABASE IF EXISTS`). Cada deploy del rol `postgres` pierde datos. Si se quiere preservar datos, correr el playbook con `--skip-tags postgres` o limitarse a roles específicos.
- El rol `frontend` reinicia `ng serve`, lo que cierra cualquier sesión activa durante 15–30 segundos.

---

## Acceso a la app desde un portátil (vía túnel SOCKS)

La app vive en la subred del laboratorio (10.43.x.x). Desde un portátil sólo se accede vía túnel SSH a Samuel.

**Paso 1 — Abrir el túnel SOCKS** (déjalo corriendo):

```bash
ssh -D 1080 -N estudiante@10.43.99.252
```

**Paso 2 — Abrir Chrome con perfil aislado** apuntando al proxy:

Windows:
```cmd
"C:\Program Files\Google\Chrome\Application\chrome.exe" --user-data-dir="%TEMP%\uni-chrome" --proxy-server="socks5://127.0.0.1:1080"
```

macOS:
```bash
/Applications/Google\ Chrome.app/Contents/MacOS/Google\ Chrome --user-data-dir="/tmp/uni-chrome" --proxy-server="socks5://127.0.0.1:1080"
```

Linux:
```bash
google-chrome --user-data-dir="/tmp/uni-chrome" --proxy-server="socks5://127.0.0.1:1080"
```

**Paso 3 — Navegar a:**
```
http://10.43.98.3:4200
```

---

## Monitoreo de Salud de la Infraestructura

### Healthchecks básicos (HTTP)

- **Backend:** `curl http://10.43.98.3:8000/api/`
- **API Gateway:** `curl http://10.43.98.3:8080/api/`
- **Frontend:** `curl http://10.43.98.3:4200`
- **Collab LB:** `curl http://10.43.98.3:8083/health`
- **Code Execution:** `curl http://10.43.99.41:8081/health`
- **LSP nodos:** `curl http://10.43.100.88:8135/health` y `http://10.43.99.67:8135/health`
- **LSP Load Balancer:** `curl http://10.43.99.20:8085/health`

### Healthchecks de camino completo (estado real del sistema)

```bash
# ¿Las instancias LSP están registradas en Redis con IPs reales?
ssh estudiante@10.43.100.88 "docker exec redis-lsp redis-cli SMEMBERS lsp:instances"
# Esperado: "10.43.100.88:8135:<pid>" y "10.43.99.67:8135:<pid>"
# Si aparece "172.x.x.x:..." → el hack del hostname no funcionó

# ¿El watcher de Campos escribió el nginx.conf con backends reales?
ssh estudiante@10.43.99.20 "grep 'server 10\\.' /opt/extra-editable/lsp-load-balancer/nginx.conf"
# Esperado: 2 líneas con server 10.43.100.88:8135 y server 10.43.99.67:8135

# ¿Postgres acepta conexiones desde Melissa?
ssh estudiante@10.43.100.126 "psql -h 10.43.98.3 -U extrauser -d extra_editable -c 'SELECT 1;'"

# ¿El collab está persistiendo documentos en Postgres (no en JSON local)?
ssh estudiante@10.43.98.3 "sudo -u postgres psql -d extra_editable -c 'SELECT count(*) FROM collab_documents;'"
```

---

## Troubleshooting

Si ocurre algún error en un servicio en particular, Ansible gestiona los servicios principalmente utilizando el motor **Systemd**.

### Ver logs

```bash
sudo journalctl -u extra-backend -f         # Backend (David)
sudo journalctl -u extra-frontend -f        # Frontend (David)
sudo journalctl -u extra-collab@1234 -f     # Collab instancia 1 (Melissa)
sudo journalctl -u extra-code-exec -f       # Code Execution (Chitiva)
sudo journalctl -u lsp-watcher -f           # Watcher LSP (Campos)
sudo journalctl -u lsp-nginx -f             # nginx LSP (Campos)
docker logs api-gateway -f                  # API Gateway (David)
docker logs collab-lb -f                    # Collab LB (David)
docker logs -f $(docker ps -q --filter "label=lsp.component=language-service")  # language-service
```

### Reiniciar servicios

```bash
sudo systemctl restart extra-backend
sudo systemctl restart extra-collab@1234
docker restart api-gateway
```

---

## Cómo agregar un servicio nuevo

1. Crear el rol en `roles/<nombre>/` (con `tasks/`, `templates/`, `handlers/`).
2. Agregar el host group correspondiente en `inventory/hosts.yml` con la IP del nodo.
3. Definir variables nuevas en `inventory/group_vars/all/main.yml` (puerto, host).
4. Agregar un play nuevo en `playbooks/site.yml` en el orden correcto (después de sus dependencias).
5. Si necesita secretos: agregarlos en `vault.yml` cifrado.
6. `git push` y correr el deploy completo o limitado por `--tags`.
