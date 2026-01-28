# Uso y Configuración de Seguridad

En esta sección implementaremos las configuraciones de seguridad más críticas para proteger tu servidor Ubuntu: el **firewall UFW** y la **securización del servicio SSH**.

---

## 🔥 Configuración del Firewall con UFW

**UFW (Uncomplicated Firewall)** es una interfaz simplificada para gestionar `iptables`. Permite definir reglas de firewall de forma intuitiva.

### Conceptos Básicos del Firewall

Un firewall actúa como una **barrera** entre tu servidor y el mundo exterior, bloqueando conexiones no autorizadas mientras permite el tráfico legítimo.

!!! info "Política por Defecto"
    UFW sigue el principio de **"denegar todo por defecto"**: bloquea todo el tráfico entrante y permite todo el tráfico saliente, excepto lo que explícitamente autoricemos.

---

### Paso 1: Verificar el Estado de UFW

Primero, comprueba si UFW está activo:

```bash
sudo ufw status verbose
```

**Salida si está inactivo:**
```text
Status: inactive
```

---

### Paso 2: Configurar Políticas por Defecto

Establece las reglas predeterminadas (denegar entrante, permitir saliente):

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
```

**Explicación:**
- `deny incoming`: Bloquea todas las conexiones entrantes por defecto.
- `allow outgoing`: Permite que el servidor inicie conexiones hacia Internet.

---

### Paso 3: Permitir SSH (¡CRÍTICO!)

!!! danger "⚠️ ADVERTENCIA CRÍTICA"
    **NUNCA habilites UFW sin permitir primero SSH**, o te quedarás bloqueado fuera del servidor si estás conectado remotamente.

```bash
sudo ufw allow ssh
```

O especifica el puerto manualmente (puerto SSH por defecto es 22):

```bash
sudo ufw allow 22/tcp
```

---

### Paso 4: Habilitar el Firewall

Activa UFW con las reglas configuradas:

```bash
sudo ufw enable
```

**Confirmación:**
```text
Command may disrupt existing ssh connections. Proceed with operation (y|n)? y
Firewall is active and enabled on system startup
```

---

### Paso 5: Verificar Reglas Activas

Comprueba las reglas del firewall:

```bash
sudo ufw status numbered
```

**Salida esperada:**
```text
Status: active

     To                         Action      From
     --                         ------      ----
[ 1] 22/tcp                     ALLOW IN    Anywhere
[ 2] 22/tcp (v6)                ALLOW IN    Anywhere (v6)
```

---

### Reglas Adicionales Comunes

Aquí tienes ejemplos de reglas para servicios habituales:

| Servicio | Puerto | Comando UFW |
|----------|--------|-------------|
| **HTTP** | 80 | `sudo ufw allow 80/tcp` |
| **HTTPS** | 443 | `sudo ufw allow 443/tcp` |
| **MySQL** | 3306 | `sudo ufw allow from 192.168.1.0/24 to any port 3306` |
| **PostgreSQL** | 5432 | `sudo ufw allow 5432/tcp` |
| **DNS** | 53 | `sudo ufw allow 53` |

**Ejemplo para servidor web:**

```bash
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
```

---

### Reglas Avanzadas: Permitir desde IP Específica

Restringe el acceso SSH solo desde tu red local:

```bash
sudo ufw delete allow 22/tcp
sudo ufw allow from 192.168.1.0/24 to any port 22
```

!!! tip "Buena Práctica"
    Si tienes una IP fija, **restringe el acceso SSH solo a esa IP** para máxima seguridad:
    ```bash
    sudo ufw allow from TU_IP_PUBLICA to any port 22
    ```

---

### Eliminar Reglas

Para eliminar una regla por su número:

```bash
sudo ufw status numbered  # Ver números de reglas
sudo ufw delete 3         # Eliminar regla número 3
```

---

## 🔐 Securización del Servicio SSH

SSH es el **punto de entrada principal** a tu servidor. Configurarlo correctamente es esencial para prevenir accesos no autorizados.

### Tabla Comparativa: Configuración Insegura vs. Segura

| Configuración | Valor por Defecto (❌ Inseguro) | Valor Recomendado (✅ Seguro) |
|---------------|--------------------------------|-------------------------------|
| **Puerto SSH** | 22 | 2222 (o aleatorio alto) |
| **Root Login** | `PermitRootLogin yes` | `PermitRootLogin no` |
| **Autenticación por Contraseña** | `PasswordAuthentication yes` | `PasswordAuthentication no` |
| **Protocolo SSH** | SSHv1 y SSHv2 | Solo SSHv2 (`Protocol 2`) |
| **Intentos de Login** | Ilimitados | 3 intentos (`MaxAuthTries 3`) |
| **Tiempo de Gracia** | 120 segundos | 30 segundos (`LoginGraceTime 30`) |

---

### Paso 1: Crear Respaldo de la Configuración

Antes de modificar archivos críticos, **crea una copia de seguridad**:

```bash
sudo cp /etc/ssh/sshd_config /etc/ssh/sshd_config.backup
```

---

### Paso 2: Editar la Configuración de SSH

Abre el archivo de configuración con un editor:

```bash
sudo vim /etc/ssh/sshd_config
```

O usa `nano` si prefieres un editor más simple:

```bash
sudo nano /etc/ssh/sshd_config
```

---

### Paso 3: Aplicar Configuraciones Seguras

Busca y modifica las siguientes líneas (elimina el `#` al inicio si están comentadas):

