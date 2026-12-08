MISSION ALERT V1.2 - PROTOTIPO ACTUALIZADO

CONTENIDO
- index.html: estructura de la aplicación
- styles.css: apariencia visual
- app.js: teclado, validación, sonidos y administración de códigos
- Sonidos de victoria y error: permiten seleccionar audios independientes desde el dispositivo; ambos se guardan localmente mediante IndexedDB.
- manifest.webmanifest: configuración instalable PWA
- sw.js: caché para funcionamiento sin conexión tras la primera carga
- icon.svg: icono provisional

PRIMER USO
1. Abre index.html en un navegador para una prueba local básica. La instalación PWA y el modo offline requieren servir los archivos desde HTTPS o localhost.
2. Pulsa el engranaje para abrir Configuración.
3. Añade códigos de 4 a 8 dígitos (máximo 12).
4. Vuelve al teclado, introduce un código y pulsa ENTER.
5. En Configuración, selecciona archivos de audio independientes para personalizar la victoria y el error; puedes escucharlos o restaurar los sonidos originales.
6. Al acertar un código se abre una ventana deslizante desde abajo con el mensaje configurado; ciérrala con X o CONTINUAR.

IMPORTANTE
- Los códigos se guardan en el almacenamiento local del navegador de ese dispositivo.
- Los sonidos iniciales son provisionales y están generados con tonos; no incluyen audio de Happy Wheels. Puedes seleccionar archivos de audio propios para victoria y error desde Configuración. Ambos audios personalizados y los códigos se almacenan localmente en el dispositivo/navegador.
- Para instalar como PWA y usar offline, publica esta carpeta en un hosting HTTPS (por ejemplo GitHub Pages) y abre el enlace con Chrome en Android. Después usa el menú de Chrome > Añadir a pantalla de inicio / Instalar aplicación.
- No borres los datos del sitio ni el almacenamiento del navegador si quieres conservar los códigos.
- Prototipo inicial: probar en el dispositivo real antes de usarlo en una actividad en vivo.
