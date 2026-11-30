# Prompt mejorado — "Hasta el 24" (calendario de adviento digital)

> Versión revisada del prompt original. Cambios principales marcados con **[NUEVO]** o **[CORREGIDO]**.

Actúa como un desarrollador frontend senior y diseñador UI/UX. Crea una página web interactiva en **un solo archivo `index.html`** (todo el CSS y JavaScript integrados; la única dependencia externa permitida es Google Fonts, siempre con fuentes de respaldo) que funcione como un **calendario de adviento digital romántico y navideño** para mi novia. Debe ser *mobile-first*, verse impecable en un celular (iPhone y Android, de 360 px en adelante) y sentirse como un regalo artesanal y mágico. Se publicará en **GitHub Pages**, así que debe funcionar como sitio estático sin servidor.

## 1. Estilo visual y paleta
- **Paleta:** rojo navideño `#B31B2C`, fucsia `#E83E8C`, rosa pastel `#FFB6C1`, menta `#4ECDC4`, blanco crema `#FFFDF7`, dorado `#D4AF37` / `#F9E076`. Defínela como variables CSS (`:root`).
- **Tipografías:** cursiva caligráfica (*Great Vibes*) para títulos y frases; *Playfair Display* para números y encabezados; *Quicksand* para texto largo.
- **Encabezado:** franja blanco crema con borde inferior **festoneado** (CSS puro) y sombra suave; título **"Hasta el 24"** en cursiva; debajo, un moño rosado en SVG inline y las etiquetas **"PARA ALEJANDRA"** y **"DE PARTE DE ENGEL"**.
- **[NUEVO]** Debajo del encabezado, una línea dinámica: "Faltan X días para Nochebuena", "¡Hoy es Nochebuena!" o "El calendario empieza el 1 de diciembre".
- **Fondo y marco:** rojo con textura de puntitos en CSS, marco con borde rosado y esquinas ornamentadas.

## 2. Cuadrícula (24 casillas)
- `CSS Grid` con `grid-auto-flow: dense`: **4 columnas en celular, 6 en pantallas grandes**. Tamaños variados (1x1, 2x1, 1x2, 2x2) en **orden desordenado pero fijo** (que no cambie al recargar).
- Cada caja: color de la paleta + patrón CSS puro (lunares, rayas diagonales, tartán, zig-zag), cintas cruzadas tipo regalo, **ícono SVG navideño/romántico** y el número en un **círculo crema** con tipografía serif.
- **Día 24:** ancho completo al final, **dorado metálico con destello animado** y la etiqueta **"Nochebuena"**.
- **[NUEVO]** La casilla del día de hoy (si no está abierta) late suavemente para invitar a tocarla.
- **[NUEVO]** Las casillas son `<button>` accesibles (con `aria-label`), áreas táctiles de al menos 44 px.

## 3. Interactividad
- **[CORREGIDO] Bloqueo por fecha:** una casilla se abre si la fecha actual es **igual o posterior al día N de diciembre del año configurado** (`CONFIG.anio`). Así, después de Navidad (enero) siguen todas abiertas en vez de volver a bloquearse.
- **Antes de tiempo:** animación *shake* + *toast* tierno con un mensaje aleatorio de `CONFIG.mensajesToastBloqueado`.
- **Apertura:** animación de la caja (las cintas se sueltan y la caja gira en 3D) y luego un **modal tipo postal** con:
  1. **La frase romántica del día** en un recuadro con comillas doradas (los 24 días).
  2. **La sorpresa del día** y un botón para cerrar (también se cierra con el fondo o la tecla Esc).
- **Estado guardado (`localStorage`):** las abiertas se ven destapadas, más suaves y con insignia de corazón. **[NUEVO]** Los vales canjeados también se recuerdan.
- **Ambiente:** botón flotante 🎵 arriba a la derecha que activa/silencia una **caja de música generada con Web Audio API** (melodía de dominio público, p. ej. *Noche de paz*); solo suena tras un toque (política de autoplay de los navegadores). Fondo con **copos de nieve y corazones** en `<canvas>`, ligero, que se pausa cuando la pestaña no está visible.
- **Gran final (día 24):** **confeti** dorado, rojo y rosa en toda la pantalla + carta especial de Nochebuena.
- **[NUEVO]** Respeta `prefers-reduced-motion` (menos animación para quien lo tenga activado).

## 4. Configuración fácil de editar
Al inicio del `<script>`, un bloque `const CONFIG = { ... }` muy comentado con:
- `nombreElla`, `nombreTu`, `anio`, `mensajesToastBloqueado`, **[NUEVO]** `whatsapp` (opcional, para que pueda responder los retos con un botón).
- Arreglo `dias` con **24 objetos rellenos**. Todos llevan `frase` (24 frases únicas) y un `tipo`:
  1. `carta`: dedicatoria o poema corto.
  2. `foto`: Polaroid con pie de foto. **[CORREGIDO]** Las fotos van en la carpeta `fotos/` del repositorio (ej. `fotos/dia05.jpg`); si la foto aún no existe se muestra un marcador bonito, nunca una imagen rota.
  3. `cancion`: reproductor decorativo (vinilo girando), título, artista, una nota personal y botón para abrir en YouTube/Spotify. **[CORREGIDO]** En vez de copiar letras (tienen derechos de autor), una nota tuya sobre por qué esa canción te recuerda a ella.
  4. `vale`: cupón con borde punteado tipo ticket y botón "Canjear".
  5. `recuerdo`: fecha + historia especial.
  6. `reto`: pregunta o reto tierno.
  7. `juego`: al menos **"Rasca y gana"** (`<canvas>` táctil, se revela al rascar ~50 %) y **trivia de pareja** de 3 preguntas con puntaje final.

## 5. Modo de prueba **[COMPLETADO]**
- `https://USUARIO.github.io/hasta-el-24/?test` → desbloquea todas las casillas, muestra una franja "Modo prueba" con botón para reiniciar, y **usa un almacenamiento separado** para que tus pruebas no marquen casillas como abiertas en el modo real.
- `?test&dia=10` → simula que hoy es 10 de diciembre (para probar el bloqueo).
- La URL normal (sin `?test`) es la que se le envía a ella.

## 6. Entrega **[NUEVO]**
- Repositorio público `hasta-el-24` en GitHub con `index.html`, carpeta `fotos/` y un `README.md` que explique cómo editar el contenido, subir fotos y probar.
- GitHub Pages activado desde la rama `main` (carpeta raíz).
