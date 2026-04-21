# 🏗️ Bequbo

Sitio web institucional desarrollado para la presentación de proyectos inmobiliarios, enfocado en diseño moderno, performance y escalabilidad.

---

## 🌐 Web productiva

👉 https://www.bequbo.com.ar

---

## 🚀 Tecnologías utilizadas

- React
- Vite
- TypeScript
- Tailwind CSS
- Framer Motion
- React Router DOM

---

## 📦 Estructura del proyecto

public/                     # Recursos visuales, imagenes, videos, fuentes, etc.

src/
├── components/             # Componentes reutilizables (Navbar, Footer, SEO, etc.)
├── pages/                  # Vistas principales (Home, Proyectos, Contacto, etc.)
├── resources/              # Datos estáticos (listaobras.json)
├── App.tsx                 # Configuración principal de la aplicación
├── main.tsx                # Entry point de React
├── index.css               # Estilos globales (Tailwind)
└── vite-env.d.ts           # Tipado de entorno


## 🧩 Funcionalidades principales

- Landing institucional moderna  
- Sección de proyectos (Obras)  
- Galería de imágenes con modal  
- Navegación SPA con animaciones  
- SEO dinámico por ruta  
- Formulario de contacto con integración backend  
- Diseño responsive optimizado para mobile y desktop  

---

## 📁 Fuente de datos

Los proyectos se gestionan desde el archivo:

/src/resources/listaobras.json

Esto permite:

- Escalabilidad sin modificar código  
- Edición rápida de contenido  
- Separación clara entre lógica y datos  

---

## ⚙️ Instalación y ejecución

# Clonar repositorio
git clone https://github.com/bequbodesarrolladora/Bequbo.git

# Ingresar al proyecto
cd Bequbo

# Instalar dependencias
npm install

# Ejecutar en desarrollo
npm run dev

---

## 🏗️ Build de producción

npm run build

---

## 🚀 Deploy

El proyecto está preparado para ser desplegado en:

- Vercel

---

## 🌍 Variables de entorno

Para funcionalidades como el formulario de contacto, configurar un archivo:

.env

Ejemplo:

SMTP_HOST=
SMTP_PORT=
SMTP_USER=
SMTP_PASS=
CONTACT_EMAIL=

---

## 🔀 Estrategia de ramas

- main → Producción (deploy en Vercel)
- develop → Entorno de desarrollo
  
---

## 📈 SEO

El proyecto incluye:

- Componente SEO dinámico  
- Meta tags por página  
- Sitemap  
- Optimización para indexación en buscadores  

---

## 👨‍💻 Autor

Proyecto desarrollado por:

Ezequiel Barba para Bequbo Desarrolladora

---

## 📄 Licencia

Uso privado / comercial.  
No redistribuir sin autorización.
