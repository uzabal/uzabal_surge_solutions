# UZABAL SURGE SOLUTIONS — Sitio institucional

Sitio institutional estático de una sola página. HTML, CSS y JavaScript vanilla,
sin build, sin framework, sin dependencias y sin backend.

> Eslogan: Ingeniería que protege. Confianza que permanece.

## Dominio y despliegue

Dominio: **https://uzabal.com**

El sitio se publica como sitio estático desde la rama `main` a través de GitHub Pages.
La configuración DNS está en Cloudflare Registrar. Se incluye `.nojekyll` para servir
los archivos sin procesamiento Jekyll.

Las rutas del HTML y del CSS son relativas, así que funcionan igual en local, en un
subdirectorio y en el dominio propio.

Canonical, hreflang, `og:url`, `og:image`, `sitemap.xml` y `robots.txt` usan
`https://uzabal.com`.

## Ejecutar en local

```bash
python3 -m http.server 8000
```

Abrir `http://localhost:8000`.

## Arquitectura

```
index.html          Página completa: header, hero, especialidades, productos,
                    selección orientativa, servicios de ingeniería, recursos
                    técnicos, cómo trabajamos, Nosotros, contacto y footer
styles.css          Reset, layout, componentes y responsive
styles-premium.css  Identidad visual premium y ajustes de legibilidad
styles-ad.css       Estilos complementarios del paquete entregado (referencia)
script.js           Menú, pestañas de productos, selector orientativo, reveal
                    y envío del formulario por WhatsApp
assets/             Logotipos, imágenes, vistas previas y PDF
docs/referencia/    Capturas, análisis visual, Brief y Manual (uso interno)
```

Los enlaces de los CSS y del JS llevan parámetro de versión para forzar la recarga
cuando se actualizan.

## Formulario y WhatsApp

El botón «Enviar consulta» valida los campos, arma un mensaje con los datos y abre
WhatsApp con `https://wa.me/595984423617`. No envía correos, no guarda datos y no
requiere backend. El número está en `script.js`.

Los correos de ventas y soporte figuran como enlaces `mailto:` en Contacto.

## Documentos e imágenes

En `assets/` están las imágenes usadas por la versión entregada y los documentos
descargables: tres fichas técnicas y la guía rápida de instalación. Se enlazan desde
la sección Recursos técnicos y desde el footer.

En `docs/referencia/` se conservan el Brief y el Manual Integral de Identidad como
fuentes internas, sin enlace público. El Manual aporta el texto institucional de
«Nosotros»: origen, misión, visión y valores.

Ver `assets/README.md` para el detalle de cada archivo.

## Pendiente

- Verificar Google Search Console para el dominio uzabal.com. Idealmente la hace
  Felipe como dueño del dominio y agrega acceso delegado; también se puede verificar
  con un registro TXT en Cloudflare. Falta el archivo de verificación o el registro TXT.
- Publicar los últimos cambios locales: canonical y SEO ya apuntan a uzabal.com,
  pero la versión publicada todavía tiene las URLs de GitHub Pages en `sitemap.xml`,
  `robots.txt`, canonical y Open Graph.
- Unificar los nombres de dos imágenes de Servicios: el HTML local usa
  `servicio_sobretensiones.jpeg` y `servicio-consultoria.jpeg`, que no existen en
  el servidor; allí están las versiones `.jpg`.
- Confirmar con Felipe el número definitivo de WhatsApp: en `script.js` está
  `595984423617`, distinto del número usado en versiones anteriores.
- Actualizar `<lastmod>` de `sitemap.xml` y quitar los comentarios que aún mencionan
  GitHub Pages.
- Enlaces de Instagram y Facebook: pendientes, sin enlaces inventados.
- Logotipo vectorial definitivo: se usa el PNG entregado.
- Dirección/zona de atención y datos profesionales: solo si Felipe decide publicarlos.
