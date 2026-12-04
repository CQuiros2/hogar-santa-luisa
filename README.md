# Hogar Santa Luisa de Marillac — sitio web

Sitio institucional y de donaciones de la **Fundación Misioneros Hijos de Santa Luisa de Marillac en el Espíritu Santo** (Hogar Santa Luisa de Marillac), en La Rita de Pococí, Limón, Costa Rica.

**Sitio publicado:** https://cquiros2.github.io/hogar-santa-luisa/

El hogar recibe a personas mayores de 18 años en situación de calle y de abandono. Además, el primer domingo de cada mes sale con voluntarios a dar de comer en la calle. Antes de este sitio, la fundación no tenía página web: se daba a conocer en persona y por su [página de Facebook](https://www.facebook.com/profile.php?id=61570569204436).

## Origen del proyecto

El sitio se hizo como **Trabajo Comunal Universitario (TCU)** de la Universidad Latina de Costa Rica, en el III cuatrimestre de 2026:

- **Estudiante:** Cristian Josué Quirós Lobo, Bachillerato en Ingeniería de Software.
- **Supervisor en la fundación:** Yeltquis González Castro, representante legal.
- **Gestor del TCU:** Lic. Davis Piedra Jirón.
- **Proyecto:** «Desarrollo de una plataforma web de donaciones y material informativo digital para la Fundación Misioneros Hijos de Santa Luisa de Marillac».

Los contenidos salen de las visitas al hogar, de las entrevistas con don Yeltquis y de un cuestionario que la fundación respondió. Las fotos son de las salidas del primer domingo; la fundación autorizó usarlas.

## Qué tiene la página

- **Portada:** el mensaje de la fundación («Mirar el rostro de Cristo en los más pobres») y botones para ayudar.
- **Cifras:** personas atendidas, familias apoyadas, colaboradores y la salida mensual.
- **Quiénes somos:** historia, misión y visión.
- **Servicios:** lo que el hogar brinda cada día.
- **Galería:** fotos de las salidas. Se oculta sola si no hay fotos.
- **Lo más urgente:** la necesidad del momento (hoy, pintura y reparaciones).
- **Cómo ayudar:** donar cosas, donar dinero por SINPE Móvil y ser voluntario.
- **Contacto:** WhatsApp, correo, dirección, horario y Facebook.
- **Formulario de contacto:** no necesita servidor. Arma el mensaje y lo abre en WhatsApp.
- **Botón de WhatsApp** siempre visible.

## Cómo está hecho

Es un sitio estático: HTML, CSS y unas pocas líneas de JavaScript para el formulario. No usa frameworks, base de datos ni proceso de compilación. Se publica con **GitHub Pages**, sin costo y sin vencimiento.

```
index.html     todo el contenido de la página
estilos.css    colores, letras y acomodo (tomados del logo: vino y naranja)
img/           logo y fotos
.nojekyll      le indica a GitHub Pages que publique los archivos tal cual
```

Criterios que se siguieron:

- **Primero el celular:** la mayoría de las personas va a abrir la página desde el teléfono. Se revisó en anchos de 390 px y 1280 px, sin scroll hacia los lados.
- **Accesibilidad:** el contraste de los textos es de 4.5:1 o más, se puede navegar con el teclado y las fotos tienen texto alternativo.
- **Fotos con nombres fijos:** cambiar una foto es reemplazar un archivo, sin tocar el código.

## Cómo actualizarla

No hace falta saber programar:

1. **Cambiar un texto, el teléfono o lo urgente:** abra `index.html` con el Bloc de notas, busque el texto con Ctrl + F, cámbielo y guarde. El número de WhatsApp también aparece como `50664118130` en los enlaces; si cambia, use Reemplazar (Ctrl + H) para cambiarlo en todos lados.
2. **Fotos:** guárdelas en `img/` con estos nombres exactos:
   - `fachada.jpg` es la foto principal; si no existe, se muestra el logo (así está hoy).
   - `reparacion.jpg` acompaña «Lo más urgente».
   - `galeria-1.jpg` a `galeria-6.jpg` son la galería.

   Publique solo fotos que la fundación autorice.
3. **Publicar el cambio:** en este repositorio, toque **Add file → Upload files**, arrastre los archivos cambiados y toque **Commit changes**. En uno o dos minutos la página se actualiza.

El manual de usuario completo, con capturas, se le entregó a la fundación en PDF junto con los afiches y las plantillas para redes sociales.

## Dominio propio (opcional)

Si la fundación quiere una dirección propia, se compra el dominio y se conecta en **Settings → Pages → Custom domain**. GitHub da el certificado HTTPS gratis.

## Contacto de la fundación

- **WhatsApp y SINPE Móvil:** 6411-8130 (Yeltquis González Castro)
- **Correo:** casahogarsantaluisademarillac@gmail.com
- **Dirección:** del Liceo La Rita, 200 m oeste y 300 m noroeste
- **Horario:** lunes a sábado, de 8:00 a.m. a 4:00 p.m.
