# Mass & Balance Vector Studio

## Publicar en GitHub Pages

1. Crea un repositorio de GitHub y sube el contenido de esta carpeta a la rama `main`, en la raíz (`/`).
2. En el repositorio, abre **Settings > Pages**.
3. En **Build and deployment**, selecciona **Deploy from a branch**.
4. Elige la rama **main** y la carpeta **/ (root)**; pulsa **Save**.
5. Cuando termine la publicación, GitHub mostrará la URL del sitio. El patrón habitual es:
   - Repositorio de proyecto: `https://<usuario>.github.io/<repositorio>/`
   - Repositorio de usuario/organización: `https://<usuario>.github.io/`

Abre `mb_vector_studio.html` desde esa URL.

## Privacidad y procesamiento

El PDF que se abre en la herramienta se procesa localmente en el navegador. No se carga ni se envía a un servidor. Para usar la herramienta publicada, descarga aquí los archivos del sitio; las bibliotecas PDF.js también se sirven desde este mismo sitio.

## Archivos PDF.js

Los archivos `pdf.min.js` y `pdf.worker.min.js` se incluyen localmente junto al HTML. El HTML los carga mediante rutas relativas.
