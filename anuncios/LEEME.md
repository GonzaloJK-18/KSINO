# Anuncios de KSINO

El juego lee `anuncios.json` al abrir. Lo que cambies ahí les llega a todos sin sacar otra versión (GitHub puede tardar unos 5 minutos en mostrarlo).

Cada anuncio lleva:

- `id`: un nombre único, sin espacios. Con un `id` nuevo aparece otra vez la etiqueta "Nuevo".
- `img`: el nombre de la imagen, guardada en esta carpeta (`.webp`, `.png` o `.jpg`, de menos de 1.5 MB, casi cuadrada). Para cambiar una imagen, súbela con **otro nombre**.
- `y`: qué parte de la imagen se ve en la franja, de 0 (arriba) a 100 (abajo).
- `f`: color de fondo de la franja, como `#4a0f24`.
- `ve`: a dónde lleva el botón: `sobres`, `album`, `vitrina`, `junta`, `tienda`, `amigos` (desde la 2.44), `perfil` o `cfg`. Sin `ve` no hay botón.
- `es` y `en`: los textos. `corto` va en la franja (hasta 26 letras); `tit`, `txt` y `boton`, al abrirlo.

Opcionales:

- `desde` y `hasta`: fechas para que salga o se quite solo, como `"2026-12-31T18:00:00-06:00"`.
- `min`: versión mínima del juego, como `"2.40"`.

Se muestran hasta 10, en el orden de la lista.
