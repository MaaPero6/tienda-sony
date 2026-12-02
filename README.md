# Tienda Online Sony — práctica de Diseño de Interfaces Web

Tienda de productos PlayStation construida con **HTML, CSS y Bootstrap 5.3**, **sin una sola línea de JavaScript**. Práctica de la asignatura *Diseño de Interfaces Web* (2.º DAW, IES Kursaal).

**Web publicada:** https://tienda.maapernet.com  ·  **Repositorio:** https://github.com/MaaPero6/tienda-sony

![Portada](docs/portada.png)

## Plantillas oficiales de Bootstrap utilizadas

Los ejemplos sobre los que está montada la web están en la carpeta `referencias/`: son los **ficheros oficiales de Bootstrap 5.3.9** (`examples/album`, `product`, `checkout`, `heroes`, `headers`, `footers`, `breadcrumbs`, `features`), copiados sin modificar para poder comparar.

| Fichero | Plantillas de las que se toman elementos | Total | Qué se ha tomado |
|---|---|---|---|
| `index.html` | headers · heroes · album · footers | 4 | barra superior con el logo; bloque de presentación con botones; rejilla `row-cols-1 row-cols-sm-2 row-cols-md-3`; pie de tres columnas |
| `producto.html` | headers · breadcrumbs · product · footers | 4 | menú; migas de pan; ficha a dos columnas con tabla y formulario; pie |
| `carrito.html` | headers · breadcrumbs · footers | 3 | menú; migas de pan; pie. La tabla es propia (no hay plantilla de carrito) |
| `checkout.html` | headers · checkout · footers | 3 | menú; formulario `col-md-7 col-lg-8` con resumen `col-md-5 col-lg-4`; pie |
| `factura.html` | headers · breadcrumbs · footers | 3 | menú; migas de pan; pie. La tabla y los totales son propios |
| `nosotros.html` | headers · features · footers | 3 | menú; bloque de presentación con tarjetas de tres columnas; pie |
| `contacto.html` | headers · breadcrumbs · footers | 3 | menú; migas de pan; pie. El formulario usa componentes de formulario de Bootstrap |

El enunciado pide un **mínimo de tres plantillas** para el proyecto: aquí cada página lleva al menos tres identificables y el conjunto suma ocho.

Además se usan componentes sueltos, también de la documentación oficial: `badge`, `card`, `table`, `list-group`, `input-group`, `form-check`, `blockquote` y `details/summary`.

> Nota de honestidad: las páginas **no son copias literales** de los ejemplos. Se han reescrito con el mismo esqueleto y las mismas clases, cambiando el contenido, el idioma y quitando el JavaScript que traían algunos ejemplos. En `referencias/` están los originales para poder compararlos.

## Contenido del temario (CSS)

Todo en `styles.css`, comentado bloque a bloque:

- **Selectores**: de elemento, clase, id, descendiente, de atributo (`a[href^="http"]`), pseudo-clases (`:hover`, `:focus-within`, `:invalid`, `:nth-child`) y pseudo-elementos (`::selection`, `::marker`, `::before`).
- **Texto**: `letter-spacing`, `line-height`, `text-transform`, `max-width` de lectura.
- **Imágenes**: `object-fit`, `aspect-ratio`, `filter`, `border-radius`, `transition`.
- **Tablas**: `border-collapse`, `border-spacing`, `caption-side`, `thead/tbody/tfoot`, cebreado con `nth-child`.
- **Contenedores**: variables CSS en `:root`, `box-shadow`, `border-radius`, rejilla propia con `display: grid` y `auto-fit`, y `@media print` para la factura.

## Sin JavaScript

- Navegación con enlaces normales (sin menú colapsable).
- «Añadir al carrito» con un `<form>` + `<select>` que lleva a `carrito.html`.
- Validación con `required`, `type="email"`, `pattern` y `minlength`.
- Preguntas frecuentes con `<details>` y `<summary>`.
- El carrito es una página con el pedido escrito: sin JS no hay contador en tiempo real.

## Estructura

```
.
├── index.html · producto.html · carrito.html · checkout.html
├── factura.html · nosotros.html · contacto.html
├── styles.css
├── bootstrap.min.css   (Bootstrap 5.3.3 descargado: funciona sin internet)
├── images/             (15 fotos de producto)
├── referencias/        (ejemplos oficiales de Bootstrap 5.3.9, sin modificar)
└── docs/               (capturas para este README)
```

## Ver la web en local

Abre `index.html` en el navegador, o sírvela con:

```bash
python3 -m http.server 8080
```

## Autor

Miguel Ángel Antúnez Ruiz y Salah Rachid · 2.º DAW · IES Kursaal (Cádiz).

Las marcas citadas pertenecen a sus propietarios. Proyecto académico: ningún pedido es real.
