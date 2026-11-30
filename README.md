# 🎁 Hasta el 24 — para Alejandra, de parte de Engel

Calendario de adviento digital: 24 casillas, una por cada día de diciembre, cada una con una frase de amor y una sorpresa (cartas, fotos, canciones, vales, recuerdos, retos y mini-juegos).

## Cómo se ve
Ábrelo desde el celular en la URL de GitHub Pages:
`https://<tu-usuario>.github.io/hasta-el-24/`

## Cómo editar el contenido
Todo está en `index.html`, dentro del bloque `const CONFIG = { ... }` al inicio del `<script>`:
- `nombreElla`, `nombreTu`, `anio`
- `whatsapp`: tu número (solo dígitos, con código de país) para que aparezca un botón para responderte. Déjalo vacío para ocultarlo.
- `dias`: los 24 días. Busca los ✏️ — son los textos que conviene personalizar con historias reales de ustedes.
- Trivia (día 13): `ok` es el índice de la respuesta correcta (0 = primera opción).

## Fotos
Las fotos están en la carpeta `fotos/` y se conectan en CONFIG (campo `foto`):
- Día 5 → `fotos/IMG_1641.JPEG`
- Día 11 → `fotos/IMG_2692.JPEG`
- Día 18 → `fotos/IMG_7911.JPEG`

GitHub distingue mayúsculas: `.JPEG` no es lo mismo que `.jpg`.

Si una foto aún no está, se muestra un marcador bonito en vez de una imagen rota. Usa fotos de menos de ~500 KB para que carguen rápido.

## Modo de prueba
- `…/hasta-el-24/?test` → todas las casillas desbloqueadas + botón para reiniciar.
- `…/hasta-el-24/?test&dia=10` → simula que hoy es 10 de diciembre.

El modo prueba guarda su progreso aparte, así que no afecta el calendario real.

> ⚠️ El repositorio es público (GitHub Pages gratis lo requiere): cualquiera con el enlace puede ver el contenido, y ella podría "espiar" las sorpresas leyendo el código. 😉
