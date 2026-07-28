# 🧵 Taller de Costura Irma Gpe. — Sitio Web Oficial

¡Bienvenido al repositorio del sitio web oficial de **Costurera Irma Gpe.**! Este proyecto está diseñado para exhibir el portafolio de trabajos de costura, alta confección, reparación de prendas y artículos textiles del hogar en Culiacán, Sinaloa, facilitando la atracción de clientes y el agendamiento directo de citas a través de WhatsApp.

---

## 🌟 Características Principales

* **Diseño Profesional & Elegante:** Inspirado en los colores del logo (Rosa Palo de Rosa `#B86B77`, Borgoña `#6B2D39`, Dorado Suave `#D4AF37` y Crema `#FDFBF7`).
* **Experiencia 100% Responsiva:** Adaptado para teléfonos inteligentes, tablets y computadoras.
* **Agendamiento de Citas Interactivo:** Formulario para seleccionar fecha, hora y tipo de servicio con compilación automática de ficha de cita y envío directo a WhatsApp (+52 667 624 9688).
* **Galería Dinámica de Trabajos con Filtros:** Clasificación por categorías:
  * Vestidos & Gala
  * Confección a la Medida
  * Ajustes & Reparaciones
  * Textiles para el Hogar (Cortinas, Cojines, Sábanas)
* **Botón Flotante de WhatsApp:** Con badge de aviso y mensaje pre-redactado para maximizar conversión.
* **SEO Local & Datos Estructurados:** Optimizado para posicionar el taller en búsquedas locales en Culiacán.
* **Listo para IA & GPT-5.6:** Incluye archivos de directivas (`AGENTS.md` y `SPECS.md`) para futuras ampliaciones automatizadas.

---

## 📂 Estructura del Proyecto

```
Pagina Web Taller/
├── AGENTS.md                  # Directivas de contexto y habilidades para asistentes de IA
├── SPECS.md                   # Especificaciones técnicas, paleta de colores y arquitectura
├── README.md                  # Este archivo de documentación
├── .gitignore                 # Archivos omitidos en el control de versiones de Git
├── index.html                 # Página principal del sitio web
├── assets/
│   ├── css/
│   │   └── styles.css         # Estilos personalizados y utilidades de diseño
│   ├── js/
│   │   ├── main.js            # Lógica de navegación, filtros de galería y lightbox
│   │   ├── booking.js         # Lógica del sistema de citas y generador de enlaces WhatsApp
│   │   └── gallery-data.js    # Base de datos ligera para las fotos del portafolio
│   └── images/
│       └── logo.png           # Logo oficial en assets
├── Fotos/                     # Carpeta receptora de fotos de trabajos (rellenar con tus fotos)
└── Logo.png                   # Imagen original del logo
```

---

## 🚀 Cómo Subir este Proyecto a GitHub y Activar GitHub Pages

### Paso 1: Inicializar el repositorio Git local
Abre una terminal o consola de comandos en la carpeta del proyecto (`Pagina Web Taller`) y ejecuta:

```bash
git init
git add .
git commit -m "Inicializar sitio web Taller de Costura Irma Gpe."
```

### Paso 2: Crear el repositorio en GitHub
1. Ve a [GitHub](https://github.com) e inicia sesión.
2. Haz clic en **New repository** (Nuevo repositorio).
3. Nombra tu repositorio, por ejemplo: `pagina-web-taller` o `costurera-irma-gpe`.
4. Deja la visibilidad como **Public** y haz clic en **Create repository**.

### Paso 3: Vincular y Subir el código
En tu terminal ejecuta (reemplazando TU_USUARIO y NOMBRE_REPO con tus datos):

```bash
git remote add origin https://github.com/TU_USUARIO/NOMBRE_REPO.git
git branch -M main
git push -u origin main
```

### Paso 4: Activar el hosting gratuito con GitHub Pages
1. En tu repositorio de GitHub, entra a **Settings** (Configuración) > **Pages** (en el menú izquierdo).
2. En **Build and deployment** > **Branch**, selecciona `main` y la carpeta `/ (root)`.
3. Haz clic en **Save** (Guardar).
4. En 1-2 minutos, GitHub te entregará el enlace público de tu página web (ejemplo: `https://tu-usuario.github.io/nombre-repo/`).

---

## 📸 Cómo agregar tus fotos de trabajos

1. Copia tus imágenes (archivos `.jpg`, `.png`, `.webp`) dentro de la carpeta `Fotos/` o `assets/images/`.
2. Abre el archivo `assets/js/gallery-data.js`.
3. Agrega la ruta de tus imágenes y su categoría correspondientes. Ejemplo:

```javascript
{
  id: 1,
  title: "Vestido de Fiesta Aportado",
  category: "vestidos",
  image: "Fotos/vestido_rojo_01.jpg",
  description: "Confección a la medida en tela satén con acabados finos."
}
```

---

## 📍 Datos de Contacto Incorporados
* **Atención:** Sra. Lupita / Costurera Irma Gpe.
* **Dirección:** C. Castizas 3195, Cuauhtémoc, C.P. 80027, Culiacán Rosales, Sin.
* **Ubicación Google Maps:** https://maps.app.goo.gl/fShLzjLhQNYTw3RX9
* **Teléfono / WhatsApp:** +52 667 624 9688
* **WhatsApp Directo / QR:** https://wa.me/qr/UFF6SLTEIUZHH1
* **Años de Experiencia:** Más de 10 años.
