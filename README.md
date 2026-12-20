# kaelkoth

Codes para Leyendas de Kaelkoth, por g4t0.

## hilo-de-ariadna

Regalo para Aurelia de Tárraco.

- `code-foro.txt`: el code para pegar en el post. Va en una sola línea a propósito, porque el foro convierte los saltos en `<br>`.
- `hilo-apagado.jpg` y `hilo-encendido.jpg`: el arte. El code las carga desde la rama `main` por jsDelivr, así que no hay que cambiarles el nombre ni la carpeta.
- `hilo.css`: los estilos y posiciones. El code lo carga también desde `main`.
- `index.html`: vista previa.

### Poner una foto en una moneda

Cada moneda tiene un hueco vacío, `<i class="hda-f hda-f1"></i>`. Mete dentro una imagen:

    <i class="hda-f hda-f1"><img src="URL"></i>

Los huecos van en este orden: Vindicatio, Per obscurum, Prima Lux, Solstitium, Lumen in tenebris, Mare sanguineum, Aurelia, Lucio. Si se deja vacío, se ve el relieve.
