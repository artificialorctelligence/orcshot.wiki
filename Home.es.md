[English](Home) | **Español** | [Français](Home.fr) | [Deutsch](Home.de) | [Українська](Home.uk) | [हिन्दी](Home.hi) | [日本語](Home.ja) | [中文](Home.zh)

# Inicio

Bienvenido al wiki de Orcshot: material de referencia complementario enlazado desde el propio diálogo de Ayuda de la aplicación (menú Editar → Ayuda).

## Instalación

**Desde el PPA** (Ubuntu 24.04 LTS, Ubuntu 26.04 LTS, y distribuciones basadas en Ubuntu como Linux Mint):

```
sudo add-apt-repository ppa:artificialorctelligence/orcshot
sudo apt update
sudo apt install orcshot
```

Consulte el [README principal](https://github.com/artificialorctelligence/orcshot#installing) si prefiere compilarlo desde el código fuente.

## Hacer una captura de pantalla

Orcshot captura desde el menú del icono de la bandeja o mediante atajos de teclado globales, configurables en Preferencias → General → Configurar atajos de teclado y ofrecidos automáticamente la primera vez que ejecuta Orcshot (Cinnamon es el único que configura los atajos por usted; en los demás escritorios tendrá que asignarlos manualmente en la configuración de teclado del propio escritorio).

| Modo | Atajo predeterminado | Qué hace |
|---|---|---|
| Capturar región | <kbd>Print</kbd> | Arrastre para seleccionar un área rectangular de la pantalla. |
| Capturar la pantalla completa | <kbd>Ctrl</kbd>+<kbd>Print</kbd> | Captura todo, en todos los monitores. |
| Capturar la ventana activa | <kbd>Alt</kbd>+<kbd>Print</kbd> | Captura la ventana que tenga el foco en ese momento. |
| Capturar ventana... | *(sin atajo predeterminado)* | Elija de forma interactiva una ventana concreta, incluso una que no tenga el foco. |
| Repetir la última región | <kbd>Shift</kbd>+<kbd>Print</kbd> | Vuelve a capturar exactamente la misma área de la pantalla que su última Capturar región, sin tener que volver a seleccionarla. |

Después de cada captura se abre el selector de destino (descrito [más abajo](#destinations)): no hay ningún modo que salte directamente a un destino de forma automática.

## Las herramientas y sus submodos

La mayoría de las herramientas de la barra hacen una sola cosa. Tres de ellas —Resaltar, Ofuscar y Recortar— son en realidad una familia de submodos relacionados que comparten un mismo botón de la barra y una misma tecla; al pulsar el botón (o su tecla) se recupera el último submodo que haya utilizado. Para cambiar entre los submodos de una herramienta, use la lista desplegable situada junto a su panel de estilo.

### Todas las herramientas de un vistazo

| | Herramienta | Qué hace |
|---|---|---|
| ![Seleccionar](icons/select.png) | Seleccionar | Haga clic en una forma para seleccionarla, arrástrela para moverla o arrastre sobre el lienzo vacío para seleccionar varias formas a la vez con un recuadro elástico. |
| ![Rectángulo](icons/rectangle.png) | Rectángulo | Dibuja un rectángulo (mantenga Shift para un cuadrado). |
| ![Elipse](icons/ellipse.png) | Elipse | Dibuja una elipse (mantenga Shift para un círculo). |
| ![Línea](icons/line.png) | Línea | Dibuja una línea recta. |
| ![Mano alzada](icons/freehand.png) | Mano alzada | Dibuja una línea a mano alzada que sigue su cursor, como un bolígrafo. |
| ![Flecha](icons/arrow.png) | Flecha | Dibuja una flecha recta que apunta desde donde empieza a arrastrar hasta donde suelta. |
| ![Texto](icons/text.png) | Texto | Añade un cuadro de texto editable. |
| ![Globo de texto](icons/speech_bubble.png) | Globo de texto | Un cuadro de texto dentro de un globo, como en los cómics. La cola comienza donde empieza a arrastrar. |
| ![Etiqueta numerada](icons/step_label.png) | Etiqueta numerada | Coloca un círculo numerado que se incrementa automáticamente cada vez que añade otro, para etiquetar los pasos de una secuencia. |
| ![Emoji](icons/emoji.png) | Emoji | Inserta un emoji como una forma editable y redimensionable: haga doble clic sobre él y use el selector o el teclado de emojis de su sistema para cambiarlo. |
| ![Resaltar](icons/highlight_group.png) | Resaltar (H) | Un botón, cuatro submodos: [véase más abajo](#highlight-h). |
| ![Ofuscar](icons/obfuscate_group.png) | Ofuscar (O) | Un botón, cuatro submodos: [véase más abajo](#obfuscate-o). |
| ![Recortar](icons/crop_group.png) | Recortar (C) | Un botón, tres submodos: [véase más abajo](#crop-c). |
| ![Redimensionar](icons/resize.png) | Redimensionar (Z) | Un efecto sobre toda la imagen, no una forma dibujada: redimensiona el lienzo entero. |

<a id="highlight-h"></a>
### ![Resaltar](icons/highlight_group.png) Resaltar (H)

La lista desplegable de modos situada junto al panel de estilo permite elegir entre ellos solo por su nombre: no hay un icono distinto para cada modo, solo el botón Resaltar que se muestra arriba.

#### Submodos

| Modo | Qué hace |
|---|---|
| Resaltar | Aplica un color sólido de rotulador sobre el área seleccionada, como un marcador fluorescente; el resto de la imagen queda intacto. |
| Foco de atención | En sentido contrario: aclara y desenfoca todo lo que queda *fuera* de la selección, de modo que la atención recaiga en lo que hay dentro al atenuar todo lo demás. |
| Foco a color | La misma dirección «hacia fuera» que Foco de atención, pero desaturando a escala de grises todo lo que está fuera de la selección. |
| Ampliación | Amplía en el sitio el área seleccionada, como una lupa. |

<a id="obfuscate-o"></a>
### ![Ofuscar](icons/obfuscate_group.png) Ofuscar (O)

Suprime u oculta el área seleccionada. Igual que en Resaltar, la lista desplegable de modos muestra solo nombres, sin un icono por modo.

#### Submodos

Se enumeran aquí de mayor a menor seguridad, siguiendo el mismo orden que la propia lista desplegable:

| Modo | Qué hace | Seguridad |
|---|---|---|
| Relleno sólido | Sustituye por completo el área por un color sólido (opcionalmente con un texto de etiqueta predefinido, p. ej. «SUPRIMIDO»). No se puede recuperar nada del contenido original. | **La más segura**: recomendada para cualquier contenido sensible |
| Mezcla de colores | Sustituye el área por ruido sintético ajustado a su color general. Resiste los ataques de reconstrucción conocidos (p. ej. Depix), aunque todavía podría deducirse un tono dominante. | Moderadamente segura |
| Pixelado | El clásico efecto de mosaico «pixelar». | **No es segura**: reconstruible con herramientas disponibles públicamente (Depix, unredacter), incluso con el refuerzo de ruido propio de esta aplicación |
| Desenfoque | Desenfoque gaussiano. | **No es segura**: reconstruible con herramientas disponibles públicamente |

Pixelado y Desenfoque son cosméticos, no una supresión real: no los use para nada que necesite mantener realmente en privado. Relleno sólido es la opción recomendada siempre que el contenido importe.

<a id="crop-c"></a>
### ![Recortar](icons/crop_group.png) Recortar (C)

A diferencia de Resaltar y Ofuscar, Recortar es una transformación de toda la imagen, no una forma dibujada: cambia el lienzo en sí. Igual que antes, la lista desplegable de modos muestra solo nombres, sin un icono por modo.

#### Submodos

| Modo | Qué hace |
|---|---|
| Predeterminado | Conserva solo los píxeles que hay dentro de su selección y descarta todo lo que queda fuera: el comportamiento habitual de «recortar a este rectángulo». |
| Vertical | Elimina una banda vertical de toda la altura y vuelve a unir las mitades izquierda y derecha restantes; resulta útil para quitar una columna no deseada del centro de una imagen sin tocar sus bordes. |
| Horizontal | La misma idea, pero eliminando una banda horizontal de toda la anchura. |

## Preferencias

Accesibles desde el propio menú del icono de la bandeja o desde el menú Editar del editor, están divididas en cinco pestañas:

- **General**: el idioma (véase [Idioma](#language) más abajo), el tamaño de los iconos, la ejecución de Orcshot al iniciar sesión, qué editor de imágenes externo utilizar, si el editor pregunta si desea guardar antes de cerrarse, la configuración de los atajos de teclado y con qué frecuencia (si es que lo hace) Orcshot busca actualizaciones en segundo plano.
- **Captura**: si el puntero del ratón se incluye en las capturas, la lupa que se muestra al seleccionar una región, y el sonido de cámara o la notificación que se reproducen después de capturar.
- **Salida**: el patrón del nombre de archivo (una mezcla de marcadores `${...}` al estilo de Greenshot y códigos `%` de strftime; haga clic en el botón `?` situado junto al campo para ver la lista completa), el contador de archivos, el formato principal de guardado, si la ruta del archivo se copia al portapapeles después de guardar, la ubicación para guardar y los ajustes de calidad JPEG y de reducción de colores.
- **Destinos**: véase más abajo.
- **Impresora**: la disposición de la página (reducir, ampliar, girar o centrar para ajustar; fecha y hora en el pie de página) y el modo de color (color completo, escala de grises forzada o blanco y negro forzado).

<a id="destinations"></a>
### Destinos

Después de cada captura, Orcshot muestra un selector para decidir qué hacer con ella. Siempre hay cinco destinos integrados:

| Destino | Qué hace |
|---|---|
| Copiar al portapapeles | Copia la imagen al portapapeles del sistema. |
| Guardar | Guarda de forma silenciosa en la carpeta de capturas que haya configurado (Preferencias), con un nombre de archivo con marca de tiempo. |
| Guardar como... | Abre un selector de archivos para guardar donde prefiera. |
| Editar... | Abre la imagen en el editor propio de Orcshot. |
| Imprimir | Envía la imagen a una impresora. |

También puede añadir sus propios **comandos externos**: cualquier programa que deba ejecutarse sobre la imagen capturada, por ejemplo un editor externo, un optimizador o un script de subida. Puede gestionarlos desde Preferencias → Destinos, que está dividido en dos listas: **Predeterminado** (los cinco destinos integrados de arriba, cada uno con una casilla para ocultarlo del selector) y **Externos** (sus propios comandos, con Añadir/Editar/Eliminar).

#### Añadir un comando externo

Al hacer clic en Añadir se ofrecen dos modos:

- **Buscar aplicación** busca entre las aplicaciones que tiene instaladas —Snap, Flatpak y las instaladas de forma nativa— y rellena el comando por usted: elija un resultado, revise los campos ya rellenados y guarde. Es la forma más sencilla de añadir algo como GIMP, Krita o un optimizador de imágenes que ya tenga en el sistema.
- **Añadir comando** es el formulario simple, para todo lo que Buscar aplicación no cubra: un script o un programa que la búsqueda no encuentre (introduzca el comando y, si hace falta, los argumentos; `{0}` en Argumentos se sustituye por la ruta del archivo de la imagen capturada).

#### Aplicaciones detectadas automáticamente

La primera vez que se ejecuta Orcshot, comprueba si están LibreOffice, OpenOffice, Krita y GIMP (mediante la misma detección que usa la búsqueda de Buscar aplicación: instalación nativa, Snap o Flatpak, y la más reciente si hay más de una) y añade automáticamente como destinos de comando externo las que encuentre, de modo que estén disponibles desde el principio sin ninguna configuración. Esto solo ocurre una vez: si después elimina alguna, no volverá a aparecer, y nunca se sobrescribe un comando que usted mismo ya haya añadido con el mismo nombre.

## Guardar su trabajo y volver a abrirlo

Guardar como `.orcshot` conserva cada forma que haya dibujado como una capa editable propia, en lugar de una imagen aplanada: al volver a abrirlo (Archivo → Abrir, o haciendo doble clic en el archivo desde su gestor de archivos) continuará justo donde lo dejó. Guardar como PNG, JPEG, etc. aplana todo en una imagen simple que ya no se puede seguir editando.

<a id="language"></a>
## Idioma

Orcshot está disponible en inglés, español, francés, alemán, ucraniano, hindi, japonés y chino. De forma predeterminada sigue la configuración de idioma de su propio sistema, sin necesidad de configurar nada.

Para usar un idioma distinto del predeterminado del sistema (o para forzar el inglés en un sistema que no esté en inglés), elíjalo explícitamente en Preferencias → General → Idioma. Orcshot le pedirá que reinicie para aplicarlo. En Wayland, el propio menú del icono de la bandeja también está traducido y sigue esa misma opción de Preferencias, con independencia del idioma de su sistema.

¿Quiere corregir una traducción o añadir un idioma nuevo? Consulte [TRANSLATING.es.md](https://github.com/artificialorctelligence/orcshot/blob/main/TRANSLATING.es.md) en el repositorio: no hace falta programar ni tocar el código fuente.

## ¿Por qué el icono de la bandeja en Wayland solo tiene una acción de clic?

En X11, el icono de la bandeja de Orcshot admite comportamientos distintos para el clic izquierdo y el derecho: el clic izquierdo inicia de inmediato una captura de región y el clic derecho abre el menú completo.

En Wayland, el icono de la bandeja usa una implementación subyacente distinta, con una limitación real y bien conocida del proyecto original: una vez que hay un menú asociado al icono, cualquier clic —izquierdo o derecho— abre ese mismo menú. No hay forma de configurar una división del tipo «el clic hace X y el clic derecho hace Y» como sí permite X11. Está documentado en el proyecto original: [launchpad.net/bugs/1910521](https://bugs.launchpad.net/bugs/1910521).

Esto no es un fallo de Orcshot ni algo que se pueda arreglar desde el código de esta aplicación: es una limitación de la plataforma, del propio protocolo de iconos de bandeja en Wayland. Si quiere una captura de región con un solo clic, use en su lugar el atajo de teclado global (configurable en Preferencias), que se comporta igual con independencia del entorno de escritorio.
