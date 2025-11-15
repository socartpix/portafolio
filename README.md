# Portafolio Personal - Walther Atuncar

## 📋 Descripción
Portafolio web profesional diseñado para mostrar experiencia, habilidades y proyectos como Desarrollador Senior PHP. Construido con HTML, CSS puro y JavaScript vanilla, optimizado para GitHub Pages.

## 🚀 Despliegue en GitHub Pages

### Paso 1: Crear repositorio
1. Crea un nuevo repositorio en GitHub con el nombre: `tu-usuario.github.io`
2. Clona el repositorio en tu máquina local

### Paso 2: Subir archivos
```bash
# Copiar los archivos al repositorio clonado
cp index.html style.css tu-repositorio/

# Navegar al repositorio
cd tu-repositorio

# Agregar archivos
git add .

# Hacer commit
git commit -m "Initial portfolio deployment"

# Subir a GitHub
git push origin main
```

### Paso 3: Activar GitHub Pages
1. Ve a Settings → Pages en tu repositorio
2. En Source, selecciona "Deploy from a branch"
3. Selecciona la rama "main" y carpeta "/ (root)"
4. Guarda los cambios

Tu portafolio estará disponible en: `https://tu-usuario.github.io`

## 🔧 Configuración y Personalización

### Datos personales
En `index.html`, actualiza:
- **Línea 57**: Tu nombre en el logo
- **Línea 80**: URL de tu foto (reemplaza placeholder)
- **Línea 81**: Tu nombre completo
- **Línea 82**: Tu cargo y ciudad

### Formspree (Formulario de contacto)
1. Crea una cuenta gratuita en [Formspree](https://formspree.io)
2. Crea un nuevo formulario
3. Copia tu Form ID
4. Reemplaza `YOUR_FORM_ID` en la línea 395 con tu ID

### Proyectos
Los proyectos están en las líneas 145-220. Para cada proyecto, actualiza:
- Imagen: Cambia la URL del placeholder
- Título y descripción
- Tags de tecnologías
- Enlaces a demo y código

### Experiencia laboral
La experiencia está en las líneas 235-340. Para cada puesto:
- Logo de empresa (URL de imagen)
- Cargo y empresa
- Fechas
- Logros principales

### Redes sociales
Actualiza los enlaces en las líneas 415-430:
- GitHub: Tu perfil de GitHub
- LinkedIn: Tu perfil de LinkedIn
- Twitter/X: Tu perfil (opcional)

### Colores personalizados
En `style.css`, líneas 5-12, puedes cambiar:
```css
--color-primary: #2563eb;  /* Color principal (azul) */
--color-accent: #f59e0b;   /* Color de acento (naranja) */
--color-text: #1f2937;     /* Color de texto */
```

## 📁 Estructura de archivos
```
portafolio/
├── index.html     # Estructura HTML completa
├── style.css      # Estilos CSS responsive
└── README.md      # Este archivo
```

## 🛠️ Tecnologías utilizadas
- HTML5 semántico
- CSS3 con Flexbox y Grid
- JavaScript vanilla
- Google Fonts (Inter)
- AOS (Animate On Scroll)
- Formspree para formulario

## 📱 Características
- ✅ Diseño responsive (mobile-first)
- ✅ Animaciones suaves al scroll
- ✅ Menú hamburguesa en móvil
- ✅ Header sticky inteligente
- ✅ SEO optimizado
- ✅ Accesibilidad WCAG AA

## 🎨 Personalización avanzada

### Agregar más proyectos
Copia este bloque en la sección de proyectos:
```html
<div class="project-card">
    <img src="URL_IMAGEN" alt="DESCRIPCION" class="project-image">
    <div class="project-content">
        <h3>TITULO PROYECTO</h3>
        <p>DESCRIPCION DEL PROYECTO</p>
        <div class="project-tags">
            <span class="tag">Tech1</span>
            <span class="tag">Tech2</span>
        </div>
        <div class="project-links">
            <a href="URL_DEMO" class="btn btn-outline">Demo</a>
            <a href="URL_CODIGO" class="btn btn-outline">Código</a>
        </div>
    </div>
</div>
```

### Agregar más experiencia
Copia este bloque en la sección timeline:
```html
<div class="timeline-item">
    <div class="timeline-marker"></div>
    <div class="timeline-content">
        <img src="URL_LOGO" alt="EMPRESA" class="company-logo">
        <div class="timeline-text">
            <h3>CARGO</h3>
            <h4>EMPRESA</h4>
            <p class="timeline-date">FECHAS</p>
            <ul>
                <li>Logro 1</li>
                <li>Logro 2</li>
            </ul>
        </div>
    </div>
</div>
```

## 📧 Soporte
Si tienes alguna pregunta o problema, puedes:
1. Abrir un issue en el repositorio
2. Contactarme en: wtsegura14@gmail.com

## 📄 Licencia
Este proyecto está bajo licencia MIT. Siéntete libre de usarlo y modificarlo.

---
Desarrollado con ❤️ por Walther Atuncar