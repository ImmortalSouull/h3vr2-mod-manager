# H3VR2 Mod Manager

[English](README.md) | [Русский](README.ru.md) | [Polski](README.pl.md) | [Deutsch](README.de.md) | **Español**

Un gestor de mods para **Hot Dogs, Horseshoes & Hand Grenades 2** (la versión de Quest) jugado en PC a través de **Venture**.
Un solo botón pone el cargador de mods en tu propia copia del juego; luego añades mods (`.qmod`), los activas,
los desactivas y los quitas en una sola ventana. Sin línea de comandos, sin herramientas de Android.

**Versión actual: 1.1.8.** Descargas: [Releases](https://github.com/ImmortalSouull/h3vr2-mod-manager/releases) · Nexus Mods (el enlace aparecerá aquí cuando se apruebe la página del juego).

> Hecho con IA (Claude) bajo la dirección del autor y probado por el autor. No está afiliado a los desarrolladores
> del juego, Meta ni Venture. Aquí no se guardan ni se distribuyen archivos del juego.

![](docs/images/mm_status_es.jpg)

![](docs/images/mm_mods_es.jpg)

## Ediciones

| Archivo | Qué incluye |
|---|---|
| `H3VR2-Mod-Manager-<ver>.zip` | El Mod Manager y el cargador de mods, **sin mods** |
| `H3VR2-Mod-Manager-prohands-<ver>.zip` | + [H3VR2: Hands of a Pro](https://github.com/ImmortalSouull/h3vr2-hands-of-a-pro) (animaciones tácticas de manos) |
| `H3VR2-Mod-Manager-cursed-<ver>.zip` | + [H3VR2: Cursed](https://github.com/ImmortalSouull/h3vr2-cursed) (cualquier cartucho, cargador y accesorio encaja en cualquier sitio) |
| `H3VR2-Mod-Manager-h3mp2-<ver>.zip` | + [H3MP2](https://github.com/ImmortalSouull/h3mp2) (cooperativo y PvP en red) y Cursed |

Todas las ediciones son el mismo programa y se actualizan solas a la siguiente versión de la misma edición. Más
adelante llegará una colección con todos nuestros mods.

## Qué hace

- Encuentra el juego y Venture por sí solo (cualquier unidad, cualquier versión de Venture).
- **Install loader**: añade el cargador de mods a **tu** copia del juego y conserva el original; **Restore original game** lo deshace.
- Página de mods: añade un `.qmod` (con el botón, arrastrando y soltando o con doble clic en el archivo), mira qué es y
  qué necesita, activa y desactiva mods, quítalos. Las dependencias se instalan solas.
- Páginas de ajustes para nuestros mods (Hands of a Pro, Cursed) con interruptores y deslizadores.
- Te avisa cuando el juego, Venture o el Mod Manager tienen una versión más nueva, y se actualiza solo.
- 5 idiomas: English, Русский, Polski, Deutsch, Español.
- **Herramientas:** comprobación de la instalación con reparación (también justo antes de jugar), volver cada mod a una de sus 3 versiones anteriores, registro de todos los cambios, perfiles de mods, copia de seguridad y restauración de tus partidas, «Collect logs» en un solo zip.
- Temas con tus propios colores.
- **Catálogo:** un [catálogo abierto de mods de H3VR2](https://github.com/ImmortalSouull/h3vr2-mod-catalog) dentro del programa: instalación con un clic, cualquier autor puede proponer su mod.

## Requisitos

- Windows 10 u 11 (la ventana usa Microsoft Edge WebView2, que forma parte de Windows).
- Tu propia copia comprada de H3VR2, versión del juego **20261210B**, en **Venture 0.3.0 (Alpha)**.
- **Solo PC / Venture.** El juego con mods no funciona en una Quest sin PC.

## Instalación

1. Descarga el zip de la edición que quieras desde Releases (o Nexus Mods), descomprímelo y ejecuta el `Setup.exe` que hay dentro.
   Windows puede decir "editor desconocido": **More info → Run anyway**. Se instala en
   `%LOCALAPPDATA%\Programs\H3VR2 Mod Manager` (sin permisos de administrador) con accesos directos en el escritorio y en el menú Inicio.
2. Cierra Venture y pulsa **Install** (la edición con un mod instala también ese mod).
3. Inicia H3VR2 en Venture.

Deshacer: página de mods → **Restore original game**, o Configuración de Windows → Aplicaciones → H3VR2 Mod Manager → Desinstalar.
Los archivos del juego nunca salen de tu PC.

## Informes de errores (se pueden desactivar)

Mientras la aplicación está abierta, envía su log al autor (Sentry, almacenado en la UE): lo que hace (instalaciones,
mods, errores), qué páginas y botones abres (nunca lo que escribes) y las versiones de la aplicación, el juego, Venture
y Windows. Del juego envía también el registro del juego de Venture: todas las líneas de nuestros mods, los errores y
bloqueos del juego, los FPS y los cierres inesperados (las partidas jugadas con la app cerrada se envían en su
siguiente inicio). Las rutas con tu nombre de usuario y las direcciones IP se ocultan. No se envían archivos del juego, partidas
guardadas ni datos de cuenta. Para desactivarlo: página Help → **Send diagnostic reports to the author**.

## Ayuda

Log del juego: `%LOCALAPPDATA%\Venture\logs\runtime-com.rustltd.h3vr2.log`. Log de la aplicación: página Help → **Program logs**.
Problemas con la aplicación: pestaña Bugs / comentarios en Nexus Mods, GitHub Issues o Discord **immortal_souul**.
Problemas con mods de otras personas: avisa a sus autores.

## Cómo se hizo (cómo se usó la IA)

El código del programa lo escribió el asistente de IA **Claude** (Anthropic) bajo mi dirección. Yo decidí qué debía
hacer y cómo debía verse, y probé cada versión en mi propio PC y visor. No se incluyen imágenes, modelos, texturas ni
audio generados por IA.

## Licencia

© 2026 ImmortalSouull. Todos los derechos reservados — H3VR2 Mod Manager **no es de código abierto**. Solo se publica
aquí en GitHub y en su página de Nexus Mods. Puedes usarlo, mostrarlo en vídeos y directos (indicando el nombre del
programa, su autor ImmortalSouull y la página de la que lo descargaste, con un enlace) y añadirlo a Nexus Collections.
Volver a subirlo, versiones modificadas, traducciones y reutilizar el código requieren mi permiso — Discord:
**immortal_souul**. Los mods de otras personas pertenecen a sus autores. Términos completos: [LICENSE](LICENSE);
componentes de terceros: [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt).
