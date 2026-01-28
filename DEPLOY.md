# 🚀 Guía de Despliegue a GitHub Pages

## Paso 1: Inicializar Git y Subir al Repositorio

Abre tu terminal en el directorio del proyecto y ejecuta estos comandos:

### 1.1. Inicializar Git
```bash
cd "e:\ASIR\2 Curso\Servicios de red e internet\mkdocs final"
git init
```

### 1.2. Agregar todos los archivos
```bash
git add .
```

### 1.3. Hacer el primer commit
```bash
git commit -m "Initial commit: Complete MkDocs Linux Hardening Guide"
```

### 1.4. Conectar con el repositorio de GitHub
```bash
git remote add origin https://github.com/qpbo/guia-hardening-linux-mkdocs.git
```

### 1.5. Renombrar rama a main (si es necesario)
```bash
git branch -M main
```

### 1.6. Subir al repositorio
```bash
git push -u origin main
```

**Nota**: Si pide autenticación, usa tu token de GitHub (no contraseña).

---

## Paso 2: Configurar GitHub Pages

### Opción A: Despliegue Automático con GitHub Actions ✅ RECOMENDADO

El repositorio ya incluye el archivo `.github/workflows/ci.yml` que desplegará automáticamente.

**Pasos:**

1. Una vez que hayas hecho push (Paso 1.6), ve a tu repositorio:
   ```
   https://github.com/qpbo/guia-hardening-linux-mkdocs
   ```

2. Ve a **Actions** (pestaña superior)

3. Verás un workflow en ejecución llamado "Deploy MkDocs to GitHub Pages"

4. Espera 1-2 minutos a que termine (icono verde ✅)

5. Ve a **Settings** → **Pages** (menú lateral izquierdo)

6. En **Source**, selecciona:
   - **Branch:** `gh-pages` (se habrá creado automáticamente)
   - **Folder:** `/ (root)`

7. Haz clic en **Save**

8. **¡Listo!** Tu sitio estará disponible en:
   ```
   https://qpbo.github.io/guia-hardening-linux-mkdocs/
   ```

---

### Opción B: Despliegue Manual (Si prefieres no usar Actions)

Si prefieres desplegar manualmente en lugar de usar GitHub Actions:

```bash
# Generar el sitio
mkdocs build --clean

# Desplegar a GitHub Pages
mkdocs gh-deploy --force
```

Esto creará/actualizará la rama `gh-pages` y subirá el sitio automáticamente.

Luego ve a **Settings** → **Pages** y configura:
- **Source:** Branch `gh-pages`, Folder `/ (root)`

---

## Paso 3: Verificar el Despliegue

1. Espera 2-3 minutos después de activar GitHub Pages

2. Visita tu sitio:
   ```
   https://qpbo.github.io/guia-hardening-linux-mkdocs/
   ```

3. ✅ Deberías ver tu documentación completamente funcional con:
   - Tema Material Design
   - Selector claro/oscuro
   - Buscador
   - Todas las 5 páginas
   - Admonitions con colores
   - Botones de copiar código

---

## 🔄 Actualizaciones Futuras

Cada vez que hagas cambios:

```bash
# Editar archivos...

# Agregar cambios
git add .

# Commit
git commit -m "Update: descripción del cambio"

# Push
git push origin main
```

Si tienes GitHub Actions configurado (Opción A), el sitio se actualizará **automáticamente** después del push.

Si usas despliegue manual (Opción B), ejecuta:
```bash
mkdocs gh-deploy --force
```

---

## 🛠️ Comandos Útiles

### Previsualizar localmente antes de desplegar
```bash
mkdocs serve
# Abre http://127.0.0.1:8000 en tu navegador
```

### Verificar que no hay errores de build
```bash
mkdocs build --strict
```

### Ver el estado de Git
```bash
git status
```

### Ver logs de commits
```bash
git log --oneline
```

---

## ❓ Solución de Problemas

### Error: "remote origin already exists"
```bash
git remote remove origin
git remote add origin https://github.com/qpbo/guia-hardening-linux-mkdocs.git
```

### Error: Autenticación al hacer push
- Usa un Personal Access Token en lugar de contraseña
- Genera uno en: GitHub → Settings → Developer settings → Personal access tokens

### El sitio no se actualiza
- Verifica que GitHub Actions terminó exitosamente (pestaña Actions)
- Limpia la caché del navegador (Ctrl + Shift + R)
- Espera 5 minutos (GitHub Pages puede tardar)

### Error 404 en GitHub Pages
- Verifica que la rama `gh-pages` existe
- Verifica Settings → Pages → Source apunta a `gh-pages`
- Asegúrate que el directorio es `/ (root)`

---

## 🎯 Checklist Final

- [ ] Git inicializado en el proyecto
- [ ] Código subido al repositorio (`git push`)
- [ ] GitHub Actions ejecutado exitosamente (si usas opción A)
- [ ] GitHub Pages configurado (Settings → Pages)
- [ ] Sitio accesible en `https://qpbo.github.io/guia-hardening-linux-mkdocs/`
- [ ] Todas las funcionalidades funcionan (tema, búsqueda, código)

---

## 📧 Contacto

Si tienes problemas, revisa:
- [Documentación de MkDocs](https://www.mkdocs.org/)
- [Material for MkDocs](https://squidfunk.github.io/mkdocs-material/)
- [GitHub Pages Docs](https://docs.github.com/es/pages)
