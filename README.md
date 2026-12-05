# Hogar Santa Luisa de Marillac

[![Hogar Santa Luisa de Marillac — La Rita de Pococí, Costa Rica](img/compartir.jpg)](https://hogarsantaluisa.org)

[![Sitio](https://img.shields.io/badge/sitio-hogarsantaluisa.org-7b2b2b)](https://hogarsantaluisa.org)
[![SINPE Móvil](https://img.shields.io/badge/SINPE_M%C3%B3vil-6411--8130-e9822f)](https://hogarsantaluisa.org/#sinpe)
[![WhatsApp](https://img.shields.io/badge/WhatsApp-%2B506_6411--8130-25D366?logo=whatsapp&logoColor=white)](https://wa.me/50664118130)
[![Facebook](https://img.shields.io/badge/Facebook-Casa_Hogar-1877F2?logo=facebook&logoColor=white)](https://www.facebook.com/profile.php?id=61570569204436)
[![GitHub Pages](https://img.shields.io/badge/GitHub_Pages-publicado-222?logo=github)](https://github.com/CQuiros2/hogar-santa-luisa/deployments)

**Sitio / Website:** https://hogarsantaluisa.org

> **Trabajo Comunal Universitario (TCU)** de **Cristian Josué Quirós Lobo** ([CQuiros2](https://github.com/CQuiros2)), estudiante de **Bachillerato en Ingeniería de Software** de la **Universidad Latina de Costa Rica** (sede San Pedro), III cuatrimestre de 2026. Proyecto: plataforma web de donaciones y material informativo digital para la Fundación Misioneros Hijos de Santa Luisa de Marillac en el Espíritu Santo. Incluye análisis de necesidades, diseño y desarrollo del sitio, afiches y plantillas para redes, capacitación al personal y manual de usuario.
>
> *University community service project (TCU) by Cristian Josué Quirós Lobo, B.Sc. Software Engineering student at Universidad Latina de Costa Rica, 2026.*

[Español](#español) · [English](#english)

---

## Español

Sitio institucional y de donaciones de la **Fundación Misioneros Hijos de Santa Luisa de Marillac en el Espíritu Santo** (Hogar Santa Luisa de Marillac), en **La Rita de Pococí, Limón, Costa Rica**.

El hogar recibe a personas mayores de 18 años en situación de calle y de abandono. Además, el primer domingo de cada mes sale con voluntarios a dar de comer en la calle. Antes de este sitio, la fundación no tenía página web: se daba a conocer en persona y por su [página de Facebook](https://www.facebook.com/profile.php?id=61570569204436).

### Cómo ayudar

- **Donar dinero:** por SINPE Móvil al **6411-8130**, desde cualquier banco de Costa Rica. El hogar entrega recibo por cada donación.
- **Donar cosas:** comida, ropa, artículos de limpieza y de higiene. Se reciben en el hogar de lunes a sábado, de 8:00 a.m. a 4:00 p.m.
- **Ser voluntario:** escriba por WhatsApp al +506 6411-8130.

### Origen del proyecto

El sitio se hizo como **Trabajo Comunal Universitario (TCU)** de la Universidad Latina de Costa Rica, en el III cuatrimestre de 2026:

- **Estudiante:** Cristian Josué Quirós Lobo ([CQuiros2](https://github.com/CQuiros2)), Bachillerato en Ingeniería de Software.
- **Supervisor en la fundación:** Yeltquis González Castro, representante legal.
- **Gestor del TCU:** Lic. Davis Piedra Jirón.
- **Proyecto:** «Desarrollo de una plataforma web de donaciones y material informativo digital para la Fundación Misioneros Hijos de Santa Luisa de Marillac».

Los contenidos salen de las visitas al hogar, de las entrevistas con don Yeltquis y de un cuestionario que la fundación respondió. Las fotos son de las salidas del primer domingo; la fundación autorizó usarlas.

### Donación del dominio

**Cristian Quirós (CQuiros2)** donó al hogar **2 años de registro del dominio [hogarsantaluisa.org](https://hogarsantaluisa.org)** (del 4 de diciembre de 2026 al 4 de diciembre de 2028), registrado a nombre de la fundación. La dirección anterior de GitHub (cquiros2.github.io/hogar-santa-luisa) redirige al dominio.

### Qué tiene la página

- **Portada:** logo, ubicación y el mensaje de la fundación («Mirar el rostro de Cristo en los más pobres»).
- **Cifras:** personas atendidas, familias apoyadas, colaboradores y la salida mensual.
- **Quiénes somos:** historia, misión y visión.
- **Servicios:** lo que el hogar brinda cada día.
- **Galería:** fotos de las salidas. Al tocar una foto se abre en grande.
- **Lo más urgente:** la necesidad del momento.
- **Cómo ayudar:** una ficha destacada con el número SINPE (botón para copiarlo y para enviar el comprobante por WhatsApp), más donar cosas y ser voluntario.
- **Contacto:** WhatsApp, correo, dirección con enlace al mapa, horario y Facebook.
- **Formulario de contacto:** no necesita servidor. Arma el mensaje y lo abre en WhatsApp.

### Cómo está hecho

Es un sitio estático: HTML, CSS y un poco de JavaScript. No usa frameworks, base de datos ni proceso de compilación. Se publica con **GitHub Pages**, sin costo; el archivo `CNAME` conecta el dominio propio.

```
index.html     todo el contenido de la página
estilos.css    colores, letras y acomodo (tomados del logo: vino y naranja)
img/           logo y fotos
.nojekyll      le indica a GitHub Pages que publique los archivos tal cual
```

- **Primero el celular:** se revisó en anchos de 390 px y 1280 px, sin scroll hacia los lados.
- **Accesibilidad:** contraste de texto de 4.5:1 o más, navegación con teclado y texto alternativo en las fotos.
- **Fotos con nombres fijos:** cambiar una foto es reemplazar un archivo, sin tocar el código.

### Paleta de colores

Los colores salen del logo de la fundación: el **vino** de la cruz y el **naranja** de la llama. Todas las combinaciones de texto cumplen un contraste de 4.5:1 o más (WCAG AA).

| | Nombre | Variable CSS | Hex | Uso |
|---|---|---|---|---|
| ![#7b2b2b](https://img.shields.io/badge/-%20%20%20%20%20%20-7b2b2b?style=flat-square) | Vino | `--vino` | `#7b2b2b` | Color principal: botones, ficha SINPE, banda de cifras |
| ![#5a1d1d](https://img.shields.io/badge/-%20%20%20%20%20%20-5a1d1d?style=flat-square) | Vino oscuro | `--vino-oscuro` | `#5a1d1d` | Títulos y pie de página |
| ![#e9822f](https://img.shields.io/badge/-%20%20%20%20%20%20-e9822f?style=flat-square) | Naranja | `--naranja` | `#e9822f` | Acento: viñetas, bordes de enfoque (no se usa para texto) |
| ![#a8400e](https://img.shields.io/badge/-%20%20%20%20%20%20-a8400e?style=flat-square) | Naranja texto | `—` | `#a8400e` | Etiqueta «La Rita… Costa Rica» y afiches (contraste 5.7:1) |
| ![#fbf6ee](https://img.shields.io/badge/-%20%20%20%20%20%20-fbf6ee?style=flat-square) | Crema | `--crema` | `#fbf6ee` | Fondo de la página |
| ![#f4ebdd](https://img.shields.io/badge/-%20%20%20%20%20%20-f4ebdd?style=flat-square) | Tono | `--tono` | `#f4ebdd` | Fondo de secciones alternas |
| ![#e4d6c3](https://img.shields.io/badge/-%20%20%20%20%20%20-e4d6c3?style=flat-square) | Borde | `--borde` | `#e4d6c3` | Líneas y bordes de tarjetas |
| ![#2a211d](https://img.shields.io/badge/-%20%20%20%20%20%20-2a211d?style=flat-square) | Texto | `--texto` | `#2a211d` | Texto principal |
| ![#5f524a](https://img.shields.io/badge/-%20%20%20%20%20%20-5f524a?style=flat-square) | Texto suave | `--texto-suave` | `#5f524a` | Texto secundario (contraste 7:1) |
| ![#ffd9b3](https://img.shields.io/badge/-%20%20%20%20%20%20-ffd9b3?style=flat-square) | Durazno | `—` | `#ffd9b3` | Texto claro sobre vino, ficha SINPE (contraste 7.1:1) |

**Tipografía:** títulos en Georgia (serif) y texto en la fuente del sistema (`system-ui`, Segoe UI, Roboto). Bordes redondeados de 12 px.

### Cómo actualizarla

No hace falta saber programar:

1. **Textos, teléfono o lo urgente:** abra `index.html` con el Bloc de notas, busque el texto con Ctrl + F, cámbielo y guarde. El número también aparece como `50664118130` y `64118130`; si cambia, use Reemplazar (Ctrl + H) para cambiarlo en todos lados.
2. **Fotos:** guárdelas en `img/` con estos nombres exactos:
   - `fachada.jpg` es la foto principal; si no existe, se muestra el logo (así está hoy).
   - `reparacion.jpg` acompaña «Lo más urgente».
   - `galeria-1.jpg` a `galeria-6.jpg` son la galería.

   Publique solo fotos que la fundación autorice.
3. **Publicar el cambio:** en este repositorio, toque **Add file → Upload files**, arrastre los archivos cambiados y toque **Commit changes**. En uno o dos minutos la página se actualiza.

El manual de usuario completo, con capturas, se le entregó a la fundación en PDF junto con los afiches y las plantillas para redes sociales.

### Contacto de la fundación

- **WhatsApp y SINPE Móvil:** +506 6411-8130 (Yeltquis González Castro)
- **Correo:** casahogarsantaluisademarillac@gmail.com
- **Dirección:** del Liceo La Rita, 200 m oeste y 300 m noroeste. La Rita, Pococí, Limón, Costa Rica.
- **Horario:** lunes a sábado, de 8:00 a.m. a 4:00 p.m.

---

## English

Website of the **Fundación Misioneros Hijos de Santa Luisa de Marillac en el Espíritu Santo** (Hogar Santa Luisa de Marillac), a non-profit shelter in **La Rita de Pococí, Limón, Costa Rica**.

The shelter takes in adults (18+) who are homeless or have been abandoned, and every first Sunday of the month volunteers go out to serve hot meals on the street. Before this website, the foundation had no web presence beyond its [Facebook page](https://www.facebook.com/profile.php?id=61570569204436).

### How to help

- **Donate money:** via SINPE Móvil to **6411-8130**. SINPE is Costa Rica's instant bank transfer system, so it only works from Costa Rican banks. If you are abroad, please write on WhatsApp (+506 6411-8130) and they will tell you how to help.
- **Donate goods:** food, clothing, cleaning and hygiene products, delivered at the shelter Monday to Saturday, 8:00 a.m. to 4:00 p.m.
- **Volunteer:** contact them on WhatsApp at +506 6411-8130.

### About the project

The site was built as a **university community service project (TCU, Trabajo Comunal Universitario)** for Universidad Latina de Costa Rica, third term of 2026:

- **Student:** Cristian Josué Quirós Lobo ([CQuiros2](https://github.com/CQuiros2)), B.Sc. in Software Engineering.
- **Supervisor at the foundation:** Yeltquis González Castro, legal representative.
- **TCU coordinator:** Davis Piedra Jirón.

Content comes from visits to the shelter, interviews and a questionnaire answered by the foundation. The photos show the monthly street outings and are used with the foundation's permission.

### Domain donation

**Cristian Quirós (CQuiros2)** donated **two years of registration of the domain `hogarsantaluisa.org`** ([hogarsantaluisa.org](https://hogarsantaluisa.org), December 4, 2026 to December 4, 2028), registered in the foundation's name. The old GitHub address redirects to it.

### How it is built

A static site: plain HTML, CSS and a small amount of JavaScript (contact form that opens WhatsApp, photo viewer, copy-to-clipboard for the SINPE number). No frameworks, database or build step. Hosted for free on **GitHub Pages**.

- Mobile first, checked at 390 px and 1280 px with no horizontal scrolling.
- Accessible: text contrast of at least 4.5:1, keyboard navigation and alt text on every photo.
- Photos use fixed file names (`img/fachada.jpg`, `img/reparacion.jpg`, `img/galeria-1.jpg` to `galeria-6.jpg`), so the foundation can replace them without touching the code.

### Color palette

Colors come from the foundation's logo: the **wine** of the cross and the **orange** of the flame. All text pairs meet a contrast ratio of at least 4.5:1 (WCAG AA).

| | Name | CSS variable | Hex | Use |
|---|---|---|---|---|
| ![#7b2b2b](https://img.shields.io/badge/-%20%20%20%20%20%20-7b2b2b?style=flat-square) | Vino | `--vino` | `#7b2b2b` | Primary: buttons, SINPE card, stats band |
| ![#5a1d1d](https://img.shields.io/badge/-%20%20%20%20%20%20-5a1d1d?style=flat-square) | Vino oscuro | `--vino-oscuro` | `#5a1d1d` | Headings and footer |
| ![#e9822f](https://img.shields.io/badge/-%20%20%20%20%20%20-e9822f?style=flat-square) | Naranja | `--naranja` | `#e9822f` | Accent: bullets, focus outlines (not used for text) |
| ![#a8400e](https://img.shields.io/badge/-%20%20%20%20%20%20-a8400e?style=flat-square) | Naranja texto | `—` | `#a8400e` | Small orange text, posters (5.7:1 contrast) |
| ![#fbf6ee](https://img.shields.io/badge/-%20%20%20%20%20%20-fbf6ee?style=flat-square) | Crema | `--crema` | `#fbf6ee` | Page background |
| ![#f4ebdd](https://img.shields.io/badge/-%20%20%20%20%20%20-f4ebdd?style=flat-square) | Tono | `--tono` | `#f4ebdd` | Alternate section background |
| ![#e4d6c3](https://img.shields.io/badge/-%20%20%20%20%20%20-e4d6c3?style=flat-square) | Borde | `--borde` | `#e4d6c3` | Lines and card borders |
| ![#2a211d](https://img.shields.io/badge/-%20%20%20%20%20%20-2a211d?style=flat-square) | Texto | `--texto` | `#2a211d` | Body text |
| ![#5f524a](https://img.shields.io/badge/-%20%20%20%20%20%20-5f524a?style=flat-square) | Texto suave | `--texto-suave` | `#5f524a` | Secondary text (7:1 contrast) |
| ![#ffd9b3](https://img.shields.io/badge/-%20%20%20%20%20%20-ffd9b3?style=flat-square) | Durazno | `—` | `#ffd9b3` | Light text on wine, SINPE card (7.1:1 contrast) |

**Typography:** Georgia (serif) for headings, system font (`system-ui`, Segoe UI, Roboto) for body text. 12 px rounded corners.

### Contact

- **WhatsApp / SINPE Móvil:** +506 6411-8130 (Yeltquis González Castro)
- **Email:** casahogarsantaluisademarillac@gmail.com
- **Address:** del Liceo La Rita, 200 m oeste y 300 m noroeste. La Rita, Pococí, Limón, Costa Rica.
- **Hours:** Monday to Saturday, 8:00 a.m. to 4:00 p.m.
