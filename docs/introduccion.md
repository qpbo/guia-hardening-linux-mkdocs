# Introducción al Hardening de Servidores Linux

## ¿Qué es el Hardening?

El **hardening** (endurecimiento) es el proceso de **asegurar un sistema** mediante la reducción de su superficie de vulnerabilidad. Esto se logra eliminando servicios innecesarios, configurando correctamente las aplicaciones, aplicando parches de seguridad y estableciendo políticas de acceso restrictivas.

!!! info "Definición Técnica"
    El hardening es una metodología sistemática que combina configuraciones de seguridad, auditorías regulares y principios de mínimo privilegio para proteger sistemas informáticos contra amenazas internas y externas.

---

## 🎯 Objetivos del Hardening

El proceso de hardening busca alcanzar los siguientes objetivos fundamentales:

1. **Minimizar la superficie de ataque**: Deshabilitar servicios y puertos innecesarios.
2. **Implementar el principio de mínimo privilegio**: Solo otorgar permisos estrictamente necesarios.
3. **Proteger contra amenazas conocidas**: Aplicar parches y actualizaciones de seguridad.
4. **Establecer defensa en profundidad**: Múltiples capas de seguridad (firewall, SSH, SELinux/AppArmor).
5. **Facilitar la auditoría y monitorización**: Registros detallados para detectar anomalías.

---

## 🚨 ¿Por Qué es Importante el Hardening?

Los servidores Linux, especialmente aquellos expuestos a Internet, son **objetivos constantes de atacantes**. Sin medidas de seguridad adecuadas, tu servidor puede sufrir:

| Amenaza | Descripción | Consecuencias |
|---------|-------------|---------------|
| **Ataques de Fuerza Bruta** | Intentos automatizados de adivinar contraseñas SSH | Acceso no autorizado, compromiso total del servidor |
| **Explotación de Vulnerabilidades** | Uso de fallos en software desactualizado | Ejecución remota de código, escalada de privilegios |
| **Malware y Botnets** | Infección con software malicioso | Uso del servidor para ataques DDoS, minería de criptomonedas |
| **Acceso No Autorizado** | Configuraciones permisivas de firewall | Exposición de servicios críticos, robo de datos |
| **Ataques de Denegación de Servicio (DoS)** | Sobrecarga de recursos del servidor | Caída del servicio, pérdidas económicas |

!!! danger "Estadística Alarmante"
    Según estudios de seguridad, un servidor sin hardening puede ser comprometido en **menos de 8 horas** tras estar expuesto a Internet.

---

## 🔒 Principios Fundamentales de Seguridad

El hardening de servidores se basa en estos principios establecidos:

### 1. Defensa en Profundidad (Defense in Depth)

No confiar en una **única capa de seguridad**. Si un mecanismo falla, otros deben seguir protegiendo el sistema.

```text
Firewall → SSH → Autenticación → Permisos de Usuario → SELinux/AppArmor → Auditoría
```

### 2. Mínimo Privilegio (Least Privilege)

Los usuarios y procesos deben tener **solo los permisos necesarios** para realizar sus funciones.

### 3. Seguridad por Defecto (Secure by Default)

Configuraciones iniciales deben ser **restrictivas**, habilitando servicios solo cuando sea necesario.

### 4. Fallar de Forma Segura (Fail Securely)

Si un componente falla, debe hacerlo de manera que **no comprometa la seguridad** del sistema.

---

## 🛡️ Ámbitos del Hardening en Ubuntu

El hardening en servidores Ubuntu cubre múltiples áreas:

- **:material-network:** Red: Firewall (UFW/iptables), desactivación de servicios innecesarios
- **:material-account-lock:** Acceso: SSH seguro, autenticación multifactor, gestión de claves
- **:material-update:** Sistema: Actualizaciones automáticas, parches de seguridad
- **:material-file-lock:** Archivos: Permisos restrictivos, cifrado de datos sensibles
- **:material-monitor:** Monitorización: Logs centralizados, detección de intrusiones (IDS/IPS)
- **:material-shield-check:** Aplicaciones: AppArmor/SELinux, contenedores con privilegios mínimos

---

## 📋 ¿Qué Aprenderás en Esta Guía?

A lo largo de esta documentación, implementarás las siguientes medidas de seguridad:

- [x] Actualización y mantenimiento del sistema Ubuntu
- [x] Configuración del firewall **UFW** (Uncomplicated Firewall)
- [x] Securización del servicio **SSH** (cambio de puerto, deshabilitar root login, autenticación por claves)
- [x] Aplicación del principio de mínimo privilegio
- [x] Auditoría básica de seguridad del servidor

!!! tip "Siguiente Paso"
    Continúa con la sección **[Instalación](instalacion.md)** para preparar tu entorno Ubuntu antes de aplicar las configuraciones de seguridad.

---

## 📚 Referencias y Recursos Adicionales

- [CIS Benchmarks for Ubuntu](https://www.cisecurity.org/benchmark/ubuntu_linux)
- [Guía de Seguridad de Ubuntu Server](https://ubuntu.com/security)
- [OWASP Server Security Guidelines](https://owasp.org/)
- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework)
