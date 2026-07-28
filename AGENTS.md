# AGENTS.md — Directivas de Agente e Inteligencia Artificial
## Proyecto: Página Web Oficial — Taller de Costura "Irma Gpe."

---

## 1. Visión del Proyecto y Contexto del Negocio

Este repositorio contiene el código fuente, la documentación técnica y los recursos visuales para la página web oficial del **Taller de Costura Irma Gpe.**, ubicado en Culiacán Rosales, Sinaloa.

### Perfil del Negocio
* **Nombre Comercial:** Costurera Irma Gpe. / Atelier & Taller de Costura Irma Gpe.
* **Trayectoria:** Más de 10 años de experiencia comprobada en alta costura, confección, reparación y diseño textil.
* **Propuesta de Valor:** Proyectos 100% personalizados, acabado profesional y detallista, alta calidad textil a precios accesibles.
* **Dirección Física:** C. Castizas 3195, Col. Cuauhtémoc, C.P. 80027, Culiacán Rosales, Sin.
* **Teléfono / WhatsApp:** +52 667 624 9688
* **Objetivos Principales de la Web:**
  1. **Aumentar Conversión y Leads:** Permitir el contacto inmediato vía WhatsApp con mensajes pre-diseñados.
  2. **Agendamiento de Citas:** Facilitar a las clientas solicitar citas para mediciones, pruebas de vestidos y entrega de prendas.
  3. **Catálogo & Galería Dinámica:** Exhibir trabajos reales en alta resolución organizados por categorías (Vestidos de Fiesta, Trajes a la Medida, Arreglos/Ajustes, Textiles del Hogar).
  4. **Presencia Digital Profesional:** Posicionar la marca en Culiacán con SEO local optimizado.

---

## 2. Habilidades Requeridas del Agente (Agent Skillset)

Cualquier modelo de IA o agente (incluyendo ejecuciones futuras con **GPT-5.6** o agentes OpenCode) que interactúe con este repositorio debe activar y seguir los siguientes perfiles de habilidades:

### 🎨 1. UI/UX & Brand Design Specialist
* **Paleta Elegante de Alta Costura:** Utilizar tonos derivados del logo (rosa artesanal/palo de rosa, dorado sutil, borgoña/vino tinto, beige cálido y pizarra oscuro).
* **Diseño Responsive & Mobile-First:** El 85%+ de los clientes accederá desde su teléfono celular. La navegación táctil, botones flotantes de WhatsApp y formularios simplificados son prioritarios.
* **Estética Atractiva:** Tipografías elegantes (ej. *Playfair Display* / *Cormorant Garamond* para encabezados, *Plus Jakarta Sans* / *Inter* para lectura).

### ⚡ 2. Frontend Engineer (Vanilla Web / Modern Framework)
* **HTML5 Semántico, CSS3 / Tailwind CSS, JavaScript ES6+**.
* **Carga Ultra-Rápida:** Optimización de imágenes (WebP, lazy loading, srcset para diferentes pantallas).
* **Zero-Dependencies o Ligeras:** Mantener el código liviano sin sobrecargar el navegador del usuario.

### 💬 3. WhatsApp Integration & Conversion Optimization Specialist
* **Generación de Enlaces Inteligentes:** Construcción de URLs de WhatsApp (`https://wa.me/526676249688?text=...`) codificando el contexto del usuario (ej. cotización de vestido, agendar cita de prueba, consulta general).
* **CTA Estratégico:** Botón flotante siempre visible con pulso/animación discreta y modales de contacto rápido.

### 📅 4. Booking & Appointment Workflow Engineer
* **Módulo de Solicitud de Cita:** Selector visual de fecha, hora deseada, tipo de servicio y notas adicionales.
* **Redirección Directa a WhatsApp / Email:** Envío instantáneo de la ficha de cita formateada al WhatsApp del taller para confirmación.

### 🔍 5. Local SEO & Microdata Specialist
* **Schema.org Structure (`LocalBusiness` / `SewingStore`):** Microdatos para Google Maps y motores de búsqueda con dirección, teléfono, horario y opiniones.
* **OpenGraph y Meta-Tags:** Previsualización perfecta al compartir el enlace por WhatsApp y redes sociales.

---

## 3. Reglas de Operación para Modelos de IA (Instrucciones para GPT-5.6 y Agentes)

Al realizar modificaciones en el código o refactorizaciones futuras con GPT-5.6:

1. **Preservación del Estilo y Tono:**
   * El lenguaje usado en textos debe ser cálido, profesional, respetuoso y cercano (español de México).
   * Destacar la artesanía, el cuidado al detalle y la atención personalizada de la Sra. Lupita.

2. **Compatibilidad con Fotografías de Trabajos:**
   * La estructura de la galería debe ser dinámica y leer imágenes desde la carpeta `/Fotos` o `/assets/images/galeria/`.
   * Incluir soporte para filtros (ej. "Todos", "Vestidos & Graduaciones", "Ajustes & Confección", "Cortinas y Hogar").

3. **Mantenimiento del Código:**
   * Todo el código debe estar comentado en español en bloques lógicos clave.
   * Evitar librerías pesadas si una solución con JS nativo o Tailwind CSS es suficiente.
   * Mantener compatibilidad total para despliegue directo en **GitHub Pages** o **Vercel/Netlify**.

---

## 4. Hoja de Ruta de Iteraciones (Roadmap para GPT-5.6)

* **Fase 1 (Actual):** Estructura base, especificaciones, diseño accesible, integración de WhatsApp y agenda funcional.
* **Fase 2 (Próxima iteración GPT-5.6):**
  * Cotizador interactivo estimado (preguntas sencillas para dar una estimación aproximada del trabajo).
  * Simulador de citas con integración de Google Calendar / Cal.com o backend Serverless.
  * Sección de reseñas interactiva con calificaciones e integración de fotos de clientes satisfechos.
  * Asistente virtual en tiempo real (Chatbot de IA) para responder preguntas frecuentes de costura las 24/7.
