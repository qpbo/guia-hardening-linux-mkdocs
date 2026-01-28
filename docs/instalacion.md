# Instalación y Requisitos Previos

## 🖥️ Requisitos del Sistema

Antes de comenzar con la implementación de medidas de hardening, asegúrate de cumplir con los siguientes requisitos:

| Componente | Requisito Mínimo | Recomendado |
|------------|------------------|-------------|
| **Sistema Operativo** | Ubuntu 20.04 LTS | Ubuntu 22.04 LTS o superior |
| **RAM** | 1 GB | 2 GB o más |
| **Almacenamiento** | 10 GB libres | 20 GB o más |
| **Acceso** | Usuario con privilegios `sudo` | Acceso root temporal |
| **Conectividad** | Conexión a Internet activa | Ancho de banda estable |

!!! warning "Advertencia de Producción"
    **Nunca apliques configuraciones de seguridad directamente en servidores de producción sin haberlas probado previamente.** Utiliza un entorno de pruebas (VM, contenedor Docker, o servidor de desarrollo).

---

## 🔐 Acceso al Servidor

### Conexión SSH Inicial

Si estás trabajando con un servidor remoto, conéctate mediante SSH:

```bash
ssh usuario@direccion_ip_servidor
```

**Ejemplo:**
```bash
ssh admin@192.168.1.100
```

!!! tip "Buena Práctica"
    Si es la primera conexión, verifica la huella digital del servidor (fingerprint) para evitar ataques de tipo Man-in-the-Middle (MITM).

---

## 📦 Actualización del Sistema

El **primer paso crítico** en cualquier proceso de hardening es asegurar que el sistema operativo y todos los paquetes instalados estén **actualizados** con los últimos parches de seguridad.

### Paso 1: Actualizar la Lista de Paquetes

Este comando descarga la información de los repositorios para conocer qué actualizaciones están disponibles:

```bash
sudo apt update
```

**Salida esperada:**
```text
Hit:1 http://es.archive.ubuntu.com/ubuntu jammy InRelease
Get:2 http://es.archive.ubuntu.com/ubuntu jammy-updates InRelease [119 kB]
Get:3 http://es.archive.ubuntu.com/ubuntu jammy-security InRelease [110 kB]
Fetched 3,456 kB in 2s (1,234 kB/s)
Reading package lists... Done
Building dependency tree... Done
```

---

### Paso 2: Actualizar Todos los Paquetes Instalados

Una vez actualizada la lista, instala todas las actualizaciones disponibles:

```bash
sudo apt upgrade -y
```

!!! info "Explicación de Opciones"
    - `upgrade`: Actualiza paquetes a sus versiones más recientes.
    - `-y`: Responde automáticamente "yes" a todas las confirmaciones (útil en scripts).

**Salida esperada:**
```text
Reading package lists... Done
Building dependency tree... Done
The following packages will be upgraded:
  libssl3 openssl linux-headers-generic
3 upgraded, 0 newly installed, 0 to remove and 0 not upgraded.
Need to get 15.4 MB of archives.
After this operation, 0 B of additional disk space will be used.
```

---

### Paso 3: Actualización Completa del Sistema (Opcional)

Para actualizaciones más profundas que pueden cambiar dependencias:

```bash
sudo apt full-upgrade -y
```

!!! warning "Atención"
    `full-upgrade` puede **eliminar paquetes obsoletos** si hay conflictos de dependencias. Revisa la lista antes de confirmar en producción.

---

### Paso 4: Eliminar Paquetes Innecesarios

Limpia paquetes que ya no son necesarios (dependencias huérfanas):

```bash
sudo apt autoremove -y
```

Limpia la caché de paquetes descargados:

```bash
sudo apt autoclean
```

---

## 🔄 Actualización del Kernel (Si Aplica)

Si la actualización incluyó una nueva versión del kernel de Linux, **reinicia el servidor** para aplicar los cambios:

```bash
sudo reboot
```

!!! danger "Importante"
    Asegúrate de tener acceso físico o remoto garantizado antes de reiniciar. Si estás en SSH, espera 2-3 minutos y vuelve a conectarte.

**Verificar la versión del kernel activo:**

```bash
uname -r
```

**Salida esperada:**
```text
5.15.0-91-generic
```

---

## 🛠️ Instalación de Herramientas Básicas

Instala herramientas útiles para administración y seguridad:

```bash
sudo apt install -y \
  ufw \
  fail2ban \
  unattended-upgrades \
  vim \
  htop \
  net-tools \
  curl \
  wget
```

### Explicación de Paquetes

| Paquete | Función |
|---------|---------|
| `ufw` | **Firewall simplificado** (Uncomplicated Firewall) |
| `fail2ban` | Protección contra ataques de fuerza bruta SSH |
| `unattended-upgrades` | Actualizaciones de seguridad automáticas |
| `vim` | Editor de texto avanzado para configuraciones |
| `htop` | Monitor de procesos interactivo |
| `net-tools` | Herramientas de red (ifconfig, netstat) |
| `curl` / `wget` | Descarga de archivos desde la terminal |

---

## ✅ Verificación de Instalación

Confirma que los paquetes críticos se instalaron correctamente:

### Verificar UFW (Firewall)

```bash
sudo ufw version
```

**Salida esperada:**
```text
ufw 0.36.1
```

### Verificar Fail2Ban

```bash
sudo systemctl status fail2ban
```

**Salida esperada:**
```text
● fail2ban.service - Fail2Ban Service
     Loaded: loaded (/lib/systemd/system/fail2ban.service; enabled)
     Active: active (running) since Tue 2026-01-28 09:15:30 CET
```

---

## 📝 Configuración de Actualizaciones Automáticas

Habilita actualizaciones de seguridad automáticas para reducir la ventana de exposición a vulnerabilidades:

```bash
sudo dpkg-reconfigure -plow unattended-upgrades
```

Selecciona **"Yes"** cuando se te pregunte si deseas habilitar actualizaciones desatendidas.

**Archivo de configuración:** `/etc/apt/apt.conf.d/50unattended-upgrades`

!!! tip "Recomendación"
    Configura este archivo para **recibir notificaciones por correo** cuando se apliquen actualizaciones automáticas.

---

## 🎯 Resumen del Estado Actual

Al finalizar esta sección, tu servidor debe tener:

- [x] Sistema operativo Ubuntu actualizado completamente
- [x] Kernel actualizado a la última versión
- [x] Paquetes de seguridad (UFW, Fail2Ban) instalados
- [x] Actualizaciones automáticas configuradas
- [x] Herramientas de administración básicas

!!! success "¡Listo para Continuar!"
    Tu sistema Ubuntu está ahora preparado para aplicar configuraciones de hardening. Continúa con la sección **[Uso y Configuración](uso.md)** para implementar el firewall y securizar SSH.

---

## 🔗 Siguiente Paso

[:material-arrow-right: Ir a Uso y Configuración](uso.md){ .md-button .md-button--primary }
