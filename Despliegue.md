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
| **Gabriel** | `10.43.100.88` | **LSP Service** (Primario) |
| **Simon** | `10.43.99.67` | **LSP Service** (Réplica) |
| **Campos** | `10.43.99.20` | **LSP Load Balancer** |

---

## Prerrequisitos de Configuración Inicial

Para que el *Control Node* pueda desplegar correctamente, debe cumplir con los siguientes pasos:

1. **Instalación de herramientas**: Debe tener `ansible` y `sshpass` instalados.
2. **Gestión de variables sensibles**: El archivo `inventory/group_vars/all/vault.yml` guarda contraseñas y otros datos protegidos. Este archivo debe encontrarse **cifrado** utilizando `ansible-vault encrypt`.
3. **Conexiones SSH locales**: Se debe tener acceso por `ssh` a todas las otras instancias especificadas en el inventario.

---

## Ejecución del Despliegue

Puedes realizar el despliegue ejecutando un `ansible-playbook` utilizando la topología detallada en `playbooks/site.yml`. Debido a la encriptación por bóveda de Ansible, siempre se requiere proporcionar la contraseña del *Vault*.

### Comandos de Uso Frecuente:

- **Despliegue General**: Instala y actualiza todos los servicios de la arquitectura en todos los nodos.
  ```bash
  ansible-playbook playbooks/site.yml --ask-vault-pass
  ```
- **Simulación (Dry-Run)**: Verifica el estado del inventario para conocer los cambios que ocurrirían sin aplicarlos.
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

---

## Monitoreo de Salud de la Infraestructura

Una vez el despliegue es exitoso, los servicios deberían quedar expuestos localmente dentro de cada máquina o al exterior. Una revisión rápida vía `curl` permite confirmar que el servidor está online:

- **Backend:** `curl http://10.43.98.3:8000/api/` <br/>
- **API Gateway:** `curl http://10.43.98.3:8080/api/` <br/>
- **Frontend:** `curl http://10.43.98.3:4200` <br/>
- **Servicios Colaborativos:** `curl http://10.43.98.3:8083/health` (Balancer) <br/>
- **Servicios de Ejecución (Code-Exec):** `curl http://10.43.99.41:8081` <br/>
- **LSP Load Balancer:** `curl http://10.43.99.20:8085/health` <br/>

## Troubleshooting

Si ocurre algún error en un servicio en particular, Ansible gestiona los servicios principalmente utilizando el motor **Systemd**. Se puede confirmar el historial a través de `journalctl` (por ejemplo: `sudo journalctl -u extra-backend -f`) o a través de los *Docker logs* (cuando Ansible encapsula la aplicación en contenedores). Y los reinicios se gestionan normalmente usando `sudo systemctl restart <nombre-del-servicio>`.
