# 🚀 Portfolio Personal - Alonso Jimenez

Un portafolio web moderno y responsive que presenta mi experiencia como desarrollador Junior especializado en automatización, inteligencia artificial y ciberseguridad.

## 📋 Tabla de Contenidos

- [Descripción](#descripción)
- [Características](#características)
- [Tecnologías Utilizadas](#tecnologías-utilizadas)
- [Estructura del Proyecto](#estructura-del-proyecto)
- [Instalación y Uso](#instalación-y-uso)
- [Secciones del Portfolio](#secciones-del-portfolio)
- [Proyectos Destacados](#proyectos-destacados)
- [Responsive Design](#responsive-design)
- [Contribuciones](#contribuciones)
- [Contacto](#contacto)
- [Licencia](#licencia)

## 🎯 Descripción

Este portfolio web presenta mi trayectoria profesional como desarrollador Junior con 3 años de experiencia en:
- **Desarrollo de aplicaciones** y automatizaciones
- **Inteligencia Artificial** y análisis de datos
- **Fundamentos de ciberseguridad** y desarrollo seguro
- **Automatización de procesos** empresariales

## ✨ Características

- 🎨 **Diseño moderno y minimalista** con tipografía Inter
- 📱 **Completamente responsive** para todos los dispositivos
- 🌙 **Soporte para modo oscuro** automático
- ⚡ **Animaciones suaves** y transiciones CSS
- 🧭 **Navegación fluida** con scroll behavior
- 🔍 **SEO optimizado** con meta tags apropiados
- ♿ **Accesibilidad mejorada** con focus states
- 🚀 **Rendimiento optimizado** con CSS variables

## 🛠️ Tecnologías Utilizadas

### Frontend
- **HTML5** - Estructura semántica
- **CSS3** - Estilos modernos con variables CSS
- **Google Fonts** - Tipografía Inter
- **CSS Grid & Flexbox** - Layout responsive
- **CSS Animations** - Micro-interacciones

### Herramientas de Desarrollo
- **Git** - Control de versiones
- **Visual Studio Code** - Editor de código
- **GitHub** - Repositorio y hosting

## 📁 Estructura del Proyecto

```
portfolio/
├── index.html          # Página principal
├── styles.css          # Estilos CSS principales
├── README.md           # Documentación del proyecto
├── perfil.jpg          # Imagen de perfil
├── track.jpg           # Imagen del proyecto Tracking & Voice
├── guardian.png        # Imagen del proyecto GuardIAnMad
├── visor.png           # Imagen del proyecto Visor de Nóminas
└── assets/             # (opcional) Carpeta para recursos adicionales
```

## 🚀 Instalación y Uso

### Requisitos Previos
- Navegador web moderno (Chrome, Firefox, Safari, Edge)
- Editor de código (recomendado: VS Code)

### Instalación Local

1. **Clona el repositorio:**
   ```bash
   git clone https://github.com/AloAlessio/portfolio.git
   ```

2. **Navega al directorio:**
   ```bash
   cd portfolio
   ```

3. **Abre el archivo HTML:**
   - Doble clic en `index.html`, o
   - Abre con Live Server en VS Code, o
   - Usa cualquier servidor local

### Despliegue
El proyecto está optimizado para ser desplegado en:
- **GitHub Pages**
- **Netlify**
- **Vercel**
- **Firebase Hosting**

## 📄 Secciones del Portfolio

### 🏠 Hero Section
- Presentación personal con foto de perfil
- Enlaces a redes sociales (GitHub, LinkedIn)
- Call-to-action hacia proyectos

### 👨‍💻 Acerca de Mí
- Historia profesional y académica
- Valores y enfoque de trabajo
- Cards de características principales

### 🛠️ Habilidades y Experiencia
- **Frontend:** React, Next.js, JavaScript, HTML/CSS, Tailwind
- **Backend:** Node.js, Python, Django, APIs REST
- **Herramientas:** Microsoft Copilot Studio, Power Automate, Azure
- **Diseño:** UI/UX, Figma, Adobe Creative Suite

### 📅 Timeline de Experiencia
- **2025 - Presente:** Desarrollador Junior en MADISA CATERPILLAR
- **2025:** Desarrollador Junior en UTSC
- **2024:** Practicante en EDF Renewables
- **2022-2024:** Desarrollador Junior en UTSC

### 🚀 Proyectos Destacados
1. **Tracking & Voice** - App de traducción LMS
2. **GuardIAnMad** - Agente virtual con IA
3. **Visor de Nóminas** - Automatización de gestión

## 🎨 Proyectos Destacados

### 🤖 Tracking & Voice
**App de traducción de Lengua de Señas Mexicana**
- **Tecnologías:** Python, MediaPipe, OpenCV, TensorFlow, Keras
- **Características:** Captura de coordenadas de manos, entrenamiento de modelos
- **Impacto:** Facilita la comunicación inclusiva

### 🛡️ GuardIAnMad
**Agente virtual impulsado por IA (GPT-4)**
- **Tecnologías:** Microsoft Copilot Studio, Power Automate, API REST
- **Características:** Gestión de tareas, integración con mesa de ayuda
- **Impacto:** Automatización de soporte técnico

### 📊 Visor de Nóminas
**Aplicación de gestión automatizada**
- **Tecnologías:** Python, PowerShell, Active Directory, Tkinter
- **Características:** Visualización de nóminas, creación automática de cuentas
- **Impacto:** Optimización de procesos de RRHH

## 📱 Responsive Design

El portfolio está optimizado para múltiples dispositivos:

- **Desktop (1200px+):** Layout completo de 3 columnas
- **Tablet (768px - 1199px):** Layout de 2 columnas adaptativo
- **Mobile (< 768px):** Layout de 1 columna con navegación optimizada

### Breakpoints CSS
```css
/* Mobile First Approach */
@media (min-width: 640px) { /* Small tablets */ }
@media (min-width: 768px) { /* Tablets */ }
@media (min-width: 1024px) { /* Small desktops */ }
@media (min-width: 1200px) { /* Large desktops */ }
```

## 🎨 Personalización

### Colores y Temas
El proyecto utiliza CSS Variables para fácil personalización:

```css
:root {
  --primary: #030213;
  --background: #ffffff;
  --foreground: oklch(0.145 0 0);
  --muted: #ececf0;
  /* ... más variables */
}
```

### Modo Oscuro
Soporte automático basado en preferencias del sistema:
```css
@media (prefers-color-scheme: dark) {
  /* Variables para modo oscuro */
}
```

## 🔧 Contribuciones

¿Quieres contribuir al proyecto? ¡Excelente!

1. **Fork el repositorio**
2. **Crea una rama** para tu feature (`git checkout -b feature/amazing-feature`)
3. **Commit tus cambios** (`git commit -m 'Add amazing feature'`)
4. **Push a la rama** (`git push origin feature/amazing-feature`)
5. **Abre un Pull Request**

### Áreas de Mejora
- [ ] Añadir animaciones con JavaScript
- [ ] Implementar formulario de contacto funcional
- [ ] Añadir blog/artículos técnicos
- [ ] Optimizar imágenes con formatos modernos (WebP)
- [ ] Implementar PWA features

## 📞 Contacto

¿Tienes preguntas o quieres colaborar?

- **GitHub:** [@AloAlessio](https://github.com/AloAlessio)
- **LinkedIn:** [Alonso López](https://www.linkedin.com/in/alonsojlopz/)
- **Email:** [Contactar via LinkedIn]

## 📄 Licencia

Este proyecto está bajo la Licencia MIT. Ver el archivo `LICENSE` para más detalles.

---

## 🚀 Próximas Actualizaciones

- [ ] **Blog integrado** para artículos técnicos
- [ ] **Modo multiidioma** (Español/Inglés)
- [ ] **Certificaciones** y logros académicos
- [ ] **Testimonios** de colegas y supervisores
- [ ] **Calculadora de servicios** para freelancing

---

<div align="center">
  <p><strong>⭐ Si te gusta este proyecto, ¡dale una estrella! ⭐</strong></p>
  <p>Desarrollado con ❤️ por <a href="https://github.com/AloAlessio">Alonso Jimenez</a></p>
  <p><em>© 2025 - Todos los derechos reservados</em></p>
</div>