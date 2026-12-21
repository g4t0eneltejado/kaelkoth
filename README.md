# kaelkoth

Codes para Leyendas de Kaelkoth, por g4t0.

## hilo-de-ariadna

Regalo para Aurelia de Tárraco. Ocho monedas, una por tema; la cadena se rompe en el mar y, al tocar el agua, una ola la devuelve unida a la moneda NOSTOS.

- `code-foro.txt`: el code para pegar en el post. Va en una sola línea a propósito, porque el foro convierte los saltos en `<br>`. Las frases se pueden cambiar ahí mismo.
- `regalo30.css`, `fondo27.jpg`, `nostos28.jpg`, `ola.webp`: estilos y arte. El code los carga desde la rama `main` por jsDelivr; no cambies nombres ni carpeta, y no pongas el repo en privado.
- `index.html`: vista previa.

### Monedas

Cada moneda es `<a class="hda-n hda-nX" href="...">`. Al pasar el ratón se ilumina y lleva a su tema.

- Para poner una foto, mete `<img src="URL">` dentro de la etiqueta.
- NOSTOS (`hda-n9`) es una `<i>`, así que solo se ilumina. Cuando haya tema nuevo, cámbiala por `<a class="hda-n hda-n9 hda-x" href="/tXXXX-...">` y se encenderá al pasar el ratón por ella.
