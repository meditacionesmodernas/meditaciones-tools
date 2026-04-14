# 🧠 Meditaciones Modernas - Herramientas Interactivas

Herramientas interactivas para el blog [meditacionesmodernas.com](https://meditacionesmodernas.com)

## 📁 Contenido

| Archivo | Descripción |
|---------|-------------|
| `index.html` | Página principal con links a las herramientas |
| `quiz.html` | Quiz recomendador de artículos |
| `explorador.html` | Navegación por preguntas filosóficas (+45 preguntas, filtrables por categoría) |
| `citas.html` | Generador de citas compartibles |

---

## 🚀 INSTRUCCIONES: Subir a GitHub Pages (5 minutos)

### Paso 1: Crear cuenta en GitHub (si no tenés)

1. Andá a [github.com](https://github.com)
2. Click en "Sign up"
3. Seguí los pasos para crear tu cuenta

### Paso 2: Crear el repositorio

1. Una vez logueado, click en el botón **"+"** (arriba a la derecha) → **"New repository"**
2. Configurá así:
   - **Repository name:** `meditaciones-tools`
   - **Description:** `Herramientas interactivas para Meditaciones Modernas`
   - **Public:** ✅ (debe ser público para GitHub Pages gratis)
   - **Add a README:** ❌ NO marcar (ya tenemos uno)
3. Click en **"Create repository"**

### Paso 3: Subir los archivos

1. En la página del repositorio vacío, click en **"uploading an existing file"**
2. Arrastrá TODOS los archivos de esta carpeta (index.html, quiz.html, explorador.html, citas.html)
3. Abajo escribí un mensaje como "Subida inicial"
4. Click en **"Commit changes"**

### Paso 4: Activar GitHub Pages

1. En tu repositorio, andá a **Settings** (pestaña arriba)
2. En el menú lateral izquierdo, click en **"Pages"**
3. En "Source", seleccioná:
   - **Branch:** `main`
   - **Folder:** `/ (root)`
4. Click en **"Save"**
5. Esperá 1-2 minutos y recargá la página

### Paso 5: ¡Listo!

Tu URL será:
```
https://TU-USUARIO.github.io/meditaciones-tools/
```

Herramientas individuales:
```
https://TU-USUARIO.github.io/meditaciones-tools/quiz.html
https://TU-USUARIO.github.io/meditaciones-tools/explorador.html
https://TU-USUARIO.github.io/meditaciones-tools/citas.html
```

---

## 📥 Cómo embeber en WordPress

### Quiz Recomendador (para página "Empieza Aquí"):

```html
<iframe 
  src="https://TU-USUARIO.github.io/meditaciones-tools/quiz.html" 
  width="100%" 
  height="650" 
  style="border:none; border-radius:15px; max-width:600px; margin:0 auto; display:block;"
  loading="lazy"
  title="Quiz recomendador de artículos">
</iframe>
```

### Explorador de Preguntas (para página "Explora"):

```html
<iframe 
  src="https://TU-USUARIO.github.io/meditaciones-tools/explorador.html" 
  width="100%" 
  height="800" 
  style="border:none;"
  loading="lazy"
  title="Explorador por preguntas">
</iframe>
```

### Generador de Citas (para sidebar o footer):

```html
<iframe 
  src="https://TU-USUARIO.github.io/meditaciones-tools/citas.html" 
  width="100%" 
  height="500" 
  style="border:none; border-radius:15px;"
  loading="lazy"
  title="Cita del día">
</iframe>
```

---

## 🔧 Dónde pegar el código en WordPress

1. **Crear nueva página** (Páginas → Añadir nueva)
2. Agregar bloque **"HTML personalizado"** (buscar en bloques)
3. Pegar el código del iframe
4. Publicar

O para sidebar/footer:
1. **Apariencia → Widgets**
2. Agregar widget **"HTML personalizado"**
3. Pegar el código del iframe

---

## ✏️ Personalización

Si querés modificar las herramientas:
1. Editá el archivo HTML correspondiente
2. Subí la nueva versión a GitHub (reemplazando el archivo)
3. Los cambios se reflejan automáticamente en 1-2 minutos

---

## 📊 Ventajas de este método

- ✅ **Cero impacto** en velocidad de tu blog
- ✅ **CDN global** de GitHub (carga rápida desde cualquier país)
- ✅ **Gratis** para siempre
- ✅ **loading="lazy"** = solo carga cuando el usuario lo ve
- ✅ **Fácil de actualizar** sin tocar WordPress

---

¿Dudas? Contactá a través de [meditacionesmodernas.com](https://meditacionesmodernas.com)
