# Guía de Hardening para Servidores Linux Ubuntu

🔒 **Documentación técnica profesional sobre seguridad y endurecimiento de servidores Ubuntu**, creada con MkDocs y Material for MkDocs.

[![Deploy Status](https://github.com/qpbo/guia-hardening-linux-mkdocs/actions/workflows/ci.yml/badge.svg)](https://github.com/qpbo/guia-hardening-linux-mkdocs/actions)
[![MkDocs](https://img.shields.io/badge/MkDocs-Material-blue)](https://squidfunk.github.io/mkdocs-material/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

---

## 📖 Acerca del Proyecto

Este sitio de documentación proporciona una **guía paso a paso** para implementar medidas de seguridad en servidores Linux Ubuntu, cubriendo:

- ✅ Configuración de firewall UFW
- ✅ Securización del servicio SSH
- ✅ Protección contra ataques de fuerza bruta con Fail2Ban
- ✅ Actualizaciones automáticas de seguridad
- ✅ Mejores prácticas de hardening

**🌐 Ver documentación en vivo:** [https://qpbo.github.io/guia-hardening-linux-mkdocs/](https://qpbo.github.io/guia-hardening-linux-mkdocs/)

---

## 🚀 Inicio Rápido

### Instalación Local

1. **Clonar el repositorio:**

```bash
git clone https://github.com/qpbo/guia-hardening-linux-mkdocs.git
cd guia-hardening-linux-mkdocs
```

2. **Instalar dependencias:**

```bash
pip install -r requirements.txt
```

3. **Ejecutar servidor de desarrollo:**

```bash
mkdocs serve
```

4. **Abrir en el navegador:**

```
http://127.0.0.1:8000
```

---

## 📂 Estructura del Proyecto

```
guia-hardening-linux-mkdocs/
├── .github/
│   └── workflows/
│       └── ci.yml              # GitHub Actions para despliegue automático
├── docs/
│   ├── index.md                # Página de inicio
│   ├── introduccion.md         # Introducción al Hardening
│   ├── instalacion.md          # Requisitos e instalación
│   ├── uso.md                  # Configuración de UFW y SSH
│   ├── conclusiones.md         # Resumen y próximos pasos
│   ├── stylesheets/
│   │   └── extra.css           # CSS personalizado
│   └── javascripts/
│       └── extra.js            # JavaScript personalizado
├── mkdocs.yml                  # Configuración principal de MkDocs
├── requirements.txt            # Dependencias Python
└── README.md                   # Este archivo
```

---

## 🛠️ Características

### Tema Material for MkDocs

- 🎨 **Selector de tema claro/oscuro**
- 🔍 **Búsqueda avanzada con sugerencias**
- 📱 **Diseño responsive (mobile-first)**
- 📋 **Navegación por pestañas**
- 📄 **Botones de copiar código**

### Extensiones Markdown

- ✨ **Admonitions** (cajas de alerta coloridas)
- 💻 **Resaltado de sintaxis** en bloques de código
- 📊 **Tablas mejoradas**
- 🎯 **Iconos y emojis**
- 🔗 **Enlaces con atributos personalizados**

---

## 🌐 Despliegue

### Opción 1: GitHub Actions (Automático)

El repositorio incluye un workflow de GitHub Actions (`.github/workflows/ci.yml`) que **despliega automáticamente** a GitHub Pages cada vez que haces push a la rama `main`.

**Pasos:**

1. Haz push de tus cambios:
   ```bash
   git add .
   git commit -m "Update documentation"
   git push origin main
   ```

2. GitHub Actions detecta el push y ejecuta el workflow automáticamente.

3. El sitio se publica en: `https://qpbo.github.io/guia-hardening-linux-mkdocs/`

### Opción 2: Despliegue Manual

```bash
mkdocs build --clean
mkdocs gh-deploy --force
```

---

## ⚙️ Configurar GitHub Pages

1. Ve a **Settings** → **Pages** en tu repositorio de GitHub.
2. En **Source**, selecciona:
   - **Branch:** `gh-pages`
   - **Folder:** `/ (root)`
3. Haz clic en **Save**.
4. Espera unos minutos y tu sitio estará disponible en:
   ```
   https://qpbo.github.io/guia-hardening-linux-mkdocs/
   ```

---

## 📝 Cómo Contribuir

Las contribuciones son bienvenidas. Para cambios importantes:

1. Fork el repositorio
2. Crea una rama para tu feature (`git checkout -b feature/mejora`)
3. Haz commit de tus cambios (`git commit -m 'Añadir nueva sección'`)
4. Push a la rama (`git push origin feature/mejora`)
5. Abre un Pull Request

---

## 📚 Tecnologías Utilizadas

| Tecnología | Versión | Descripción |
|------------|---------|-------------|
| **MkDocs** | ≥1.5.0 | Generador de sitios estáticos |
| **Material for MkDocs** | ≥9.5.0 | Tema profesional |
| **PyMdown Extensions** | ≥10.7 | Extensiones Markdown avanzadas |
| **GitHub Actions** | - | CI/CD para despliegue automático |
| **GitHub Pages** | - | Hosting gratuito |

---

## 📄 Licencia

Este proyecto está bajo la licencia MIT. Consulta el archivo [LICENSE](LICENSE) para más detalles.

---

## 👤 Autor

**Carlos Díaz - ASIR**

- GitHub: [@qpbo](https://github.com/qpbo)
- LinkedIn: [Carlos Díaz](https://www.linkedin.com/in/carlos-diaaz/)

---

## 🙏 Agradecimientos

- [MkDocs](https://www.mkdocs.org/)
- [Material for MkDocs](https://squidfunk.github.io/mkdocs-material/)
- [PyMdown Extensions](https://facelessuser.github.io/pymdown-extensions/)

---

<div align="center">

**⭐ Si te ha sido útil, considera darle una estrella al repositorio ⭐**

</div>
