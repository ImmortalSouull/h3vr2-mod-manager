# H3VR2 Mod Manager

[English](README.md) | [Русский](README.ru.md) | [Polski](README.pl.md) | [Deutsch](README.de.md) | **Español**

Un gestor de mods para **Hot Dogs, Horseshoes & Hand Grenades 2** en PC: con **Venture** (la versión de Quest)
o en **RETUBED** (el juego reconstruido para PC VR).
Un solo botón pone el cargador de mods en tu propia copia del juego; luego añades mods, los activas,
los desactivas y los quitas en una sola ventana. Sin línea de comandos, sin herramientas de Android.

**Versión actual: 1.3.0.1.** Descargas: [Releases](https://github.com/ImmortalSouull/h3vr2-mod-manager/releases) · Nexus Mods (el enlace aparecerá aquí cuando se apruebe la página del juego).
Lista de cambios de todas las versiones: [docs/CHANGELOG.md](docs/CHANGELOG.md) (en inglés).

> Hecho con IA (Claude) bajo la dirección del autor y probado por el autor. No está afiliado a los desarrolladores
> del juego, Meta ni Venture. Aquí no se guardan ni se distribuyen archivos del juego.

![](docs/images/mm_status_es.jpg)

![](docs/images/mm_mods_es.jpg)

![](docs/images/mm_new_es.jpg)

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

- Encuentra el juego, Venture y RETUBED por sí solo (cualquier unidad). Si tienes los dos, al iniciar pregunta dónde juegas; puedes elegir uno por defecto.
- **Instalar cargador**: añade el cargador de mods a **tu** copia del juego y conserva el original; **Restaurar juego original** lo deshace.
- Página de mods: añade un mod, `.qmod` para Venture o `.zip` para RETUBED (con el botón, arrastrando y soltando o con doble clic en el archivo), mira qué es y
  qué necesita, activa y desactiva mods, quítalos. Las dependencias se instalan solas.
- Páginas de ajustes para nuestros mods (H3MP2, Cursed, Hands of a Pro) con interruptores y deslizadores.
- Te avisa cuando el juego, Venture o el Mod Manager tienen una versión más nueva, y se actualiza solo.
- 5 idiomas: English, Русский, Polski, Deutsch, Español.
- **Página «Jugar» (con H3MP2):** únete a un servidor de tu red o con el código de un amigo y comprueba que tú y un amigo tenéis los mismos mods (enviaos una línea de texto; funciona también entre Venture y RETUBED).
- **Herramientas:** comprobación de la instalación con reparación (también justo antes de jugar), volver cada mod a una de sus 3 versiones anteriores (página «Mods», botón «Versiones anteriores»), registro de todos los cambios, perfiles de mods, copia de seguridad y restauración de tus partidas, «Reunir registros» en un solo zip.
- Dos estilos (Opciones → Estilo; sin H3MP2: Herramientas → Estilo): el clásico, con temas y tus propios colores, y uno nuevo como el búnker del juego. El menú de la muñeca en el juego lo sigue (con H3MP2 1.2.0 o posterior).
- **Catálogo:** un [catálogo abierto de mods de H3VR2](https://github.com/ImmortalSouull/h3vr2-mod-catalog) dentro del programa: instalación con un clic, cualquier autor puede proponer su mod.

## Requisitos

- Windows 10 u 11 (la ventana usa Microsoft Edge WebView2, que forma parte de Windows).
- Tu propia copia comprada de H3VR2, versión del juego **20261215C**, en **Venture 0.3.0** o posterior o en **RETUBED** creado con esa versión.
- **Solo PC.** El juego con mods no funciona en una Quest sin PC.

## Instalación

1. Descarga el zip de la edición que quieras desde Releases (o Nexus Mods), descomprímelo y ejecuta el `Setup.exe` que hay dentro.
   Windows puede decir "editor desconocido": **More info → Run anyway**. Se instala en
   `%LOCALAPPDATA%\Programs\H3VR2 Mod Manager` (sin permisos de administrador) con accesos directos en el escritorio y en el menú Inicio.
2. Venture: ciérralo y pulsa **Instalar cargador**. En la edición con un mod el botón lo nombra, por ejemplo **Instalar cargador y Cursed**, y lo instala también.
   RETUBED: deja que cree el juego una vez, luego pulsa **Activar mods** e instala el mod en la página de mods.
3. Inicia H3VR2.

Deshacer: página de mods → **Restaurar juego original**, o Configuración de Windows → Aplicaciones → H3VR2 Mod Manager → Desinstalar.
Los archivos del juego nunca salen de tu PC.

## Informes de errores (se pueden desactivar)

Mientras la aplicación está abierta, envía su log al autor (Sentry, almacenado en la UE): lo que hace (instalaciones,
mods, errores), qué páginas y botones abres (nunca lo que escribes) y las versiones de la aplicación, el juego, Venture
y Windows. Del juego envía también el registro del juego de Venture: todas las líneas de nuestros mods, los errores y
bloqueos del juego, los FPS y los cierres inesperados (las partidas jugadas con la app cerrada se envían en su
siguiente inicio). De forma temporal, mientras se optimiza H3MP2, tras cada partida con él se envían también lecturas de
memoria y FPS y la cantidad de RAM. Los apodos, los números de cuenta, las direcciones IP y las rutas con tu nombre de
usuario se quitan en tu PC antes de enviar; en su lugar el informe lleva un código aleatorio (Ayuda → Diagnóstico y privacidad,
puedes crear otro). No se envían archivos del juego, partidas
guardadas ni datos de cuenta. Para desactivarlo: página «Ayuda» → **Enviar informes de diagnóstico al autor**.

## Ayuda

Log del juego: `%LOCALAPPDATA%\Venture\logs\runtime-com.rustltd.h3vr2.log`. Log de la aplicación: página «Ayuda» → **Registros del programa**.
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
