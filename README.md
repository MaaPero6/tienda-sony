# Tienda Online Sony — práctica de Diseño de Interfaces Web

Tienda de productos PlayStation construida con **HTML, CSS y Bootstrap 5.3**, **sin una sola línea de JavaScript**. Es la práctica de la asignatura *Diseño de Interfaces Web* (2.º DAW, IES Kursaal).

**Web publicada:** https://tienda.maapernet.com

![Portada](docs/portada.png)

## Plantillas de Bootstrap usadas en cada fichero

El enunciado pide un mínimo de **tres plantillas** de Bootstrap para el proyecto. Aquí se han usado **ocho**, y cada página lleva al menos tres identificables:

| Fichero | Plantillas | Total | Dónde se ve cada una |
|---|---|---|---|
| `index.html` | headers · heroes · album · footers | 4 | menú superior con logo; bloque de presentación con botones; rejilla de 15 tarjetas; pie de tres columnas |
| `producto.html` | headers · breadcrumbs · product · footers | 4 | menú; migas de pan; ficha a dos columnas con tabla y formulario; pie |
| `carrito.html` | headers · breadcrumbs · footers | 3 | menú; migas de pan; tabla del carrito con `tfoot`; pie |
| `checkout.html` | headers · checkout · footers | 3 | menú; formulario de envío y pago con resumen lateral; pie |
| `factura.html` | headers · breadcrumbs · footers | 3 | menú; migas de pan; documento con tablas y totales; pie |
| `nosotros.html` | headers · about · footers | 3 | menú; presentación del equipo con tarjetas y tabla; pie |
| `contacto.html` | headers · contact · footers | 3 | menú; formulario con ficha de contacto al lado; pie |

Además se usan componentes sueltos de otras páginas de la documentación: `badge`, `card`, `table`, `list-group`, `input-group`, `breadcrumb`, `form-check`, `details/summary` y `blockquote`.

## Contenido del temario (CSS)

Todo está en `styles.css`, comentado bloque a bloque:

- **Selectores**: de elemento, clase, id, descendiente, de atributo (`a[href^="http"]`), pseudo-clases (`:hover`, `:focus-within`, `:invalid`, `:nth-child`) y pseudo-elementos (`::selection`, `::marker`, `::before`).
- **Texto**: `letter-spacing`, `line-height`, `text-transform`, `max-width` de lectura.
- **Imágenes**: `object-fit`, `aspect-ratio`, `filter`, `border-radius`, `transition`.
- **Tablas**: `border-collapse`, `border-spacing`, `caption-side`, `thead/tbody/tfoot`, cebreado con `nth-child`.
- **Contenedores**: variables CSS en `:root`, `box-shadow`, `border-radius`, rejilla propia con `display: grid` y `auto-fit`, y `@media print` para imprimir la factura.

## Sin JavaScript

Toda la interacción se resuelve con lo que trae el navegador:

- Navegación con enlaces normales (sin menú colapsable).
- «Añadir al carrito» con un `<form>` + `<select>` que lleva a `carrito.html`.
- Validación del formulario con `required`, `type="email"`, `pattern` y `minlength`.
- Preguntas frecuentes con `<details>` y `<summary>`.
- El carrito es una página con el pedido escrito: sin JS no hay contador en tiempo real.

## Estructura

```
.
├── index.html
├── producto.html
├── carrito.html
├── checkout.html
├── factura.html
├── nosotros.html
├── contacto.html
├── styles.css
├── bootstrap.min.css   (Bootstrap 5.3.3 descargado: la web funciona sin internet)
├── images/             (15 fotos de producto)
└── docs/               (capturas para este README)
```

## Ver la web en local

No necesita servidor ni instalación: abre `index.html` en el navegador. Si prefieres servirla:

```bash
python3 -m http.server 8080
```

## Autor

Miguel Ángel Antúnez Ruiz y Salah Rachid · 2.º DAW · IES Kursaal (Cádiz).

Las marcas citadas pertenecen a sus propietarios. Proyecto académico: ningún pedido es real.