#### Cambiar el Puerto SSH (Opcional pero Recomendado)

```bash
Port 2222
```

!!! warning "Importante"
    Si cambias el puerto SSH, **actualiza las reglas del firewall ANTES de reiniciar SSH**:
    ```bash
    sudo ufw allow 2222/tcp
    sudo ufw delete allow 22/tcp
    ```

#### Deshabilitar Login como Root

```bash
PermitRootLogin no
```

!!! info "Razón"
    El usuario `root` es conocido por todos los atacantes. Bloquear su acceso SSH obliga a usar usuarios normales + `sudo`.

#### Deshabilitar Autenticación por Contraseña

```bash
PasswordAuthentication no
```

!!! tip "Prerequisito"
    **Solo desactives esto después de configurar autenticación por claves SSH**. De lo contrario, te bloquearás.

#### Limitar Intentos de Autenticación

```bash
MaxAuthTries 3
LoginGraceTime 30
```

#### Permitir Solo Usuarios Específicos

Agrega al final del archivo:

```bash
AllowUsers tu_usuario
```

Reemplaza `tu_usuario` con tu nombre de usuario real.

---

### Paso 4: Configurar Autenticación por Clave SSH

La autenticación por clave SSH es **mucho más segura** que las contraseñas.

#### En tu Ordenador Local (Cliente):

Genera un par de claves SSH (si no las tienes):

```bash
ssh-keygen -t ed25519 -C "tu_email@ejemplo.com"
```

**Opciones:**
- `-t ed25519`: Usa el algoritmo EdDSA (más seguro y rápido que RSA).
- `-C`: Comentario para identificar la clave.

**Salida:**
```text
Generating public/private ed25519 key pair.
Enter file in which to save the key (/home/usuario/.ssh/id_ed25519):
Enter passphrase (empty for no passphrase):  ← Usa contraseña fuerte
```

#### Copiar Clave Pública al Servidor:

```bash
ssh-copy-id -p 22 usuario@servidor_ip
```

Si ya cambiaste el puerto SSH a 2222:

```bash
ssh-copy-id -p 2222 usuario@servidor_ip
```

**Salida esperada:**
```text
Number of key(s) added: 1

Now try logging into the machine with: "ssh -p 2222 'usuario@servidor_ip'"
```

#### Verificar que Funciona:

Prueba conectarte sin contraseña:

```bash
ssh -p 2222 usuario@servidor_ip
```

---

### Paso 5: Reiniciar el Servicio SSH

Aplica los cambios reiniciando SSH:

```bash
sudo systemctl restart sshd
```

Verifica que el servicio está activo:

```bash
sudo systemctl status sshd
```

**Salida esperada:**
```text
● ssh.service - OpenBSD Secure Shell server
     Active: active (running) since Tue 2026-01-28 10:45:12 CET
```

---

### Paso 6: Probar la Configuración

!!! danger "Test Crítico"
    **NO cierres tu sesión SSH actual.** Abre una **nueva ventana de terminal** y prueba conectarte con las nuevas configuraciones. Si algo falla, aún tienes la sesión original abierta para corregirlo.

**Nueva terminal:**

```bash
ssh -p 2222 usuario@servidor_ip
```

Si la conexión funciona, ¡felicidades! Tu SSH está securizado.

---

## 🛡️ Protección Adicional: Fail2Ban

**Fail2Ban** monitoriza los logs de SSH y **bloquea automáticamente** IPs que intentan ataques de fuerza bruta.

### Instalar Fail2Ban

```bash
sudo apt install fail2ban -y
```

### Configurar Fail2Ban para SSH

Crea un archivo de configuración local:

```bash
sudo vim /etc/fail2ban/jail.local
```

Agrega esta configuración:

```ini
[sshd]
enabled = true
port = 2222
filter = sshd
logpath = /var/log/auth.log
maxretry = 3
bantime = 3600
findtime = 600
```

**Explicación:**

| Opción | Valor | Significado |
|--------|-------|-------------|
| `maxretry` | 3 | Número de intentos fallidos permitidos |
| `bantime` | 3600 | Duración del baneo en segundos (1 hora) |
| `findtime` | 600 | Ventana de tiempo para contar intentos (10 min) |

### Reiniciar Fail2Ban

```bash
sudo systemctl restart fail2ban
sudo systemctl enable fail2ban
```

### Verificar IPs Baneadas

```bash
sudo fail2ban-client status sshd
```

---

## ✅ Resumen de Configuraciones Aplicadas

Al finalizar esta sección, has implementado:

- [x] Firewall UFW activo con política de denegación por defecto
- [x] Reglas de firewall para SSH (y servicios necesarios)
- [x] SSH configurado con puerto personalizado
- [x] Login de root deshabilitado
- [x] Autenticación por clave SSH habilitada
- [x] Autenticación por contraseña deshabilitada (opcional)
- [x] Fail2Ban protegiendo contra ataques de fuerza bruta

!!! success "¡Servidor Asegurado!"
    Tu servidor Ubuntu tiene ahora un nivel de seguridad **significativamente superior**. Continúa con la sección **[Conclusiones](conclusiones.md)** para conocer los próximos pasos.

---

## 🔗 Siguiente Paso

[:material-arrow-right: Ir a Conclusiones](conclusiones.md){ .md-button .md-button--primary }
