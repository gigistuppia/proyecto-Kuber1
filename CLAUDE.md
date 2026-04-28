# Kuber — Transporte y Cuidado de Perros

Sitio web estático de una página (landing page) para el negocio **Kuber**, servicio premium de transporte y cuidado de mascotas en Argentina.

## Stack

- **HTML5 / CSS3 / Vanilla JS** — sin frameworks ni dependencias de build
- **Google Fonts** — Playfair Display (títulos) + DM Sans (cuerpo)
- **Zero deps** — todo inline en `index.html`

## Estructura del proyecto

```
kuber/
├── index.html      ← único archivo fuente (HTML + CSS + JS)
├── css/            ← disponible para extraer estilos si crece el proyecto
├── img/            ← disponible para imágenes reales (hero, equipo, etc.)
├── pages/          ← disponible para páginas adicionales
└── CLAUDE.md       ← este archivo
```

## Diseño

| Token | Valor |
|-------|-------|
| Color principal | `#F97316` (naranja) |
| Color oscuro | `#1A1210` (tinta) |
| Fondo | `#FDFCFB` (blanco cálido) |
| Tipografía títulos | Playfair Display |
| Tipografía cuerpo | DM Sans |
| Radio de bordes | `14px` |

## Secciones

1. **Header fijo** — logo (pata SVG), navegación, botón Contacto
2. **Hero** — headline, CTA doble, estadísticas animadas, tarjetas flotantes, blobs de fondo
3. **Servicios** — grilla 3×2 con 6 cards (Transporte, Guardería, Paseos, Vet, Peluquería, Updates)
4. **Cómo funciona** — 4 pasos visuales
5. **Valores** — grilla 2×2 dark (Confianza, Amor, Seguridad, Excelencia)
6. **Testimonios** — 3 reseñas reales ficticias
7. **CTA** — banda naranja con llamado a acción
8. **Footer** — columnas de links + redes sociales
9. **Modal de contacto** — formulario con animación de éxito

## Animaciones implementadas (10 skills)

1. **Page loader** — pata animada que desaparece al cargar la página
2. **Intersection Observer** — scroll reveal con fade+slide para todas las secciones
3. **Animated blobs** — gradientes de fondo que se mueven suavemente en el hero
4. **Magnetic buttons** — los botones CTA se atraen levemente al cursor
5. **Floating cards** — las tarjetas del hero flotan en bucle
6. **Stagger delays** — las cards de servicios/testimonios aparecen en cascada
7. **CTA shimmer** — onda de luz animada en la banda naranja
8. **Spring modal** — el modal abre con `cubic-bezier(0.34, 1.56, 0.64, 1)`
9. **Success checkmark** — animación de rebote al enviar el formulario
10. **Counter animation** — los números del hero se cuentan desde 0 al entrar en vista

## Tareas pendientes / mejoras posibles

- Reemplazar el placeholder SVG del hero por una fotografía real (`img/hero-dog.jpg`)
- Conectar el formulario de contacto a un backend (ej. Formspree, EmailJS)
- Agregar imágenes de perfil reales para los testimonios
- Implementar WhatsApp float button (link directo a `wa.me/`)
- Crear `pages/servicios.html` con detalle de precios
- Añadir Google Analytics o Plausible

## Paleta completa

```css
--orange:       #F97316
--orange-light: #FEF3EB
--orange-dark:  #EA6A0A
--white:        #FDFCFB
--ink:          #1A1210
--ink-mid:      #5C4A3E
--ink-soft:     #A89080
```
