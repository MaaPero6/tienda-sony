# Tienda Online Sony — práctica de Diseño de Interfaces Web

Tienda de productos PlayStation construida con **HTML, CSS y Bootstrap 5.3**, **sin una sola línea de JavaScript**. Es la práctica de la asignatura *Diseño de Interfaces Web* (2.º DAW, IES Kursaal).

**Web publicada:** https://tienda.maapernet.com

![Portada](docs/portada.png)

## Qué se ha trabajado

- **Cinco plantillas de Bootstrap** y más: `headers`, `heroes`, `album`, `product`, `checkout`, `footers`, `about` y `contact`.
- **Rejilla responsive** con `row-cols-1 row-cols-sm-2 row-cols-md-3`.
- **Componentes**: tarjetas, insignias, migas de pan, tablas, formularios, desplegables, `details`/`summary`.
- **CSS propio**: variables, selectores de atributo y descendientes, pseudo-clases (`:hover`, `:focus-within`, `:invalid`, `:nth-child`), pseudo-elementos (`::selection`, `::marker`, `::before`), `object-fit`, `aspect-ratio`, `filter`, tablas con `caption`/`tfoot`, y estilos de impresión con `@media print`.

## Páginas

| Fichero | Contenido | Plantilla base |
|---|---|---|
| `index.html` | Portada, catálogo de 15 productos, preguntas frecuentes | heroes + album |
| `producto.html` | Ficha de producto: características, opiniones, relacionados | product |
| `carrito.html` | Carrito con tabla de líneas y totales | album |
| `checkout.html` | Datos de envío y pago con validación HTML | checkout |
| `factura.html` | Factura con desglose de IVA | album |
| `nosotros.html` | Presentación del equipo y reparto de tareas | about |
| `contacto.html` | Formulario de contacto | contact |

## Sin JavaScript

Toda la interacción se resuelve con lo que trae el navegador:

- Navegación con enlaces normales (sin menú colapsable).
- Cantidad y «añadir al carrito» con un `<form>` + `<select>` que lleva a `carrito.html`.
- Validación del formulario con `required`, `type="email"`, `pattern`, `minlength`.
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
├── images/          (15 fotos de producto)
└── docs/            (capturas para este README)
```

## Ver la web en local

No necesita servidor ni instalación: abre `index.html` en el navegador, o si prefieres servirlo:

```bash
python3 -m http.server 8080
```

## Autor

Miguel Ángel Antúnez Ruiz y Salah Rachid · 2.º DAW · IES Kursaal (Cádiz).

Las marcas citadas pertenecen a sus propietarios. Proyecto académico: ningún pedido es real.
