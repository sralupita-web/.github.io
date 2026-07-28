# SPECS.md — Especificaciones Técnicas y de Diseño
## Proyecto: Sitio Web "Taller de Costura Irma Gpe."

---

## 1. Resumen de Requerimientos

La página web tiene como finalidad presentar de manera profesional, elegante y moderna los servicios de confección, alta costura, arreglos de ropa y textiles del hogar del taller de la **Costurera Irma Gpe.** en Culiacán, Sinaloa.

### Requerimientos Clave:
1. **Identidad Visual:** Utilizar los colores del logo corporativo combinados con una paleta cálida, artesanal y femenina (rosa viejo/palo de rosa, vino tinto, dorado suave y crema).
2. **Agendamiento de Citas:** Formulario intuitivo que genera una ficha de cita lista para enviar por WhatsApp.
3. **Generación de Leads por WhatsApp:** Botón flotante y llamadas a la acción directas con mensajes pre-redactados.
4. **Galería Dinámica de Trabajos:** Grid responsivo con filtros por categoría preparado para recibir decenas de fotografías en la carpeta `/Fotos`.
5. **SEO Local en Culiacán:** Optimización para búsquedas de "costurera en Culiacán", "arreglos de ropa", "confección de vestidos", "cortinas a la medida".

---

## 2. Paleta de Colores y Tipografía

| Elemento / Aplicación | Color / Valor Hex | Descripción |
| :--- | :--- | :--- |
| **Fondo Principal** | `#FDFBF7` | Crema cálido (Warm Off-White) |
| **Color Primario (Brand)** | `#B86B77` | Rosa Palo de Rosa / Rose Gold |
| **Color Secundario / Acento**| `#6B2D39` | Vino Tinto / Borgoña Elegante |
| **Acento de Lujo** | `#D4AF37` | Dorado Suave |
| **Texto Principal** | `#2D2B2A` | Pizarra Oscuro |
| **WhatsApp Oficial** | `#25D366` | Verde WhatsApp |

### Tipografía Recomendada (Google Fonts):
* **Encabezados & Títulos (Serif):** `'Playfair Display'`, serif — Transmite elegancia, moda y confección artesanal.
* **Cuerpo de Texto & Botones (Sans-serif):** `'Plus Jakarta Sans'` o `'Inter'`, sans-serif — Lectura limpia y moderna en dispositivos móviles.

---

## 3. Estructura de Secciones de la Página

```
┌───────────────────────────────────────────────────────────┐
│ 1. HEADER & NAVEGACIÓN (Logo, Menú Responsivo, CTA Cita) │
├───────────────────────────────────────────────────────────┤
│ 2. HERO SECTION (Frase principal, +10 años exp, CTAs)     │
├───────────────────────────────────────────────────────────┤
│ 3. BARRA DE BENEFICIOS (Atención 1:1, Calidad, Precios)  │
├───────────────────────────────────────────────────────────┤
│ 4. ACERCA DE LA SRA. LUPITA (Historia y experiencia)     │
├───────────────────────────────────────────────────────────┤
│ 5. SERVICIOS DESTACADOS (Tarjetas interactivas)           │
├───────────────────────────────────────────────────────────┤
│ 6. GALERÍA DE TRABAJOS & PORTAFOLIO (Filtros por fotos)   │
├───────────────────────────────────────────────────────────┤
│ 7. MÓDULO DE AGENDAMIENTO DE CITAS (Calendario / Hora)    │
├───────────────────────────────────────────────────────────┤
│ 8. UBICACIÓN & CONTACTO (Mapa Google Maps, Dirección)     │
├───────────────────────────────────────────────────────────┤
│ 9. FOOTER (Horarios, Redes, Derechos Reservados)         │
└───────────────────────────────────────────────────────────┘
               [ 💬 BOTÓN FLOTANTE WHATSAPP ]
```

---

## 4. Detalle de Módulos

### Módulo A: Agendamiento de Citas (Citas Modal / Inline)
* **Campos del formulario:**
  * Nombre completo del cliente.
  * Número de teléfono / WhatsApp.
  * Tipo de servicio (Confección desde cero, Ajustes/Reparación, Vestido de Fiesta, Cortinas/Hogar, Consulta General).
  * Fecha deseada.
  * Turno/Hora preferida (Mañana / Tarde).
  * Mensaje / Detalles del trabajo.
* **Acción:** Al presionar *"Solicitar Cita por WhatsApp"*, el sistema compila la información y abre WhatsApp Web o la App de WhatsApp con el siguiente formato:
  > *"Hola Sra. Irma, me gustaría agendar una cita para [Servicio] el día [Fecha] por la [Turno]. Mi nombre es [Nombre] y detalles: [Mensaje]"*

### Módulo B: Galería de Trabajos (Portafolio)
* **Categorías de Filtro:**
  1. `Todos`
  2. `Vestidos & Fiesta`
  3. `Confección a la Medida`
  4. `Ajustes & Reparaciones`
  5. `Cortinas & Hogar`
* **Carga de imágenes:** Lee las fotos desde la carpeta `/Fotos/` con efecto lightbox al dar clic para ver en tamaño completo.

### Módulo C: Botón Flotante de WhatsApp
* Posicionado en la esquina inferior derecha (`fixed bottom-6 right-6`).
* Incluye un badge de notificación interactiva ("¿Necesitas una cotización? 🧵").
* Mensaje directo predeterminado:
  > *"Hola Sra. Lupita! Vi su página web y me gustaría pedir una cotización para un trabajo de costura."*

---

## 5. Estructura de Archivos del Proyecto

```
Pagina Web Taller/
├── AGENTS.md                   # Directivas y contexto para Agentes e IA (GPT-5.6)
├── SPECS.md                    # Especificación técnica y arquitectura del proyecto
├── README.md                   # Guía de instalación, uso y publicación en GitHub
├── .gitignore                  # Archivos ignorados por Git
├── index.html                  # Estructura principal HTML5 de la página
├── assets/
│   ├── css/
│   │   └── styles.css          # Estilos personalizados y utilidades Tailwind CSS
│   ├── js/
│   │   ├── main.js             # Lógica de la página (galería, filtros, menú mobile)
│   │   ├── booking.js          # Lógica del sistema de citas y generador WhatsApp
│   │   └── gallery-data.js     # Catálogo dinámico de imágenes
│   └── images/
│       └── logo.png            # Logo del taller de costura
├── Fotos/                      # Carpeta receptora de fotos de vestidos, arreglos, etc.
└── Logo.png                    # Copia del logo original
```

---

## 6. Sugerencias de Expansión para GPT-5.6

1. **Calculadora Estimada de Precios:**
   Permitir a las clientas seleccionar el tipo de prenda (ej. bastilla de pantalón, cambio de cierre, ajuste de cintura) para ver un rango de precio estimado antes de agendar.
2. **Asistente de IA para Toma de Medidas (Guía Visual):**
   Un widget interactivo que le muestre a la clienta cómo medirse el busto, cintura y cadera con cinta métrica desde casa si va a mandar a hacer un vestido a la medida.
3. **Integración con Google Calendar / Cal.com:**
   Sincronización automática de citas para que la Sra. Lupita reciba las confirmaciones en el calendario de su teléfono móvil.
