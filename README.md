# Pet Glamour

Página de Pet Glamour, peluquería y tienda de mascotas en el barrio El Salvador, Medellín.
Es una sola página estática: sin cuentas, sin base de datos y sin nada que compilar. Todos los botones abren el WhatsApp de la tienda con el mensaje ya escrito.

Hecha por ALS DevStudio.

## Estructura

```
public/
  index.html   la página: textos, estilos y el formulario de citas
  img/         fotos (antes y después, productos)
  vista-previa.jpg   la imagen que sale al compartir el enlace
  fonts/       Lobster, Montserrat y Figtree (licencia SIL Open Font)
```

## Verla en el computador

```
python3 -m http.server 8000 --directory public
```

Y abrir http://localhost:8000

## Cambios frecuentes

Todo está en `public/index.html`:

- **Horario:** buscar `Por confirmar`.
- **Precio del baño:** buscar `60.000` (sale en los servicios y en las preguntas).
- **Productos:** la lista `class="repisa"`. Cada foto es cuadrada, de 460 px, en `public/img/`.
- **Número de WhatsApp:** buscar `573238052522`.

## Publicar

Cloudflare Pages publica la carpeta `public/` en https://petglamour.pages.dev cada vez que se sube un cambio a la rama `main`. No hay que compilar nada.
Mientras sea una demo lleva `noindex` para que no salga en Google; hay que quitar esa línea cuando la tienda la apruebe.
