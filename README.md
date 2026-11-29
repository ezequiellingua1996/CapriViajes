# Capri Viajes

Sitio web de la agencia de viajes Capri Viajes (Rosario, Santa Fe). Es un sitio estático (HTML/CSS/JS sin frameworks ni build tools) con un panel de administración conectado a una base de datos en la nube (Supabase), publicado en GitHub Pages.

## Archivos principales

- [index.html](index.html) — sitio público.
- [admin.html](admin.html) — panel de administración (requiere login).
- [supabase-config.js](supabase-config.js) — inicializa el cliente de Supabase (URL + clave pública `anon`). Se referencia desde ambos HTML.
- [favicon.svg](favicon.svg) — ícono del sitio.
- [robots.txt](robots.txt) / [sitemap.xml](sitemap.xml) — SEO.
- [404.html](404.html) — página de error personalizada (la sirve GitHub Pages automáticamente).

No hay `package.json` ni proceso de build: los archivos se editan y se suben tal cual.

## Arquitectura

- **Hosting**: GitHub Pages, rama `main`, carpeta raíz. URL: `https://ezequiellingua1996.github.io/CapriViajes/`.
- **Backend/datos**: [Supabase](https://supabase.com) (Postgres + Auth), proyecto `capriviajes`.
  - Tabla `site_data`: guarda todo el contenido editable como JSON en dos filas (`id`):
    - `capri_data`: paquetes, grupales, miniturismo, quince (catálogo de fiestas de 15), testimonios, destinos, team, blog, asistencias, servicios.
    - `capri_settings`: moneda por defecto y tipo de cambio (no se usa para conversión automática — ver "Moneda" más abajo).
  - Tabla `page_events`: registro liviano de eventos (`view`, `whatsapp_click`, `blog_view`) usado por el panel de Estadísticas del admin.
  - **RLS (Row Level Security)**: lectura pública en ambas tablas; escritura solo para usuarios autenticados (`auth.role() = 'authenticated'`) en `site_data`, e inserción pública / lectura autenticada en `page_events`.
  - `page_events` tiene además constraints a nivel de Postgres (no RLS): `type` solo puede ser `view`/`whatsapp_click`/`blog_view`, y `package_id`/`package_title` tienen un largo máximo — para que un insert público arbitrario no pueda meter basura o spam en la tabla.
  - **Auth**: Supabase Auth (email + contraseña). El admin se loguea con un usuario real de Supabase, no con credenciales hardcodeadas.
- **Analytics**: Google Analytics 4 (gtag.js) integrado en `index.html`, con pageviews virtuales manuales para cada "página" de la SPA (paquetes, grupales, detalle de cada paquete, notas de blog, etc.), ya que todo el sitio es una sola página HTML con navegación por JavaScript (no hay rutas reales de servidor). El `<title>` y meta description se actualizan en cada navegación (antes todas las secciones compartían el mismo).
- **SEO**: canonical/OG/sitemap/robots apuntan al dominio real `capriviajes.com.ar` (no a la URL de GitHub Pages, que redirige a ese dominio). Incluye JSON-LD (`TravelAgency`) con los datos de contacto reales.
- **Seguridad**:
  - El HTML de las notas de blog se sanitiza con DOMPurify antes de insertarse en el DOM. `supabase-js` está pineado a una versión exacta (no `@2`).
  - Todos los campos de texto libre cargados desde el admin (badges, lugar de salida, itinerario de vuelo, incluye/no incluye, excursiones, datos de hotel, labels de pagos, dirección de contacto, etc.) se escapan con `escapeHtml()` antes de insertarse en el DOM — si no, una cuenta de admin comprometida podría inyectar HTML/JS que afecte a todos los visitantes del sitio (XSS persistente).
  - Los `<script>` cargados desde CDN (`supabase-js`, DOMPurify) tienen **SRI** (`integrity` + `crossorigin`) para detectar si el CDN sirviera contenido alterado. Los hashes se verificaron contra los publicados por jsdelivr/cdnjs antes de usarlos.
  - Hay una **Content-Security-Policy** vía `<meta http-equiv>` en `index.html` y `admin.html` (GitHub Pages no permite mandar headers HTTP propios). Incluye `'unsafe-inline'` en `script-src`/`style-src` porque todo el JS/CSS del sitio es inline (`onclick`, bloques `<style>`/`<script>` sin `src`) — sin mover ese código a archivos externos, `'unsafe-inline'` resta buena parte de la protección contra XSS, pero la política igual bloquea carga de scripts/conexiones desde dominios no autorizados (por ejemplo, un `<script src>` inyectado apuntando a un dominio atacante). Al tocar dominios externos nuevos (CDN, analytics, imágenes), hay que sumarlos a la CSP o el navegador los bloquea — revisar la consola después de cualquier cambio de este tipo.
- **Accesibilidad**: tarjetas clickeables (paquetes, hoteles, blog, resultados de búsqueda) son navegables por teclado (`role="button"`, `tabindex`, Enter/Espacio). Botón "volver arriba".
- **Repo Git**: remoto configurado por **SSH** (`git@github.com:ezequiellingua1996/CapriViajes.git`), no HTTPS — esto evita un bloqueo de Application Control de Windows sobre `libcurl-4.dll` que impide el transporte HTTPS de git en esta máquina.

## Secciones del sitio público (index.html)

Todo vive en un único HTML; la navegación entre "páginas" es JavaScript (`showPage(id)`), no hay recarga real, salvo por los pageviews virtuales que se mandan a GA4.

- **Inicio**: hero, destinos destacados, "¿Por qué contratar con nosotros?" (editable), contadores, testimonios, banner de WhatsApp. La grilla de destinos destacados combina Destinos + Paquetes/Grupales/Miniturismo marcados como destacados, ordenados por el campo "Orden en inicio" de cada uno (menor número aparece primero).
- **Paquetes**: viajes individuales, filtro Nacional/Internacional, buscador. La grilla se ordena cronológicamente por fecha de salida.
- **Grupales**: viajes grupales, mismo filtro y mismo orden cronológico. Soporta múltiples países de destino, itinerario de vuelo, pagos en cuotas, ciudades del viaje y opciones de hotel agrupadas por ciudad (igual que Paquetes).
- **Miniturismo**: viajes cortos, siempre nacionales (sin selector de categoría ni filtro Nacional/Internacional). Comparte prácticamente todos los campos y el comportamiento de Paquetes (fechas múltiples con precio propio, vuelos, pagos, hoteles por ciudad, itinerario día a día), pero con nav, grilla y buscador propios. También se ordena cronológicamente por fecha de salida.
- **Quinceañeras**: ya no es un paquete completo, sino un catálogo simple con estilo visual propio (rosa/violeta/dorado): imagen, título, descripción y botón de descarga de PDF (link de Google Drive con más información) + botón de consulta por WhatsApp — el mismo patrón que Asistencia al viajero. No tiene fechas, precio, hoteles, vuelos, itinerario, página de detalle propia ni buscador, y no participa de la grilla de destinos destacados del home.
- **Asistencia al viajero**: empresas de asistencia al viajero con las que trabaja la agencia (logo, descripción, botón de consulta por WhatsApp).
- **¿Quiénes somos?**: equipo, misión, estadísticas.
- **Contacto**: datos de contacto.
- **Blog**: implementado y funcional (grilla + detalle de nota, con URL compartible `?post=slug`), pero **oculto del menú por pedido del cliente** — el código sigue activo, solo hay que descomentar los links de nav (buscar "Blog oculto temporalmente" en `index.html`) para reactivarlo.
- **Detalle de paquete/grupal/miniturismo**: hero, itinerario de vuelo, selección de hotel (si hay hoteles cargados, con imagen genérica automática — ver abajo), resumen por ciudad, incluye/no incluye, excursiones, itinerario día a día (ordenado automáticamente por número de día, sin importar el orden de carga en el admin), precio y cuotas, botón de WhatsApp. El primer pago automático (cuando el paquete no tiene pagos personalizados cargados) es **40%** para Paquetes y Miniturismo, y **45%** para Grupales; si hay `pagos[]` explícitos cargados en el admin, se muestran esos en vez del cálculo automático. Las secciones sin contenido (descripción, vuelos, incluye/no incluye, etc.) se ocultan solas en vez de mostrarse vacías.
- **Badge especial**: ahora disponible en Paquetes, Miniturismo **y Grupales** (antes solo los primeros dos). Se muestra tanto en las tarjetas de categoría como en inicio/detalle.
- **Medio de traslado**: Paquetes, Grupales y Miniturismo tienen un selector aéreo/bus (`trasladoTipo`). En Grupales la tarjeta muestra un único tag "Vuelo" o "Bus" según ese campo (antes convivían un "Vuelo" fijo y el tag específico, duplicando la info). En Paquetes/Miniturismo se muestra el tag específico (✈️ Traslado aéreo / 🚌 Traslado en bus) además del tag "Vuelo incluido" propio de esas secciones (son campos independientes: uno es el medio de transporte, el otro si el paquete incluye vuelo).
- **Tag "Traslado"**: en Paquetes, Grupales y Miniturismo, refleja directamente el campo "Traslados in/out incluidos" (Sí/No) del admin — ya no se adivina buscando la palabra "traslado" en el listado de "¿Qué incluye?".
- **Guía / Coordinación (Grupales)**: no son campos propios, se derivan del listado de "¿Qué incluye?": si alguna línea menciona "guía"/"guia" aparece el tag "Guía", y si menciona "coordina" (coordinación/coordinador) aparece el tag "Coordinación" — pueden aparecer los dos juntos.
- **Activo/inactivo**: los ítems marcados como inactivos desde el admin no se muestran en el sitio público (filtrado en Paquetes, Grupales, Miniturismo, Quinceañeras, Testimonios, Destinos, Blog, Asistencia, Equipo y Servicios).
- **Estado de carga y errores de Supabase**: mientras cargan los datos se muestra un skeleton; si falla la carga se muestra un banner de error (ya no queda visible un catálogo de ejemplo hardcodeado ni falla en silencio).
- **Buscador global** (ícono de lupa en el nav): busca por título/destino en Paquetes y Grupales.
- **Botón flotante de WhatsApp**: visible en todas las páginas excepto en el detalle de paquete (que ya tiene su propio CTA).

## Panel de administración (admin.html)

Login con email + contraseña (Supabase Auth). Secciones:

- **Paquetes**, **Grupales**, **Miniturismo**: alta/edición/eliminación/duplicado. Comparten prácticamente todos los campos: imagen (+ vista previa), fechas (con selector de calendario, admite varias fechas de salida con precio propio cada una), precio, moneda, pagos en cuotas, itinerario de vuelo (con fecha por tramo), medio de traslado (aéreo/bus, en las tres secciones — ubicado junto a "Badge especial"/"Vuelo incluido"), ciudades del viaje, hoteles por ciudad (imagen genérica automática, no se carga URL a mano), toggle "Hotel incluido" (Sí/No, controla el tag "Hotel" de la tarjeta pública), toggle activo/inactivo (oculta el ítem del sitio público con un botón rápido), incluye/no incluye, excursiones, itinerario día a día, y (si están marcados como destacados) un campo "Orden en inicio" que define su posición en la grilla de destinos del home. Miniturismo siempre se guarda como nacional, sin selector de categoría. Ya no existe el campo de "estrellas" del hotel base (se eliminó junto con el resto de las estrellas de hotel). Grupales ahora también tiene badge especial (antes solo Paquetes/Miniturismo). Internamente, Paquetes y Miniturismo comparten funciones genéricas de alta/edición/guardado/borrado parametrizadas por "kind" (antes eran copias casi idénticas); Grupales sigue con las suyas propias. Validaciones al guardar: precio > 0, formato de URL de imagen, fecha de regreso no anterior a la de salida.
- **Quinceañeras**: catálogo simple, ya no un paquete completo — solo título, imagen (+ vista previa), descripción, link de Google Drive al PDF con más información y toggle activo/inactivo. Sin fechas, precio, hoteles, vuelos, pagos ni itinerario.
- **Testimonios**: nombre, viaje, texto, estrellas, toggle activo/inactivo (la foto es automática: un círculo con la inicial del nombre, no hay campo de URL de foto).
- **Destinos inicio**: tarjetas de destinos destacados en el home (país, ciudad, precio, tag, imagen, destacado grande, orden en inicio, toggle activo/inactivo).
- **Servicios (home)**: los ítems de "¿Por qué contratar con nosotros?" (ícono emoji, título, texto, toggle activo/inactivo).
- **Blog**: alta/edición de notas (oculto en el sitio público, ver arriba), con toggle activo/inactivo.
- **Asistencia al viajero**: empresas de asistencia (nombre, logo, descripción, teléfono, web, toggle activo/inactivo).
- **Estadísticas**: totales y ranking de vistas de paquetes / clicks a WhatsApp / vistas de blog, leídos desde la tabla `page_events` (ordenados por fecha de forma determinística), más una tabla de conversión por paquete (vistas vs. consultas por WhatsApp) para detectar qué paquetes generan interés pero no consultas.
- **Datos de contacto**: teléfono, email, dirección, redes, moneda por defecto, horario, legajo. Están conectados a Supabase y actualizan todos los links `wa.me` del sitio (número de WhatsApp centralizado).
- **Quiénes somos**: equipo (nombres, roles, fotos, toggle activo/inactivo), hero, misión y estadísticas del home — todo conectado a Supabase.
- **Seguridad**: cambio de contraseña del usuario logueado (vía Supabase Auth).
- **Carga de datos**: si falla la carga inicial desde Supabase, se bloquea el guardado (para no sobrescribir los datos reales en la nube con un estado vacío/parcial) y se muestra un banner hasta reintentar.

## Cómo trabajar en este proyecto

1. Editar `index.html` / `admin.html` directamente (no hay paso de build).
2. Probar abriendo los archivos en un navegador.
3. `git add` + `git commit` + `git push origin main`.
4. GitHub Pages redeploya solo en 1-2 minutos.

### Configurar Supabase desde cero (si hay que recrear el proyecto)

1. Crear proyecto en supabase.com.
2. Correr en el SQL Editor la creación de la tabla `site_data` (id text PK, value jsonb, updated_at) con policies de lectura pública / escritura autenticada, y la tabla `page_events` (id bigserial, type text, package_id text, package_title text, created_at) con policy de inserción pública y lectura autenticada.
3. Crear un usuario en Authentication → Users (ese es el login del admin).
4. Copiar Project URL y **anon public key** (nunca la `service_role`) a [supabase-config.js](supabase-config.js).

## Notas y decisiones a tener en cuenta

- **Moneda**: el selector de USD/$ en Paquetes es solo visual — cada paquete siempre muestra el precio en la moneda que tiene guardada (`p.moneda`). A pedido del cliente, **no hay conversión automática** por tipo de cambio (es muy variable y no se quiere depender de mantenerlo actualizado).
- **Grupales/Miniturismo y Paquetes comparten funciones de admin** (vuelos, pagos, hoteles, ciudades) parametrizadas por `listId` para evitar IDs duplicados en el DOM — al tocar esas funciones genéricas, verificar que no se rompa ninguno de los tres formularios. Quinceañeras ya **no** comparte estas funciones: es un formulario simple e independiente.
- **Datos legado**: campos agregados después de la migración a Supabase (categoría de grupales, ciudad de hoteles, toggle de hotel incluido, orden en inicio, medio de traslado, etc.) pueden faltar en registros viejos; el código tiene fallbacks para no ocultar contenido existente (por ejemplo, si un paquete viejo no tiene `hotelIncluido` guardado pero sí tiene hoteles cargados, igual muestra el tag "Hotel"), pero conviene revisar/resguardar esos registros desde el admin. El campo `activo` sigue el mismo criterio: se filtra con `activo !== false`, así que un registro viejo sin ese campo se considera activo por defecto.
- Reseñas de Google: se cargan a mano como Testimonios (copiando el texto real desde la ficha de Google Negocio) — no hay integración automática con la API de Google.
