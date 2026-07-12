# SpaceSweep — Releases

Este repositorio solo aloja los instaladores compilados de **SpaceSweep**
para descarga pública. El código fuente vive en un repo privado — este
repo existe aparte porque GitHub no permite que los assets de un Release
sean públicos si el repo del código es privado.

**Descargar:** https://spacesweep.pages.dev

## Qué es SpaceSweep

Una app de escritorio para Windows que analiza tu disco (con
[WizTree](https://www.diskanalyzer.com/download) o con un escaneo propio
integrado) y te muestra qué carpetas son basura segura de borrar —
cachés, temporales, registros de programas — clasificadas en:

- 🟢 **Verde**: confianza alta, se limpian sin revisar una por una.
- 🟡 **Amarilla**: vale la pena revisar antes de confirmar (nunca se
  borran solas).

Cada carpeta detectada muestra además una explicación en lenguaje simple
de qué es, pensada para gente que no es programadora. Vos seguís teniendo
control total: nada se borra sin que lo confirmes (salvo que programes
limpieza automática, y ahí solo toca carpetas Verde, siempre con un aviso
previo cancelable de 20 segundos).

## ⚠️ Aviso de Windows SmartScreen

El instalador y la versión portable **no tienen firma digital paga**
todavía (ver el porqué más abajo), así que la primera vez que los
ejecutes Windows puede mostrar "Windows protegió tu PC". Es normal en
software sin firma comercial — hacé clic en **"Más información" →
"Ejecutar de todas formas"**. No es un virus; el código es de este
proyecto y podés revisar los cambios de cada versión más abajo.

## Historial de versiones

### v1.1.0 (2026-07-12)

**Correcciones de seguridad** (a partir de un incidente real: limpiar
carpetas Verde llegó a romper NVIDIA Broadcast, que dejó de arrancar
hasta reinstalarlo, y desconectó una sesión de Microsoft Teams):

- La regla que reconocía cachés de apps de mensajería (Teams/Slack/
  Discord/Zoom) tenía un error que la hacía confundir la carpeta real de
  sesión de login (`Local Storage`) con una caché descartable — corregido.
- La carpeta genérica "Temp"/"tmp" pasó de limpiarse automáticamente
  (Verde) a pedir confirmación (Amarilla): algunos programas (como NVIDIA
  Broadcast) guardan ahí archivos que no se vuelven a descargar solos.
- Nueva categoría de aviso: las pocas carpetas confirmadas que **no se
  recuperan solas** si se borran (hoy solo NVIDIA Broadcast) quedan
  marcadas aparte con un ícono de advertencia, separadas del resto.
- Los diálogos de confirmación ahora recuerdan cerrar los programas
  abiertos antes de limpiar.

**Funciones nuevas:**

- **Auto-actualización**: un ícono verde avisa cuando hay una versión
  nueva disponible (menú Ayuda → "Buscar actualizaciones..." para
  chequear a mano). Descarga el instalador y lo abre con un clic.
- **Soporte multi-disco**: si instalaste juegos o programas en otro disco
  para no llenar `C:`, SpaceSweep ahora también encuentra cachés/
  temporales/registros ahí (incluyendo Steam Libraries en otro disco),
  sin escanear el disco entero. También protege tus carpetas personales
  (Documentos, Descargas, etc.) si las moviste a otro disco.
- **Explicaciones en lenguaje simple**: cada carpeta detectada muestra
  ahora una columna "Qué es esto" con una descripción en español llano,
  no solo el nombre técnico de la regla.
- Corregido: el botón "Cancelar" del aviso de limpieza automática
  programada quedaba cortado y no se veía completo.

### v1.0.1 (2026-07-10)

- Sistema de temas visuales: **Simple** (claro, moderno) y **Vintage**
  (papel envejecido, tipografía serif), elegible al instalar o en
  cualquier momento desde el menú "Tema".
- Rediseño del sitio de descarga a juego con el tema Vintage.

### v1.0.0 (2026-07-10)

Primera versión pública. Incluye:

- Análisis vía CSV de WizTree o escaneo propio del disco (sin depender de
  WizTree).
- Clasificación Verde/Amarilla por patrones, no rutas fijas — funciona
  igual en cualquier máquina Windows.
- Editor de reglas personalizadas desde la interfaz, sin tocar código.
- Idioma español e inglés.
- Historial de limpiezas y tendencias entre análisis.
- Limpieza automática programada (Task Scheduler de Windows), solo
  carpetas Verde, siempre con aviso previo cancelable.
- Instalador (Inno Setup) y versión portable de archivo único.

## Por qué no está firmado digitalmente

Se investigó a fondo si existe alguna forma de evitar el aviso de
SmartScreen sin pagar un certificado de firma de código (~$70-250 USD/año
en una CA comercial). La única opción realmente gratuita
([SignPath Foundation](https://signpath.org/)) exige que el código fuente
sea público bajo una licencia de código abierto reconocida — este
proyecto mantiene su código fuente privado por ahora, así que no
califica. Publicar la app a través de la Microsoft Store (que también
firma gratis) tampoco es viable: ese modelo bloquea el borrado de
carpetas del sistema (`C:\Windows\`, `Program Files`) que es justamente
la función central de esta app. Por eso, mientras tanto, se decidió
dejarla sin firmar — la reputación de SmartScreen se va a ir construyendo
sola con el tiempo a medida que más gente la descargue y ejecute sin
problemas.
