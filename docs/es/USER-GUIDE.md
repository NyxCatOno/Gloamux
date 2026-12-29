# Guía de usuario de Gloamux

[English](../en/USER-GUIDE.md) · [繁體中文](../zh-TW/USER-GUIDE.md) · [简体中文](../zh-CN/USER-GUIDE.md) · [日本語](../ja/USER-GUIDE.md) · [Español](USER-GUIDE.md) · [Volver al README](../../public-profile/README.es.md)

**Gloamux Plus** incluye un navegador integrado, grabación del terminal y de las ventanas, búsqueda semántica sin conexión y comparación de resultados en el registro de sesiones. El centro de control permite revisar planes y acciones del agente, restaurar archivos modificados, consultar informes, conceder permisos temporales y definir reglas por entorno. Consulte las novedades en el [sitio web](https://gloamux.gloamkit.net/es/). Para usar Team, inicie sesión en la aplicación.

Esta guía explica cómo usar Gloamux desde la primera conexión. Al final encontrarás referencias de los menús, los atajos de teclado, los ajustes y los comandos.

**Gloamux 2.1.23** · Ya puedes continuar el inicio de sesión tras cerrar el panel de cuenta y desvincular un número de serie de Plus.

Tanto en Free como en Plus, activa **Guardar el historial de conexiones** y **Registrar comandos** para guardar la salida de los comandos que Gloamux reconoce. Comprueba el estado del registro con `gloamux history status`. Ejecuta `gloamux history export report.json "deploy" --search-output` para exportar las sesiones cuyos comandos o resultados contengan «deploy».

Plus permite hacer búsquedas semánticas sin conexión, comparar resultados y sincronizar conexiones personales, carpetas y algunos ajustes de forma cifrada mediante iCloud. Las contraseñas, claves y registros quedan excluidos.

## Índice

- [Instalación y primer inicio](#instalación-y-primer-inicio)
1. [La ventana](#1-la-ventana)
2. [Conexiones y árbol de sesiones](#2-conexiones-y-árbol-de-sesiones)
3. [SSH](#3-ssh)
4. [Contraseñas, claves y bóveda](#4-contraseñas-claves-y-bóveda)
5. [Terminal](#5-terminal)
6. [Pestañas, paneles y ventanas](#6-pestañas-paneles-y-ventanas)
7. [Archivos](#7-archivos)
8. [Escritorio remoto](#8-escritorio-remoto)
9. [Otras conexiones](#9-otras-conexiones)
10. [Automatización](#10-automatización)
11. [Seguridad](#11-seguridad)
12. [Importación, exportación y copias de seguridad](#12-importación-exportación-y-copias-de-seguridad)
13. [Apariencia y texto](#13-apariencia-y-texto)
14. [Integración con el Mac](#14-integración-con-el-mac)
15. [Agentes de IA (MCP)](#15-agentes-de-ia-mcp)
16. [Actualizaciones](#16-actualizaciones)
17. [Menús](#17-menús)
18. [Atajos de teclado](#18-atajos-de-teclado)
19. [Ajustes](#19-ajustes)
20. [Referencia de la línea de comandos](#20-referencia-de-la-línea-de-comandos)
21. [Ayuda, comentarios y solución de problemas](#21-ayuda-comentarios-y-solución-de-problemas)

## Instalación y primer inicio

Gloamux requiere macOS 14 o posterior y un Mac con chip de Apple (M1 o posterior).

1. Abra la imagen de disco de Gloamux y arrastre Gloamux a Aplicaciones.
2. Abra Gloamux desde Aplicaciones. Consulte las [notas de la versión](https://gloamux.gloamkit.net/es/releases/).
3. Elija **Archivo › Nueva conexión** (⇧⌘N) para añadir su primer servidor, o importar sesiones existentes desde el menú **Nueva conexión** de la barra de herramientas › **Importar sesiones** (ver [Importar sesiones](#importar-sesiones)).

El espacio de trabajo predeterminado es `~/Library/Application Support/Gloamux` en la versión y `~/Library/Application Support/Gloamux Dev` en los paquetes de desarrollo.

Para eliminar Gloamux, déjelo y mueva **Gloamux.app** a la Papelera. Sus sesiones, registros y contraseñas guardadas permanecen en la carpeta de datos anterior hasta que la elimine.

Cuando abre el espacio de trabajo predeterminado, **Primeros pasos** muestra cinco demos silenciosos que cubren SSH, carpetas y búsqueda, terminales lado a lado, cargas y el almacén de contraseñas y bloqueo de espacio de trabajo. Los videos son locales. Nunca se conectan a sus servidores ni mueven sus archivos.

Cada demo juega una vez. Mueva el puntero sobre el vídeo y elija **Repetir demostración** en la parte superior derecha para verlo de nuevo. Utilice las teclas de flecha izquierda y derecha para cambiar las páginas, o seleccione **Siguiente** o pulse Volver para avanzar. Elija **Empezar** en la última página. **Omitir** o Esc cierra el tour. Reabrirlo desde **Help › Primeros pasos**. Con Reduce Motion activado, cada página muestra una imagen fija.

Después de una compra personal o un asiento de equipo activo desbloquea Plus, **Descubre Plus** añade cinco páginas que cubren la configuración de MCP, revisando solicitudes de agentes, comparando servidores, trabajos de Runbooks y de fondo, y grabaciones y historial de reversión. Reabrir desde **Help › Descubre Plus** mientras que Plus está disponible.

## 1. La ventana

### Diseños

Elija un diseño en el menú **Disposición** en el extremo derecho de la barra de herramientas. Gloamux lo aplica y guarda de inmediato. Cada diseño utiliza las mismas conexiones, temas y herramientas.

| Distribución | Lo que parece |
|---|---|
| **Predeterminado** | Una barra de herramientas de Mac, pestañas redondeadas, paneles flotantes, el árbol de conexión a la izquierda y la barra lateral de archivos a la derecha. |
| **Clásico** | Una barra de herramientas de iconos, una barra de direcciones, el gestor de sesión a la izquierda, pestañas en caja, una barra de composición y una barra de estado. |
| **Banco de trabajo** | Una cinta de botones grandes, pestañas numeradas, y un carril lateral que cambia el panel izquierdo entre Sessions, SFTP y Macros. |

### Barra de herramientas predeterminada

| Tema | Lo que hace |
|---|---|
| Botón de barra lateral (⌃⌘S) | Muestra u oculta el árbol de conexiones. La vista de Agentes oculta el árbol, así que el botón está atenuado allí. |
| Etiqueta de entorno | Muestra la etiqueta de entorno de la sesión enfocada, como Producción. |
| **Agentes** / **Transferencia de archivos** / **Terminal** / **Historial de conexiones** | Cambia la ventana entre el [Centro de control de agentes](#15-agentes-de-ia-mcp) (Plus; oculta el árbol de sesiones y la tira de pestañas; sin Plus el interruptor tiene los otros tres), la transferencia de archivos de dos paneles, el terminal y el [Registro de sesiones](#página-del-registro-de-sesiones). Elegir una pestaña deja el registro de la sesión. |
| Menú **Nueva conexión** | **Nueva conexión**, **Terminal local**, **Escritorio remoto de Windows (RDP)**, **Escritorio remoto (VNC)**, **Otra conexión**, **Descubrir hosts** y **Importar sesiones**. |
| **Grabar vídeo de la ventana** | Graba toda la ventana como un vídeo. Mientras graba, muestra un punto rojo y la hora; haga clic en él para detener. Véase [Vídeo de la ventana](#vídeo-de-la-ventana). |
| **Navegador** (globo) | Muestra u oculta el [panel del navegador](#panel-del-navegador) a la derecha. |
| **Archivos** | Muestra u oculta los archivos del panel enfocado a la derecha. |
| **Comandos rápidos** | Abre la barra lateral de comandos rápidos. |
| **Tema del espacio de trabajo** | Abre la lista de temas en la barra lateral. |
| **Disposición** | Conmuta entre Default, Classic y Workbench. |

### Diseño clásico

- La barra de direcciones toma `ssh://user@host:port`, `user@host`, o un nombre de host. Pulse Return para conectarse.
- La barra de composición debajo del terminal envía una línea a la **Sesión actual** o a la **Todas las sesiones**. Escóndelo con **Ocultar barra de redacción**.
- La barra de herramientas también inicia y detiene el registro de una sesión, abre la **Historial de conexiones**, importa un conjunto de puntos destacados, abre los disparadores de salida en Configuración, divide los paneles y bloquea el espacio de trabajo.
- La barra de estado muestra la dirección, el protocolo, el tamaño del terminal, la posición del cursor (`Ln`, `Col`), las líneas seleccionadas, el número de sesiones, los datos recibidos y enviados, y el bloqueo de tapas.

### Diseño de banco de trabajo

- El carril lateral cambia el panel izquierdo entre **Sesiones** (con conexión rápida), **SFTP** y **Macros** (ordenes rápidos).
- **Ejecución múltiple** le permite seleccionar las pestañas de destino en la ventana. Compruebe las etiquetas de selección y producción antes de enviar. Se omiten las pestañas de solo lectura y desconectadas.
- **Servidor X** inicia XQuartz. **Contraseñas guardadas** abre las contraseñas guardadas después de Touch ID o la contraseña de Mac. **Estableciendo el túnel** lista cada sesión SSH conectada de la ventana con su ejecución hacia adelante.
- **Seguir la carpeta del terminal**, bajo el navegador SFTP, muestra la carpeta en la que se encuentra la shell remota después de cada comando. Si el shell no informa de su carpeta, Gloamux le introduce un gancho de prompt de una línea.
- **Historial de conexiones** en la cinta abre el registro de cada conexión en su propia ventana.
- **Doble panel**, junto al título del panel SFTP, se abre la ventana de transferencia de archivos de dos paneles.
- Una barra de monitoreo bajo el terminal muestra el uso de CPU, memoria, red, tiempo de funcionamiento, usuarios y disco para este Mac o para un servidor Linux.

### Panel del navegador

El botón globo en la barra de herramientas, a la izquierda de **Archivos**, muestra un navegador en el lado derecho de la ventana, junto al terminal. Gloamux muestra páginas con WebKit, el motor Safari utiliza. La barra de herramientas Classic, la cinta Workbench y la paleta de comandos tienen como **Navegador**.

- Escriba una dirección o una búsqueda en el campo y pulse Return. Sin `http://` o `https://`, una dirección IP, `localhost` o un nombre con un puerto o ruta (`router:8080`, `nas/`) se abre con `http://` y un nombre con un punto con `https://`, como hacen los navegadores. Cualquier otra cosa, como palabras o una sola palabra sin un punto, se busca con el motor de búsqueda elegido en [Ajustes](#configuración-del-navegador) (Google a menos que lo cambie). Otros esquemas, y direcciones con un nombre de usuario o contraseña en ellos, son rechazados.
- Las páginas del panel son pestañas a lo largo de su parte superior. **+** (**Página nueva**) se abre una después de la página mostrada, y la **×** en una pestaña lo cierra. Cuando hay más páginas abiertas que ajustadas a títulos legibles, las pestañas se desplazan como la barra de pestañas de sesión: usa las flechas en cualquier extremo, o desplaza o desliza sobre ellas, y **+** y la **×** del panel permanecen en su lugar. El panel mantiene hasta 20 páginas, cerrando el pasado más antiguo que, y las mantiene mientras está oculta, con cualquier sonido o vídeo pausado. La **×** en el extremo derecho oculta el panel.
- Arrastre el borde izquierdo del panel para hacerlo más ancho, hasta salir de la terminal 340 puntos. **Transferencia de archivos** y la **Historial de conexiones** mantener espacio para sus dos columnas, por lo que el panel da paso mientras que uno de ellos se muestra y vuelve a su ancho después. Cada panel de la derecha (el navegador, **Archivos**, **Comandos rápidos** y **Tema del espacio de trabajo**) comparte este ancho en cada diseño, y Gloamux lo recuerda.
- La barra de arriba de la página tiene **Atrás**, **Adelante**, **Volver a cargar** (o **Detener la carga**), el campo de dirección con una estrella que añade o elimina un marcador, **Servidores** y el menú **Más**. ⌘+, ⌘−, y ⌘0 hacen zoom de la página mientras tiene el teclado.
- Una nueva página con nada cargado muestra sus seis marcadores más nuevos.

#### El menú Más

| Tema | Lo que hace |
|---|---|
| **Nueva página privada** | Una página con sus propios datos de sitio web, que desaparece cuando se cierra, y que no se mantiene en la historia. Su campo de pestañas y direcciones muestran un ojo tachado. |
| **Buscar en la página** | La barra de búsqueda en la parte superior derecha de la página, también ⌘F mientras que la página tiene el teclado. Cuenta con hasta 1.000 (entonces muestra más de 1000). Devolver o ⌘G va a la siguiente partida, Shift-Return o ⇧⌘G a la anterior, y Escape lo cierra. Abre de nuevo, busca el último texto a la vez. |
| **Imprimir** | El panel de impresión del Mac, con la página ajustada al ancho del papel. |
| **Guardar como PDF** | Toda la página como una página PDF alta. |
| **Captura de pantalla** | **Copiar la parte visible** al portapapeles, **Guardar la parte visible** o **Guardar la página entera** como archivo PNG. Las páginas muy largas se cortan a 16,000 píxeles. |
| **Ampliar**, **Reducir**, **Tamaño real** | 50 a 300 por ciento. **Tamaño real** muestra el zoom actual. |
| **Tamaño de dispositivo** | Pone la página en **Teléfono** (390 × 844), **Teléfono pequeño** (375 × 667), **Tableta** (820 × 1180), o **Portátil** (1280 × 800), cualquier **Tamaño personalizado** de 200 a 3840 puntos cada uno, o **Ajustar al panel** de nuevo. **Girar** intercambia anchura y altura. Un tamaño más grande que el panel se dibuja más pequeño, con el tamaño, la escala, **Girar** y **×** por encima de la página. Tamaños inferiores a 600 puntos de ancho cargan la página de nuevo como Safari de un iPhone, por lo que los sitios envían su diseño de teléfono. |
| **Apariencia de la página** | **Igual que Gloamux**, **Claro**, o **Oscuro**, para sitios que siguen la apariencia del sistema. |
| **Añadir marcador** / **Quitar marcador** | Lo mismo que la estrella. |
| **Marcadores**, **Historial de navegación**, **Descargas** | Una hoja con las tres listas. Véase infra. |
| **Abrir en el navegador predeterminado**, **Copiar dirección** | Para la página mostrada. |
| **Borrar datos de navegación** | Elija **La última hora**, **Hoy**, o **Todo**, y qué eliminar: **Cookies, inicios de sesión y cachés**, **Historial de navegación**, y el **Lista de descargas**. Con **Todo**, los certificados de confianza también se olvidan y cada página se abre de nuevo, por lo que un sitio que necesita un inicio de sesión pregunta de nuevo. |
| **Ajustes del navegador** | Abre **Ajustes › General** en su sección **Navegador**. |

#### Marcadores, historial y descargas

- **Marcadores** mantiene hasta 1.000 páginas, la más reciente primero. **Historial de navegación** mantiene las últimas 2.000 páginas que abrió, la más reciente en primer lugar, y sus títulos. Sólo se guardan las páginas `http` y `https` y los valores que parecen claves, tokens, contraseñas o ID de sesión en una dirección se sustituyen por `REDACTED` antes de guardarlo. Ambas listas son archivos en la carpeta de espacio de trabajo que solo tu cuenta puede leer.
- Buscar una lista con el campo en la parte superior. Haga clic en una fila para abrirla en la página mostrada, o en su **×** para borrarla; haga clic con el botón derecho para **Abrir en una página nueva**, **Copiar dirección** o **Eliminar**.
- **Descargas** lista los archivos descargados desde que Gloamux comenzó, con su progreso. Cancela uno mientras guarda, o muestra uno guardado en Finder. Los archivos van a la carpeta Descargas, o a la carpeta elegida en Configuración, con un número añadido cuando se toma el nombre. Las descargas también se muestran en una carta flotando sobre la parte inferior de la página, con un botón que abre esta lista. Cada uno se queda mientras guarda y durante 10 segundos después de que termina, luego se va por sí mismo, como en los archivos de la barra lateral; la tarjeta se cierra cuando no queda ninguno. Su botón de cierre elimina los terminados de una vez.
- Las páginas privadas nunca se añaden a la historia.

#### Servidores

El botón **Servidores** (un estante de servidor) en la barra superior de la página lista los servidores de desarrollo para iniciar y abrir en el panel. Su punto se vuelve verde mientras uno corre.

- **Del proyecto.** Cuando el terminal seleccionado en este Mac, o el último que reportó su carpeta, está en un proyecto con `.claude/launch.json` (en esa carpeta o una encima de ella, hasta su carpeta principal), el archivo `configurations` se enumeran bajo el nombre del proyecto: cada uno `name`, `runtimeExecutable` y `runtimeArgs`, `port`, y su `url`, `cwd` y `env` si se establece. Gloamux lee el archivo cada vez y nunca lo cambia; edítelo para cambiar estos servidores.
- **Salvado en Gloamux.** **+** añade un **Servidor en este Mac**: un nombre, una carpeta, el comando que lo inicia, como `npm run dev`, un puerto, y una ruta a abrir, como `/docs`. O una **Servidor por SSH**: una conexión SSH guardada y el puerto que el servicio escucha allí. Hasta 100 se guardan en la carpeta de espacio de trabajo, legible sólo por su cuenta.
- **Iniciar** (el botón de reproducción) ejecuta el comando a través de su shell de inicio de sesión, en la carpeta del servidor, en una nueva pestaña de terminal, y abre la dirección en el panel cuando el puerto responde, o después de dos minutos. Una página que ya muestra esa dirección se reutiliza. Si algo ya responde en el puerto, la página se abre y no se inicia nada. Si el comando termina antes de que el puerto responda, la fila lo dice en rojo.
- Una **servidor a través de SSH** no arranca nada en el servidor. Gloamux abre la conexión si ninguna pestaña de ella está conectada, reenvía un puerto libre en este Mac al puerto del servidor, y abre la página a través de él. Utilícelo para un servicio que ya se está ejecutando, pero que sólo escucha en el propio servidor, como un servicio de puesta en escena en `127.0.0.1:3000`.
- **Detener** envía Control-C al comando y lo cierra si todavía se está ejecutando cinco segundos después, o cierra el avance. La ficha de terminal se queda, con la salida. **Mostrar salida** va a esa pestaña.
- Haga clic derecho en un servidor para **Iniciar**, **Mostrar salida**, **Copiar dirección**, **Mostrar en el Finder**, **Editar** y **Quitar**. Su punto es verde mientras corre, naranja mientras comienza, rojo cuando falla, y gris cuando se detiene.

#### Inscripción, certificados y datos del sitio web

- Las páginas del panel comparten cookies e inicios de sesión, además de Safari. Se mantienen en la memoria hasta que Gloamux sale, a menos que **Mantener sesiones al salir** esté encendido en [Ajustes](#configuración-del-navegador). Desactivarlo elimina los datos del sitio web guardados.
- Cuando macOS no confía en el certificado de una página, como con el certificado autofirmado de un dispositivo, la página muestra la dirección y la huella digital SHA-256 del certificado. Compáralo con el que muestra el dispositivo, y luego elige **Confiar en este certificado** para confiar en él para esa dirección hasta que Gloamux salga. Un certificado de confianza que se pregunta de nuevo sobre los cambios, en rojo.
- Una página que pide un nombre de usuario y una contraseña (HTTP Basic, Digest, o NTLM) muestra una hoja de inicio de sesión. La contraseña se mantiene en memoria hasta que Gloamux sale y no se guarda. Sobre la simple `http` la hoja muestra **Sin cifrar**.
- Los botones de carga en la página abren el panel de archivos del Mac. Enlaces que abren una nueva ventana abierta en la misma página. Las alertas y preguntas de una página aparecen como hojas.
- Con **Inspector web** activado en Configuración, haga clic derecho en una página y elija **Inspeccione elementos** para el inspector de WebKit, con la consola, la red y los elementos.

## 2. Conexiones y árbol de sesiones

### Abrir una conexión

1. Elija **Archivo › Nueva conexión** (⇧⌘N), o **Nueva conexión** en la barra de herramientas.
2. La nueva pestaña de conexión lista **Local**, **SSH**, **RDP**, **VNC** y **Otra conexión** de arriba a abajo. **Local** abre la shell de inicio de sesión de este Mac en la pestaña actual. El formulario recuerda la última sección y otro tipo de conexión que utilizó. Después de elegir Local, el siguiente formulario comienza con las otras secciones colapsadas.
3. Rellene el host, puerto y nombre de usuario, y elija **Conectar**.
4. Después de que la conexión funcione, elija **Guardar** para mantenerlo en el árbol. Gloamux pide un nombre.

Para un terminal en este Mac, elija **Archivo › Nuevo terminal local** (⌘T). Los botones **+** abren lo que **Las pestañas nuevas abren** en nombres **Ajustes › Terminal**: **Predeterminado (127.0.0.1)**, un terminal en este Mac; el **Formulario de nueva conexión**; o una de sus sesiones guardadas, que se conecta a la vez. Una sesión guardada que fue borrada abre el predeterminado en su lugar. **Nueva conexión** (⇧⌘N) siempre abre el formulario.

### Formulario de conexión SSH

| Campo | Uso |
|---|---|
| **Nombre**, **Host**, **Puerto**, **Nombre de usuario** | Dónde conectarse. |
| **Protocolo** | SSH, o FTP, **FTPS (explícito, AUTH TLS)**, o **FTPS (TLS implícito)** para conexiones de sólo archivo. |
| Selector de teclas | **Elegir clave privada** abre un archivo de clave privada. Su menú también ofrece **Generar nuevo archivo de claves**. **Crear clave pública** / **Mostrar clave pública** gestiona la tecla Gloamux Secure Enclave. Véase [Teclas](#claves). |
| **Confirmar cada conexión con Touch ID** | Pide Touch ID antes de cada conexión que utiliza una clave o una contraseña recordada. La primera conexión, antes de que nada se guarde, no pide. |
| **Host de salto SSH** | Otras sesiones guardadas para conectar a través, en orden, hasta ocho. **Añadir host de salto** añade la siguiente y × lo elimina. Sólo el primero pasa por su propia configuración de host de salto. Una vez conectado, el encabezado del panel muestra la ruta (A › B › D); haga clic en él para la dirección y la clave del host de cada host, y **Comprobar desde cada servidor** para ver de dónde cada servidor recibió la conexión. Cada uno debe nombrar al anfitrión por encima de él. Terminal, archivos remotos y puertos hacia adelante, todos usan la misma ruta. |
| **Tipo de proxy**, **Host del proxy**, **Puerto del proxy** | SOCKS4, SOCKS4a, SOCKS5, o HTTP CONNECT. |
| **Reenviar agente SSH** | Permite que el servidor utilice el agente SSH de este Mac para esta sesión. |
| **Reenviar X11** | Muestra programas remotos X11 en este Mac (necesita XQuartz). |
| **Abrir en Archivos remotos** | Abre la barra lateral de archivos cuando la sesión se conecta. |
| **Comandos de inicio** | Líneas mecanografiadas en la cáscara después de que se abre. |
| **Transferencia de archivos** | **SFTP, o SCP si SFTP está desactivado**, **Solo SFTP**, o **Solo SCP**. |
| **Algoritmos SSH** | **Modernos** ofrece sólo intercambios de claves elípticas. **Compatibles** también ofrece `diffie-hellman-group16-sha512` y `diffie-hellman-group14-sha256` para servidores antiguos y dispositivos de red. Ambos soportan las teclas de host RSA con las firmas SHA-2. Los servidores que requieren SHA-1 para el intercambio de claves o firmas de host no pueden conectarse. |
| **Certificado de confianza** | Para FTPS, la huella dactilar SHA-256 del certificado del servidor que usted verificó. |

### Árbol de conexiones

- Haga clic en una carpeta para abrirla o cerrarla. Haga doble clic en una conexión de terminal guardada para abrirlo en una nueva pestaña.
- Utilice las teclas de flecha para moverse a través del árbol y para abrir o cerrar carpetas. Return abre la conexión seleccionada o se abre y cierra la carpeta seleccionada, y Borrar pregunta antes de eliminar el elemento seleccionado. Escriba un nombre para saltar a él.
- Arrastre un elemento entre dos filas para colocarlo allí, en el medio de una carpeta para moverlo dentro, o debajo de la última fila para moverlo al nivel superior. Los bordes superior e inferior de una carpeta colocan el elemento antes o después de esa carpeta, por lo que las carpetas cambian lugares tan fácilmente como las conexiones. El árbol se desplaza cuando se arrastra cerca de su borde superior o inferior, y se abre una carpeta cerrada cuando se mantiene un elemento sobre él.
- El botón de ordenar junto a **+** lista los elementos en su orden personalizado, **Nombre (ascendente)** o **Nombre (descendente)**, con carpetas primero. Arrastrar un elemento entre filas mientras se ordena por nombre mantiene el pedido en pantalla como su pedido personalizado y cambia a **Personalizado**, por lo que el elemento se queda donde lo dejó caer.
- **Buscar sesiones** filtra el árbol. Buscar una carpeta lista todo lo que hay dentro de ella.
- Un punto después de cada host guardado visible muestra si su puerto SSH responde. Véase [Seguridad](#11-seguridad).
- Comando-clic para seleccionar o deseleccionar sesiones individuales. Shift-click para seleccionar un rango. Haga clic con el botón derecho en una fila seleccionada para mover las sesiones, compartir las entradas SSH o SFTP elegibles con un equipo o eliminar las entradas locales después de la confirmación. Pulsando con el botón derecho una fila no seleccionada solo para esa fila. Deja las carpetas fuera de un lote.

Utilice **+** para crear una carpeta o conexión, guardar la conexión actual o descubrir hosts. El menú **⋯** contiene ordenar, importar, exportar, expandir, colapsar y pegar en la raíz.

Haga clic derecho en una sesión para:

| Tema | Lo que hace |
|---|---|
| **Abrir en una pestaña** / **Abrir en una ventana nueva** | Abre la sesión. |
| **Propiedades de la sesión** | Edita el formulario de conexión. |
| **Renombrar**, **Copiar**, **Cortar**, **Pegar**, **Eliminar** | Maneja el artículo. Eliminar elimina sólo el elemento guardado; las conexiones abiertas y los archivos remotos no se ven afectados. |
| **Entorno** | Etiqueta la sesión como Producción, Estadificación, Prueba o Desarrollo. |
| **Permitir agentes de IA** | Deja que los agentes usen esta sesión. Véase [Agentes de inteligencia artificial](#15-agentes-de-ia-mcp). |

Haga clic con el botón derecho en una carpeta para **Abrir todo en pestañas**, **Guardar la conexión actual aquí**, **Nueva carpeta**, **Carpeta de exportación**, **Entorno** (sesiones dentro de heredarlo), y los mismos elementos de edición.

### Descubrir hosts

**Descubrir hosts** encuentra servicios SSH en esta red a través de Bonjour, Tailscale pares y ejecutando instancias EC2 a través de la herramienta de línea de comandos AWS con su propio perfil. Revise la lista, elija un nombre de usuario y añada los que desee a una nueva carpeta. Las instancias EC2 se pueden añadir como sesiones de AWS Systems Manager (SSM). Nada se añade hasta que usted elija. Cambiar la fuente o cerrar la hoja detiene la búsqueda en curso. Las herramientas Tailscale y AWS deben terminar dentro de su límite de tiempo e imprimir como máximo 16 MB; si una no está instalada, la hoja lo dice.

## 3. SSH

### Métodos de inicio de sesión

- Una contraseña, una clave Ed25519, ECDSA, o RSA, teclas de `ssh-agent`, o la tecla Gloamux en el Secure Enclave de este Mac.
- Los servidores que hacen sus propias preguntas (teclado-interactivo), como un código de verificación después de la contraseña, los muestran en una hoja. La contraseña de la sesión responde a la primera pregunta sobre la contraseña. Las respuestas nunca se salvan.
- **Inicio de sesión** en la configuración de una sesión guardada elige **Contraseña o clave**, **Responder al servidor cada vez** (sin contraseña guardada; se muestra cada pregunta), o **Clave de sesión cada vez**.
- Al igual que la `SendEnv LANG LC_*` de OpenSSH, la shell ofrece la configuración de lenguaje de este Mac (`LANG` y `LC_*`) y los modos de terminal habituales, incluyendo la entrada UTF-8, por lo que el texto no ASCII y el backspace trabajan en servidores que los aceptan.

### Puertas de enlace SFTP y claves de sesión

Algunas pasarelas de acceso solo permiten `sftp` y proporcionan una nueva clave de sesión en lugar del nombre de usuario.

- Elija **Nueva sesión desde un comando sftp** en la paleta de comandos o pegue el comando en la paleta. El comando puede abarcar líneas e incluir `lcd`, `cd`, `get` y `put`.
- Gloamux lee el host, puerto, inicio de sesión y carpetas, y muestra las opciones que deja fuera bajo **No incluido**. Un comando cuyas opciones cambian la ruta o ejecutan programas, como `-J` o `ProxyCommand`, es rechazado.
- **Guardar y conectar** guarda la sesión y copia los archivos en el comando. **Reemplazar los archivos existentes** está apagado a menos que lo encienda.
- Más tarde, abra esa sesión e introduzca la nueva llave. Puede pegar la clave solo, `key@host` o un comando completamente nuevo; se rechaza un comando para otro host o puerto.
- La llave permanece en la memoria hasta que se cierra Gloamux, la bóveda está bloqueada o el servidor la rechaza. Nunca se salva. Estas sesiones se reconectan por su cuenta con la llave en la memoria, y pedirlo de nuevo si se ha ido. No pueden ser anfitriones de salto.
- **Carpeta remota** y **Carpeta de este Mac** en la configuración de la sesión elija lo que primero se abre la transferencia de archivos.

### Claves de host

La distribución construye recordar la lista de host aprobada y su archivo de verificación en este Mac Keychain . Después de una actualización, un movimiento o una restauración, los registros perdidos o desfasados requieren una comprobación de huellas dactilares por separado para cada servidor. Confirme la huella dactilar con el administrador del servidor. La aprobación de un solo host restaura la confianza para ese host.

- La primera conexión a un servidor muestra su huella digital. Compáralo con la huella real del servidor antes de confiar en él.
- En el diseño por defecto, una tecla de host SSH cambiada abre una comparación de las huellas digitales guardadas y las nuevas. Después de verificar la nueva huella digital, elija **Reemplazar la clave y conectar** para seguir iniciando sesión. **Conservar la clave guardada** detiene esta conexión. Todavía puede elegir **Clave de host de revisión** en el mensaje de error.
- **Ajustes › Seguridad › Historial de claves de host** enumera cada clave que confió, reemplazó o declinó, y cambió las claves que bloquearon una conexión.

### Reconexión

- Escribir `exit` o `logout` normalmente cierra la pestaña. Si una transferencia de archivos todavía necesita la conexión SSH, la pestaña permanece abierta y la transferencia continúa después de que el shell salga. Al igual que con `ssh`, las conexiones todavía se abren a través del puerto de la pestaña hacia adelante se dejan terminar primero: la pestaña dice que está esperando y se cierra cuando terminan. Un avance que nada está usando no lo mantiene abierto. Utilice **Abrir terminal** para abrir un nuevo shell en la misma conexión. Un shell terminado por una señal mantiene su ficha para **Reiniciar sesión**.
- Si la conexión cae, la pestaña permanece abierta con **Reconectar**, y la pestaña muestra una marca roja. **Conexión perdida** aparece bajo la última salida, y lo que quede de un programa de pantalla completa en el terminal (su pantalla, colores y modos) termina con ella. La configuración de conexión aparece por encima de la salida anterior, por lo que puede cambiarlos, por ejemplo, añadir un host de salto, antes de volver a conectarse; la salida de abajo se acorta a medida que crecen los ajustes. Mientras que la pestaña se conecta, su botón gira y dice lo que espera, como Touch ID.
- Cuando la pestaña se conecta de nuevo, la pantalla comienza despejada. El texto de la conexión anterior permanece en el desplazamiento de atrás sobre él.
- Con **Reconectar automáticamente** encendido en **Ajustes › Terminal**, una conexión caída se conecta de nuevo después de 1, 5, 10, 15 y 30 segundos, guardado o no. Una conexión rápida se inicia de nuevo con su clave, o con la contraseña o contraseña que funcionó, que Gloamux mantiene al menos hasta que se cierra. Las sesiones se establecen para pedir antes de cada conexión pedir primero Touch ID o la contraseña de Mac, y una sesión cuya clave de sesión se ha ido pide la clave. Si cancelas, reconectar se detiene hasta que elijas **Reconectar**. **Desconectar** o cerrar la pestaña lo detiene, incluso durante un intento.
- Una conexión muerta se nota sin esperar la comprobación de ralentí: cuando lo que escribes no recibe respuesta durante 3 segundos, la conexión se comprueba, y un servidor que no responde en 8 segundos termina como perdido. Escribir que nunca se hace eco, como una contraseña, comprueba a lo sumo cada 30 segundos.
- Después de que el Mac se despierte, y cuando su red cambia, por ejemplo, una VPN se desploma o aparece o conmutadores Wi-Fi, cada conexión se comprueba a la vez. Después de un cambio de red, las conexiones que están esperando para reconectarse, o que dejaron de intentarlo, inténtalo de nuevo a la vez.

### Reenvío de puertos

1. En un panel de SSH conectado, elija el botón **Reenvío de puertos** en el encabezado del panel.
2. Elija la **Tipo de reenvío**: **Reenvío de puerto local**, **Reenvío de puerto remoto** o **Proxy SOCKS dinámico**. A continuación, entrar en el puerto, y para los locales y remotos hacia adelante los **Host de destino** y **Puerto de destino**.
3. Elija **Iniciar reenvío** para ejecutarlo ahora, o **Guardar regla** para iniciarlo cada vez que la sesión se conecte. Una conexión rápida que no se guarda mantiene la regla sólo mientras su pestaña está abierta.

**Reenvíos activos** lista lo que se está ejecutando, con los recuentos de conexión, y **Detener** termina uno. Los oyentes usan bucleback por defecto. En el diseño de Workbench, **Estableciendo el túnel** lista los que se ejecutan hacia adelante con sus cuentas de conexión; detenga uno allí, o elija **Gestionar** para editar las reglas de la sesión. El icono de la barra de menú comienza y para las sesiones que tienen reglas guardadas.

### Reenvío X11

1. Iniciar XQuartz con el botón Workbench **Servidor X** o `gloamux xserver start`.
2. Activa **Reenviar X11** en las propiedades de una sesión de confianza.
3. Los programas remotos X11 se abren en este Mac mientras que la shell SSH está abierta.

El DISPLAY predeterminado de XQuartz (la ruta de toma de corriente lanzada) funciona tal como es; no se necesita ninguna anulación de DISPLAY.

## 4. Contraseñas, claves y bóveda

### Recursos compartidos y protección local

Seleccione un equipo con un asiento válido. Más reciente construye carga Activos compartidos automáticamente. Elija Refrescar para ver los cambios realizados por otros. Los miembros pueden leer. Los propietarios y administradores pueden añadir, editar y eliminar. Confirme el nombre del equipo antes de guardar. Las entradas SSH y SFTP solo comparten el nombre, el host y el puerto. Comandos y Runbooks comparten su texto completo, por lo que eliminar los secretos primero. Las conexiones personales nunca se cargan automáticamente. El contenido compartido nunca se aplica o ejecuta automáticamente. Después de un conflicto de versión o interrupción de red, refresque antes de decidir si volver a intentarlo.

En la compilación de la distribución, verifique la huella dactilar con un administrador antes de confiar en un host no verificado de nuevo. Abrir conexiones manualmente si no se puede verificar un diseño de pestañas antiguo. Bloquear el espacio de trabajo cancela los inicios de sesión pendientes y elimina contraseñas temporales. Las conexiones establecidas pueden permanecer abiertas.

Macros, comandos de inicio y Runbooks importado se comprueban para los secretos comunes de texto plano. Los comandos de inicio existentes marcados se omiten y el original se conserva. Importar UTF-8 Runbooks regular hasta 2 MiB sin enlaces simbólicos ni enlaces duros adicionales. La detección puede marcar texto inofensivo o faltar a formatos personalizados. Revisar el texto completo antes de compartir. Introduzca las contraseñas a través de los avisos de acceso o utilice el almacén.


### Iniciar sesión una vez

Después de que una contraseña o clave de contraseña funciona, Gloamux lo mantiene en este Mac, sellado con una tecla Secure Enclave, por lo que las conexiones posteriores no necesitan escribir. Las nuevas conexiones comienzan con **Confirmar cada conexión con Touch ID** encendido; apagarlo en **Propiedades de la sesión**. La primera conexión de una nueva sesión no pregunta, porque todavía no se guarda nada para ella; escriba la contraseña, y las conexiones posteriores preguntan antes de usarla.

**Contraseñas guardadas** los lista después de Touch ID o la contraseña de Mac, con las sesiones que usan cada una, para mostrar, copiar o eliminar. Una contraseña copiada se borra del portapapeles después de 60 segundos.

### Bóveda de contraseñas opcional

La bóveda es una tienda separada sellada bajo una contraseña maestra.

En una compilación de distribución, una bóveda existente sin registro de versiones locales o un compendio diferente requiere revisión. Introduzca la contraseña maestra en la barra lateral. Elija **Confiar en esta copia** sólo si reconoce su fuente y tiene la intención de utilizarla. **Cancelar** lo deja bloqueado. Si falta el archivo, restaure su copia de seguridad antes de continuar a menos que tenga la intención de comenzar con un almacén vacío. Reabrir el espacio de trabajo si un archivo cambió mientras estaba abierto. Ni Touch ID ni el CLI pueden aprobar una bóveda restaurada.

- Desbloquearlo una vez después de abrir Gloamux. Hasta que no lo cierres o lo dejes, ninguna conexión pide Touch ID o la contraseña de Mac.
- Mientras está bloqueado, una sesión con **Confirmar cada conexión con Touch ID** pregunta cada vez; otras sesiones se conectan con la contraseña recordada en este Mac.
- Cuando la sección de la bóveda se colapsa y se bloquea, su botón Touch ID lo desbloquea.
- Una cuenta ya en la bóveda muestra **En el almacén** en el formulario de conexión. Ábrela para actualizar la contraseña con el tecleado, o para eliminarla. **Añadir al almacén** guarda una contraseña antes de que haya iniciado sesión.
- **Bloquear almacén** lo bloquea de inmediato. Las contraseñas recordadas antes de que crearas el almacén permanecen en este Mac.

### Claves

- **Elegir clave privada** utiliza una clave privada existente, como un archivo EC2 `.pem`: OpenSSH, PEM (PKCS#1, SEC1 y PKCS#8), o archivos PuTTY `.ppk` con claves Ed25519, ECDSA o RSA. Su menú incluye **Elegir archivo de clave** y **Generar nuevo archivo de claves**. Generation escribe una clave privada Ed25519 y su archivo `.pub` en `~/.ssh`, con una contraseña requerida y comentario opcional. Mantenga la clave privada en su Mac y ponga la clave pública en el servidor `~/.ssh/authorized_keys`.
- **Crear clave pública** crea una clave P-256 en el Secure Enclave. **Mostrar clave pública** de este Mac muestra que la clave pública OpenSSH de Gloamux, independientemente de cualquier archivo de clave privada seleccionado junto a él. Elija **Usar para esta conexión** para usar la tecla Secure Enclave. **Regenerar** la reemplaza, por lo que los servidores deben recibir la nueva clave pública.
- Quitar una llave con × pregunta primero. La sesión guardada deja de usarla, y mientras el almacén está desbloqueado, la contraseña guardada de la cuenta y la contraseña de la clave también se eliminan.
- Una tecla Secure Enclave más antigua que todavía pide Touch ID muestra **Necesita Touch ID**. Cambie a la tecla Gloamux para detener la señal.

### Bloquear el espacio de trabajo

**Ventana › Bloquear espacio de trabajo** (⌃⌘L) cubre cada ventana hasta que desbloquea Gloamux con Touch ID o la contraseña de Mac: terminales, Transferencia de Archivos, ventanas de herramientas como Trabajos de fondo, Configuración y hojas abiertas y preguntas. Los comandos de menú que abren o cambian algo están apagados. **Ajustes › General › Bloquear el espacio de trabajo** lo bloquea después de un tiempo sin uso.

Cada ventana se bloquea por sí sola. Mientras una ventana está bloqueada, los comandos y agentes de `gloamux` no pueden leer, escribir o cambiar sus pestañas, incluso cuando se envían a través de otra ventana. `gloamux tabs list` muestra sólo sus nombres, y un libro de instrucciones o un comando confirmado no continúa allí hasta que lo desbloquees. Transferencias, trabajos de fondo y comandos que ya se ejecutan en un servidor continúan, y una solicitud que espera su revisión sigue allí después.

## 5. Terminal

### Conceptos básicos

- El cursor sigue el shell mientras el ratón selecciona el texto. El texto vuelve a envolverse cuando cambia el ancho.
- La nueva salida mantiene la parte inferior en vista, incluso con el texto seleccionado. Desplázate hacia arriba para permanecer donde estás; desplazarte hacia abajo sigue la salida de nuevo. Mientras mantienes pulsado el botón del ratón para seleccionar, el texto se mantiene quieto y alcanza cuando lo sueltas.
- Los métodos de entrada se componen sobre el cursor.
- ⌘-click un enlace para abrirlo, ambos enlaces que marcan los programas (OSC 8) y direcciones web simples.
- vim, tmux, htop, y programas similares obtener clics del ratón, arrastrar, y la rueda. Mantenga la opción para seleccionar texto en su lugar.
- Pegar varias líneas las muestra primero, para que puedas comprobarlas o editarlas.
- En un shell prompt, haga clic en el comando para mover el cursor allí. En un comando de varias líneas, como una pegada con `\` al final de cada línea, ↑ y ↓ se mueven a la misma columna de la línea superior o inferior, como en Terminal; ↑ en la primera línea todavía muestra el comando anterior. Gloamux tipos ← y → para usted, por lo que esto funciona en bash, zsh, y otras conchas, local o sobre SSH. Los programas de pantalla completa, los programas que leen el ratón y los avisos de contraseña se dejan solos. Apágalo con **Clic para mover el cursor en un comando** en [Ajustes › Terminal](#terminal).
- Copiar une las líneas del terminal envuelto y deja fuera el espacio en blanco al final de cada línea. El doble clic selecciona una ruta o nombre de host completo, incluyendo `/ - + \ ~ _ .`.
- Los atajos de control-letras como Ctrl-B (tmux) y Ctrl-U se reenvían incluso cuando macOS suministra un carácter de control ya codificado.
- Las teclas envían lo que xterm e iTerm2 envían: Shift-Tab, F1 a F12, Insertar, Inicio, Fin y Página arriba/abajo, con Shift, Opción y Control en las flechas y teclas de función (por ejemplo `ESC [1;5D` para Control-←), y ⌃2, ⌃6, ⌃-, y ⌃/ como caracteres de control. Texto negrito en los ocho colores básicos muestra en sus versiones brillantes, texto cursiva en el cursiva de la fuente (o inclinado cuando no tiene), y texto tenue atenuado.
- Programas escritos para terminales VT100 y VT220, como menús antiguos y dispositivos de red, dibujan como se espera: caracteres de dibujo de línea DEC (a través de G0 o, con Shift Out, G1), el conjunto de caracteres británico, caracteres repetidos, desplazamiento horizontal, reinicio suave y modo newline, en el que Return también envía una entrada de línea.
- La campana parpadea la terminal o toca un sonido, y marca una pestaña que no estás mirando. Cuando Gloamux está en el fondo, también rebota el icono Dock.
- Copiar al seleccionar, hacer clic medio en pegar, caracteres de palabra para hacer doble clic, y recortar o unir líneas pegadas están en [Ajustes › Terminal](#terminal).
- **Terminal › Pegar desde el historial** (⇧⌘H) lista el texto copiado o pegado en los terminales desde que Gloamux abrió, el más nuevo primero. El texto con un secreto reconocido nunca se guarda.
- **Terminal › Modo de copia** (⇧⌘C) se mueve a través del texto con el teclado: flechas o `h j k l`, `w` y `b` por palabra, `0` y `$` a los extremos de la línea, Control-U y Control-D por media pantalla, `g` y `G` a la parte superior e inferior, `v` para iniciar una selección, `y` o Volver a copiarlo, y Escape o `q` para salir.
- **Terminal › Mostrar marcas de tiempo** (⇧⌘E) se muestra junto a cada línea cuando cambió por última vez.
- Imágenes que programas como `imgcat`, `chafa`, `img2sixel` y `kitten icat` envían con gráficos de seisel, el protocolo de imagen iTerm2 o el protocolo de gráficos gatitos aparecen en el terminal y se desplazan con el texto. Las sesiones locales de shells y SSH también indican el tamaño del terminal en píxeles, que algunos de ellos necesitan para tamaño de una imagen.
- La ejecución de `sz FILE` en el servidor guarda el archivo en este Mac (en Descargas a menos que elija otra carpeta); la ejecución de `rz` pregunta qué archivos enviar. Una barra sobre el terminal muestra el progreso, con **Cancelar**; una descarga cancelada no deja ningún archivo parcial ni datos perdidos en la pantalla. Un archivo que ya existe se mantiene, y el nuevo obtiene un número. Los comandos que un servidor pide ejecutar en este Mac siempre son rechazados.
- **Terminal › Codificación de texto** cambia una sesión a UTF-8, Big5, GB18030, Shift JIS, EUC-JP, EUC-KR, o ISO Latin 1. Las sesiones guardadas lo recuerdan.
- **Terminal › Solo lectura** impide que su mecanografía llegue a la sesión.

### Integración con la shell

Zsh local informa de cada prompt, comando, estado de salida y carpeta. Para bash, zsh sobre SSH, u otra shell local, elija **Terminal › Herramientas de sesión › Activar la integración con el shell**, o encienda **Integración con el shell por SSH** en **Ajustes › Terminal**. Entonces:

- ⌘↑ y ⌘↓ saltan entre los prompts. ⇧⌘A selecciona la salida del último comando.
- El encabezado del panel muestra el resultado del último comando y cuánto tiempo funcionó. Haga clic en él para la **Historial de comandos**, donde puede copiar un comando o su salida.
- Cuando un comando que funcionó 10 segundos o más (ver **Avisar tras comandos largos**) termina en una pestaña que no está mirando, la pestaña obtiene un punto y macOS muestra una notificación.
- ⌘T abre una nueva terminal local en la carpeta de la terminal local enfocada.

### Buscar

⌘F busca el terminal y su desplazamiento como texto plano o una expresión regular y resalta cada coincidencia. ⌘G y ⇧⌘G pasan a través de ellos.

Cuando cambias las pestañas o vuelves de Transferencia de Archivos, un terminal en la parte inferior sigue la nueva salida. Si se desplaza hacia arriba, la pestaña recuerda su posición de lectura y búsqueda seleccionada mientras permanecen en el desplazamiento. Si la línea ha caducado, puede leer la línea restante más antigua. Escriba para volver a la parte inferior.

### Página del registro de sesiones

Release construye encriptar cada entrada Session Log con una clave contenida en el Mac Keychain local para ese espacio de trabajo. Abrir un espacio de trabajo convierte registros antiguos en su lugar. Verifique el acceso en el Mac original en la ruta original antes de mover nada. Mantenga el archivo original si aparece una advertencia de ahorro o verificación. Es posible que todavía puedan leerse copias más antiguas. Las configuraciones de respaldo y sincronización personal excluyen este historial.

Cada operación de historial CLI requiere aprobación. Guardar archivos .log de texto exportado, JSON, CSV y terminal opcional en una carpeta privada fuera de los servicios de sincronización. Cualquier persona con acceso a archivos puede leerlos. Las grabaciones de pantalla y las capturas de pantalla aprobadas pueden contener secretos visibles.

Para trabajos de fondo Plus, use variables ya establecidas en el servidor. Un secreto reconocido en el comando detiene la sumisión. La salida del servidor todavía puede contener secretos. Siete días después de que un nuevo trabajo termina o se confirma perdido, la siguiente comprobación, lectura o inicio de trabajo elimina su comando remoto y salida. La limpieza requiere otra conexión. Los registros locales Session Log mantienen su retención habitual.

- Ábrelo con **Historial de conexiones** en la barra de herramientas Predeterminado, la barra de herramientas Classic, o la cinta Workbench, desde el menú **Terminal** o la paleta de comandos, o haciendo clic con el botón derecho en una sesión guardada, que muestra sólo registros que coincidan con su nombre.
- Enumera cada conexión: cuándo, dónde, a través de qué hosts de salto o proxy, y cómo terminó. Seleccione uno para ver lo que pasó en él, en orden:
  - **Comandos**: cada comando se ejecuta en el terminal, sin embargo se introdujo: tecleado, recordado, pegado, transmitido, o enviado por un comando rápido, runbook, agente, o `gloamux tabs`.
  - **Archivos**: descargas, subidas, nuevas carpetas, renombramientos, eliminaciones y cambios de permisos.
  - **Conexión**: los hosts de salto y proxy que pasó, inicio de sesión, reenvío de puerto, si cada `ssh` se ejecuta en la terminal conectada, y cómo terminó.
- La búsqueda encuentra comandos, rutas, hosts y nombres. **Descargar registro** guarda un registro como texto, con su registro de terminal cuando hay uno.
- En la versión gratuita y en Plus, abra **Filtrar** junto al campo de búsqueda y seleccione **Incluir la salida de los comandos**. Haga clic en un fragmento para ir al comando y ver la hora de ejecución. Pulse × junto al filtro para quitarlo sin borrar la consulta. En Plus, la **Búsqueda semántica** ordena los resultados sin conexión según el significado de los comandos y su salida (por ejemplo, `gloamux history list 50 timeout --semantic`).
- En Default, cambiar vistas y volver restaura su búsqueda, la conexión seleccionada y colocar en sus eventos. La apertura de Session Log de una sesión guardada comienza una búsqueda de esa sesión.
- En Plus, **Protección contra errores de escritura en comandos** está activado por defecto. Apágalo en **Ajustes › Seguridad** o ejecute `gloamux settings set safety.typo-guard off`. Las reglas locales comprueban los terminales de texto, la barra de composición, la transmisión, MultiExec y `gloamux tabs run` antes de la ejecución. Una advertencia pausa órdenes como `rm -fr xxx. *` o `write erase` para la confirmación. Una corrección sugerida llena el prompt sin pulsar Return. Apple Intelligence es opcional y puede agregar explicaciones y sugerencias.
- Con Plus en un Mac compatible con macOS 26 o posterior, active **Ajustes › General › Apple Intelligence** (`gloamux settings set apple-intelligence on`). Está apagado por defecto, que oculta los controles dependientes y deshabilita las políticas de IA. Abra **Apple Intelligence** en un registro o haga clic derecho en un comando a **Explicar esta sesión** o **Redactar runbook** localmente. Revisar y editar el borrador antes de guardar. Redacción nunca ejecuta comandos (`gloamux history ask`, `gloamux history runbook`).
- En Predeterminado, haga clic con el botón derecho en una pestaña de terminal en vivo y elija **Apple Intelligence**. En una división, utilice **⋯** en la barra de sesión. **Terminal › Salida y uso compartido** también ofrece **Explicar salida con Apple Intelligence** y **Resumen para agentes** (`gloamux tabs ask`, `gloamux tabs brief`). La tarjeta explica la salida editada localmente o prepara un informe para editar antes de compartir. Se reduce cuando se escribe en la terminal o después de 10 segundos de inactividad. El hovering o la edición en la tarjeta la mantiene abierta.
- También puede dibujar **Disparadores de salida** (`gloamux triggers draft`) y **Reglas de comandos de solo lectura** (`gloamux agents draft-rule`) en lenguaje sencillo. La paleta de comandos (⇧⌘P) intenta una búsqueda sin conexión por el significado cuando no hay coincidencias exactas.
- Cuando la ventana deja la página demasiado poco espacio para ambas columnas, se muestra la lista y la conexión elegida una a la vez. **Historial de conexiones** en la parte superior de una conexión se remonta a la lista.
- Una orden se lee desde la línea que el terminal muestra cuando presiona Return, por lo que una contraseña que el servidor no muestra nunca se graba, y probablemente los secretos de un comando se enmascaran. El texto escrito en editores y otros programas de pantalla completa se omite. Dentro de tmux, pantalla, o Mosh se registra un comando cuando su prompt muestra `user@host`. Un terminal que se abre en este Mac no es una conexión y no tiene registro.
- Cuando se ejecuta `ssh` en el terminal para pasar a otro servidor, el registro dice **Conexión SSH correcta** o **Error de conexión SSH** con la razón `ssh` mostrado. Las respuestas a sus preguntas, como `yes` para una nueva clave de host, no son comandos. Se omite cuando `ssh` oculta sus errores (`-q`, `-E`, o redirigido), mantiene un túnel abierto sin una sesión (`-N`), o se ejecuta desde un alias o script.
- El menú de opciones exporta la lista como CSV o JSON, la borra, o la apaga o **Registrar comandos**. Haga clic derecho en un registro para borrarlo.
- La salida capturada aparece debajo de su comando en **Todo**, **Comandos** y el texto descargado. Gloamux utiliza marcas de integración de shell o un prompt de shell que coincida para encontrar el final de la salida. Las órdenes sin salida capturada aparecen por sí solas. Editores de pantalla completa como Vim mantienen el comando de lanzamiento. Los secretos reconocidos son enmascarados, y las teclas de sesión se muestran como sus primeros cuatro caracteres.
- Session Log mantiene las últimas 2.000 conexiones hasta por un año. También se mantienen las conexiones abiertas en este espacio de trabajo. Una conexión larga puede superar los 64 MiB sin perder su evento de apertura o comandos anteriores. El archivo puede crecer con la cantidad de salida capturada. Exportar registros que necesita mantener más allá del período de retención a una ubicación privada.

### Registros de sesión

- **Terminal › Grabación y registros › Iniciar registro de sesión** (⌥⌘L) guarda lo que un terminal muestra en un archivo, como texto plano o con secuencias de escape. Probablemente los secretos están enmascarados.
- **Ajustes › Terminal › Registrar todas las sesiones** registra cada terminal desde cuando se abre.
- **Terminal › Grabación y registros › Mostrar registros de sesión** abre la carpeta en Finder.
- **Terminal › Salida y uso compartido › Guardar salida** (⇧⌘S) guarda lo que muestra el terminal. **Abrir la salida en un editor de texto** lo abre en su editor de texto.

### Grabaciones

- **Terminal › Grabación y registros › Iniciar la grabación de texto** (⌥⌘R) registra lo que muestra una terminal, nunca lo que escribes.
- Las claves de acceso, tokens, claves privadas y valores de contraseña se sustituyen por `[REDACTED]` cuando se guarda la grabación.
- **Terminal › Grabación y registros › Grabaciones** los reproduce a una velocidad de hasta 4× y los exporta como archivos asciinema `.cast`.
- Detener una grabación devuelve a la vez; máscaras Gloamux y escribe el archivo en el fondo, por lo que la ventana sigue funcionando. Dos grabaciones de la misma pestaña se detuvieron en un segundo obtener archivos separados.
- Si no se puede guardar una grabación, **Grabación no guardada** aparece en la parte inferior de la ventana. Gloamux mantiene la grabación hasta que elija **Volver a intentar** o **Descartar**.
- Dejar de correr grabaciones y espera hasta que estén escritas. Si uno no puede ser guardado, Gloamux pregunta antes de salir: **No salir** lo guarda para otro intento, **Salir de todos modos** lo descarta.

### Vídeo de la ventana

- **Grabar vídeo de la ventana** en la barra de herramientas, a la izquierda del botón del navegador, o **Terminal › Recording and logs › Grabar vídeo de la ventana** (⇧⌘R) registra toda la ventana de espacio de trabajo como un vídeo, lo que sea que se muestra: cada pestaña y dividir, **Transferencia de archivos** y la **Historial de conexiones**. No se graba ningún sonido. En las maquetaciones Classic y Workbench el botón está al lado de **Disposición**.
- La primera vez, Gloamux dice lo que un video graba y pregunta antes de que comience. `gloamux videos start --yes` responde a la misma pregunta.
- macOS también pide permiso una vez. Enciende Gloamux en **Ajustes del Sistema › Privacidad y seguridad › Grabación de pantalla y audio del sistema**, luego graba de nuevo. macOS puede pedirte que reabras Gloamux, y puede preguntar de nuevo después de una actualización.
- Mientras graba, el botón muestra un punto rojo y la hora. Haga clic en él o presione ⇧⌘R para detener. El archivo está terminado, y **Grabación guardada** aparece con **Mostrar**.
- Grabar pausas mientras una hoja está abierta en la ventana, como un prompt de contraseña o una confirmación, y mientras la ventana está en el Dock. El botón se vuelve naranja. El tiempo de pausa se corta del vídeo. Cambiar pestañas o vistas, dividir, cerrar una pestaña y una conexión caída no la pausan.
- El vídeo mantiene el tamaño que tenía la ventana cuando comenzó. Una ventana redimensionada más tarde se escala para encajar, con barras negras donde su forma ya no coincide.
- La grabación termina cuando se detiene, cuando se cierra la ventana, y cuando se cierra Gloamux, que termina el archivo primero. También se detiene a 4 GB, o cuando queda menos de 1 GB de espacio en disco, y dice por qué. Hasta 4 ventanas pueden grabar a la vez.
- Elija el formato, la calidad, la velocidad de fotogramas, el puntero y la carpeta en [Ajustes › General › Vídeo de la ventana](#configuración-de-vídeo-de-la-ventana).
- Los vídeos se guardan en **Descargas** a menos que elijas otra carpeta, que solo se puede leer en tu cuenta. Mientras que uno graba, su archivo tiene un nombre oculto que comienza con un punto. **Terminal › Grabación y registros › Grabaciones** mantiene un historial de cada vídeo Gloamux guardado, en cualquier carpeta, bajo **Vídeo de la ventana**, y reproduce y exporta cada uno; **Trasladar a la papelera** allí mueve el archivo a la Papelera. Un vídeo movido o eliminado en el Finder permanece en la lista marcada con **No se encuentra el archivo** hasta que elija **Quitar de la lista**; la lista vuelve a comprobarse cuando cambia a Gloamux. **Borrar historial** vacía la lista y deja los archivos donde están. Los vídeos de antes de esta configuración, en la carpeta `videos` de la carpeta de datos de Gloamux, se agregan a la lista una vez. El archivo está escrito en piezas de dos segundos, por lo que después de un accidente la parte hasta la última pieza todavía se reproduce; recibe su nombre y aparece en la lista en el siguiente lanzamiento.
- Nada en un video está enmascarado. Todo lo que la ventana muestra, como una contraseña que un programa hace eco, nombres de archivos y salida, está en ella.

### Colores

**Terminal › Colores y resaltado › Importar esquema de colores** aplica un esquema de color Xshell `.xcs` a la sesión, y **Importar conjunto de resaltados** aplica un conjunto de resaltados Xshell. **Usar los colores predeterminados** vuelve al tema del espacio de trabajo.

### Si una sesión deja de responder

Estos están en el menú **Terminal**. Todos menos **Restablecer terminal** también están ahí cuando usted hace clic derecho en una pestaña, para esa sesión.

| Comando | Lo que hace |
|---|---|
| **Restablecer terminal** | Comienza el terminal de nuevo como un reinicio completo lo deja: colores, modos, conjuntos de caracteres, y la pantalla alternativa volver a la normalidad y la pantalla se borra. Úselo cuando un programa dejó la terminal garbled o las teclas dejaron de funcionar como deberían. La conexión y el shell permanecen como están, así que no se pide nada de nuevo, y las líneas anteriores permanecen en el desplazamiento. |
| **Borrar historial de desplazamiento** | Olvida las líneas encima de la pantalla. |
| **Enviar señal** | Envía **Break** o SIGINT, SIGTERM, SIGGUP, SIGQUIT o SIGKILL sobre el canal de la shell SSH. El servidor decide lo que sucede; OpenSSH envía una señal al propio shell, no al programa de delante. **Break** es para consolas serie detrás de un servidor de consola. |
| **Reiniciar sesión** | Termina la conexión, si todavía tiene una, y se conecta de nuevo con la misma configuración. Una clave, o una contraseña o contraseña que ya se ha firmado, se inicia por sí misma; cualquier otra cosa se pregunta de nuevo. Comienza de una vez, sin esperar a una vieja conexión que dejó de responder, por ejemplo, después de un cambio de VPN. |

## 6. Pestañas, paneles y ventanas

### Pestañas

- Las pestañas se encogen para adaptarse a la barra mientras sus títulos permanecen legibles. Cuando más están abiertos, la barra muestra tantos como caben entre dos flechas y + se queda a la derecha: haga clic o mantenga pulsada una flecha, o desplace la rueda del ratón o deslice sobre las pestañas, para ver las otras (arriba muestra las anteriores), y una pestaña nueva o elegida se desplaza a la vista. Mantenga el puntero en una pestaña para ver su nombre completo: el nombre de una sesión guardada seguido de (Guardado), o la dirección de una conexión que no se guarda. Una pestaña que no está mirando muestra un anillo cuando llega una nueva salida.
- Haga clic derecho en una pestaña para **Renombrar sesión**, **Duplicar sesión**, **Mover sesión a una ventana nueva**, **Solo lectura**, **Reiniciar sesión**, **Borrar historial de desplazamiento**, **Enviar señal**, **Mover sesión a la izquierda**, **Mover sesión a la derecha** y **Cerrar**. Véase [Cuando una sesión se atasca](#si-una-sesión-deja-de-responder).
- **Duplicar sesión** abre de nuevo la misma sesión al lado. Una sesión guardada se conecta de nuevo, y un terminal local comienza en la misma carpeta. Una conexión que no fue guardada, como una conexión rápida, abre otro shell en la misma conexión de inicio de sesión sin pedir la contraseña; la conexión permanece abierta hasta que se cierre la última de sus pestañas. Una vez que dicha conexión ha terminado, el duplicado es un formulario de nueva conexión con el mismo host y cuenta, esperando la contraseña.
- ⌘1 a ⌘8 seleccionan una pestaña por posición, y ⌘9 selecciona la última. ⇧⌘] y ⇧⌘[ muestran la siguiente y anterior pestaña.
- Una pestaña movida a su propia ventana mantiene su conexión. El botón a la derecha de la barra de título de esa ventana, o **Ventana › Mover ventana a la barra de pestañas**, lo devuelve.

### Dividir paneles

- Arrastre una pestaña a la izquierda, derecha, superior o inferior de un panel para dividirla en ese lado, o en el medio de un panel para mostrarlo allí.
- ⌘D divide el panel actual lado a lado, y ⇧⌘D lo divide arriba e abajo. Sólo se separan sesiones conectadas y terminales locales.
- Una división se muestra como una pestaña **Espacio de trabajo** cuya punta de herramienta lista sus paneles. Cada panel tiene su propio encabezado; arrastre el encabezado a otro borde para mover el panel, o a la barra de pestañas para que sea una pestaña separada de nuevo. El × en un encabezado de panel se desconecta y cierra esa sesión.
- Cada panel puede ser dividido de nuevo, y los divisores pueden ser arrastrados.
- ⇧⌘↩ maximiza o restaura un panel. Los tipos ⌥⌘I en todos los paneles de la división a la vez. **Cerrar vista dividida** convierte los paneles de nuevo en pestañas.

### Ventanas

Utilice **Archivo › Nueva ventana** (⌘N), o haga clic derecho en el icono Dock y elija **Nueva ventana**. Cada ventana tiene sus propias pestañas y utiliza las mismas conexiones guardadas. Cerrar la última ventana de espacio de trabajo deja Gloamux.

## 7. Archivos

### Barra lateral de archivos

1. En el diseño por defecto, elija **Archivos** en la barra de herramientas.
2. La barra lateral muestra los archivos del panel enfocado: se abre un panel de servidor en su carpeta de inicio de sesión, y se abre un terminal local en su carpeta principal. Haga clic en otro panel y el árbol cambia a él.
3. Haga clic en la flecha para expandir una carpeta, haga doble clic para entrar en ella y utilice `..` o ⌘↑ para volver a subir.

- ⌘-click o ⇧-click selecciona varios archivos para descargar a la vez.
- **Subir** en el título de la barra lateral envía archivos a la carpeta seleccionada. También puede soltar archivos Finder en una carpeta.
- Haga clic derecho para **Abrir**, **Expandir** o **Contraer**, **Vista rápida**, **Descargar**, **Renombrar**, **Eliminar**, **Nueva carpeta**, **Mostrar en el Finder** y **Copiar ruta**.
- **Seguir la carpeta del terminal**, en la parte inferior, mantiene el árbol en la carpeta actual del shell. Está desactivada por defecto.
- **Actualizar** primero comprueba que la conexión todavía responde. Si el servidor no responde en unos pocos segundos, por ejemplo después de que la red se desplomó, la sesión termina como perdida a la vez y la barra lateral muestra **Conexión perdida** con **Reconectar**, en lugar de cada carpeta que espera a tiempo. **Actualizar** en Transferencia de Archivos comprueba de la misma manera.
- Arrastre el borde de la barra lateral para redimensionarlo.

### Progreso de las transferencias

Cada carga y descarga obtiene una fila en la parte inferior de la barra lateral de los archivos con el porcentaje, el tiempo que queda y el tamaño izquierdo. Hasta cinco filas se muestran a la vez. Una fila terminada se mantiene durante 10 segundos.

### Transferencia de archivos en dos paneles

La cola Transfers se ajusta a la altura de la ventana disponible. Arrastre el divisor para elegir una altura para esta ventana. Cambiar a la terminal y la espalda mantiene esa altura. Haga doble clic en el divisor para restaurar el tamaño automático.

Este Mac está a la izquierda, un servidor conectado a la derecha y la cola de transferencia de abajo.

- En Default, el panel de servidor vacío le permite elegir un servidor conectado o abrir una nueva conexión SSH. Iniciar sesión le devuelve a File Transfer con la misma carpeta en su Mac. Si cambias a otra pestaña mientras inicias sesión, Gloamux te mantiene allí.

- Ábrelo con **Transferencia de archivos** en la barra de herramientas Predeterminado (la barra de pestañas elige el servidor), el botón Classic **Transferencia de archivos** o **Doble panel** en el panel Workbench SFTP.
- Arrastre archivos entre los paneles o utilice los botones de flecha. Las carpetas copian con todo lo que hay dentro.
- Cuando los nombres ya estén tomados, elija **Reemplazar** o **Omitir existentes**.
- La cola comienza con dos ranuras para transferencias independientes. Cada dos segundos mide el rendimiento de carga y descarga agregada. Con un retraso se añade una ranura si el rendimiento promedios de al menos 2 MiB/s por ranura, hasta cinco. Después de dos muestras lentas se reduce el límite de una ranura a la vez, permitiendo que las copias activas para terminar. Los archivos más pequeños conocidos suelen comenzar primero, incluyendo los archivos dentro de una carpeta. Sobre SFTP una carpeta copia cuatro de sus archivos a la vez; si uno falla, los que ya están copiando terminan y no comienzan más. Las listas de archivos actualizan las carpetas que se transfieren cambiadas una vez por cada lote. Los objetos de espera más tempranos tienen turnos regulares. Las transferencias con lecturas y escrituras superpuestas preservan su orden, y una sola conexión FTP o FTP transfiere un elemento a la vez. Al volver a probar la carpeta, se copia de nuevo un archivo de destino que falta.
- Las transferencias escriben a un nombre temporal primero y luego reemplazan un archivo existente en un paso, por lo que una transferencia fallida o cancelada deja intacto el archivo existente. Un servidor SFTP que no puede reemplazar un archivo en un paso rechaza la sobreescritura y mantiene su archivo. Una transferencia interrumpida por un corte de SSH espera a que la sesión vuelva a conectarse y libere su ranura de cola. Gloamux comprueba la ruta, la clave de host y los metadatos de origen antes de reanudar. Si se detiene la reconexión automática, utilice **Volver a intentar**. Desconectar manualmente cancela las transferencias en esa pestaña.
- Lo que copia una transferencia se escribe antes de que el archivo entre en su lugar, por lo que después de un accidente, un abandono forzado o una conexión perdida Gloamux sabe cada copia temporal y si el último paso ocurrió. Una copia que se detuvo por una razón que desaparece (sin conexión, sin permiso, un disco lleno, un disco que se sacó) se mantiene, y su fila dice lo que espera; **Volver a intentar** continúa después de lo que se copió, también cuando sólo queda el último paso. Una copia que otra cosa cambió, o cuya fuente cambió, nunca se continúa o elimina: comienza de nuevo con un nuevo nombre temporal. Cuando no se puede guardar la lista de transferencias sin terminar, se rechaza una transferencia en lugar de comenzar sin ella. Una copia temporal se elimina sólo en el servidor y cuenta en la que se hizo.
- Sobre FTP y FTPS, un nombre que es un enlace, un enlace a un enlace, un vínculo roto, o una carpeta nunca se reemplaza, y tampoco es un nombre que el servidor no describe: Gloamux lee `MLST` y el `LIST` del padre, y se niega cuando no dicen que es un archivo ordinario. Un servidor que oculta enlaces no puede ser detectado, y un instante permanece entre el último listado y el renombrado. SCP no puede reanudar o comparar una copia.
- Haga clic con el botón derecho en un elemento remoto para **Descargar**, **Editar en este Mac**, **Cambiar permisos**, **Renombrar**, **Copiar ruta**, **Vista rápida**, **Nueva carpeta remota** y **Eliminar**. Haga clic derecho en un elemento local para **Subir**, **Vista rápida**, **Mostrar en el Finder**, **Renombrar**, **Nueva carpeta** y **Trasladar a la papelera**.
- Presione Espacio para un look rápido. Arrastre un elemento remoto al Finder para copiarlo allí.

### Editar en este Mac

**Editar en este Mac** abre un archivo remoto de hasta 100 MB en su aplicación Mac predeterminada, o TextEdit. Después de guardarlo allí, la barra lateral de archivos y la cola de transferencia de archivos muestran **Subir**. Gloamux comprueba que nadie haya cambiado la copia del servidor desde que la abrió, pregunta antes de reemplazarla y mantiene los permisos del archivo.

### Vista rápida

**Vista rápida** previsualiza archivos remotos de hasta 100 MB. Se copian en una carpeta temporal privada para la vista previa y se eliminan después.

### Protocolos

Las sesiones de SSH usan SFTP, SCP heredado o SFTP con respaldo de SCP cuando el servidor no tiene subsistema SFTP. Las sesiones FTP y FTPS utilizan FTP, FTPs explícitos o FTPS implícitos. FTPS cifra órdenes y datos. FTP simple envía todo, la contraseña incluida, sin cifrar.

## 8. Escritorio remoto

1. Elija **Nueva conexión** y expanda **RDP** (Windows Remote Desktop) o **VNC** (incluyendo macOS Screen Sharing).
2. Ingrese el host y la cuenta. **Recordar contraseña** mantiene la contraseña después del primer inicio de sesión exitoso.
3. Para llevar toda la conexión a través de SSH, elija una sesión de SSH guardada bajo **Por SSH**. El tráfico de escritorio VNC no está cifrado, por lo que un túnel SSH lo protege. El inicio de sesión de la cuenta Mac cifra las credenciales. La autenticación clásica de contraseñas VNC no cifra la secuencia de escritorio. El escritorio abre sólo su propio túnel a través de esa sesión, no los puertos guardados de la sesión hacia adelante, y pregunta sobre la clave de host de la sesión y las preguntas de inicio de sesión en el panel de escritorio.

- RDP comprueba el certificado del servidor y admite la autenticación de nivel de red. VNC admite una contraseña VNC clásica, o un nombre de cuenta y contraseña de Mac para compartir pantalla.
- Un escritorio RDP sigue el tamaño de su panel. En la configuración de conexión, **Resolución** puede fijar el tamaño remoto, con la imagen escalada para adaptarse al panel. **Optimizar para pantallas Retina** está disponible cuando se ajusta a la ventana. **Calidad de la conexión** va desde la mejor calidad (LAN) a Fastest (red lenta).
- Con **Compartir portapapeles** encendido, el texto copiado en cada lado se puede pegar en el otro, para RDP y VNC.
- El encabezado tiene un botón de pantalla completa. Una conexión caída se reconecta por sí sola cuando **Reconectar automáticamente** está activada.
- Las impresoras, tarjetas inteligentes, sonido, micrófonos, cámaras y carpetas compartidas no son redirigidas.

## 9. Otras conexiones

Abra o guarde estos desde la sección **Otra conexión** de la nueva pestaña de conexión:

| Amable | Configuración |
|---|---|
| Puerto serie | El dispositivo (de los conectados), la velocidad de 300 a 921600, bits de datos, paridad, bits de parada, control de flujo (RTS/CTS, DTR/DSR, o XON/XOFF), y codificación de texto. |
| Telnet | Host, puerto y codificación de texto. |
| Mosh | Host, usuario y puerto SSH. Utiliza la `mosh` instalada en tu shell de inicio de sesión. |
| Contenedor Docker | Contenedor (el selector lista los que se ejecutan), contexto, shell y usuario. |
| Kubernetes pod | Pod, contexto, espacio de nombres, contenedor y caparazón. |
| AWS Systems Manager | Instancia, perfil y región. |

El menú del dispositivo serie se carga cuando el formulario se abre y se actualiza cada segundo mientras se selecciona el puerto serie. Un nuevo formulario en blanco llena el dispositivo y el nombre cuando se conecta exactamente un adaptador serie USB. Con varios adaptadores, elija uno en el menú; los dispositivos guardados existentes y las rutas de tecleo se mantienen. El menú también incluye puertos Bluetooth y del sistema y tiene **Actualizar** para un escaneo inmediato. La línea de comandos lista las mismas rutas disponibles con `gloamux sessions serial-ports`.

## 10. Automatización

### Comandos rápidos

La barra lateral **Comandos rápidos** guarda comandos de una sola línea.

- **Añadir comando** guarda uno con un nombre. **Filtrar comandos** los busca.
- **Insertar** escribe el comando en el terminal seleccionado sin pulsar Return, para que pueda editarlo.
- **Ejecutar** muestra el comando y destino primero, luego lo escribe y presiona Return.

### Acciones según la salida

**Ajustes › Disparadores** observa la salida de cada terminal. **Añadir disparador**, luego establece un **Nombre**, un **Patrón** (texto o expresión regular, con **Coincidir mayúsculas y minúsculas**), y el **Acción**: mostrar una notificación, reproducir un sonido, o marcar la pestaña. Cada regla dispara como máximo una vez cada 10 segundos por terminal. Los disparadores nunca escriben nada. El emparejamiento corre al lado del terminal, por lo que la acción sigue la línea por un momento; cuando la salida llega más rápido de lo que puede ser emparejado, el exceso se salta, y una regla puede perder una línea en esa inundación.

Si `triggers.json` en la carpeta de espacio de trabajo no se puede leer o está dañado, **Ajustes › Disparadores** lo dice y Gloamux no cambia el archivo. Repararlo o restaurarlo, a continuación, elija **Volver a intentar**.

### Runbooks

**Terminal › Runbooks** mantiene los directorios Markdown con bloques de código `sh`, `bash`, `zsh` o `console`.

1. Elige una sesión.
2. Ejecute un bloque, o todos ellos, después de confirmar los comandos y destino. Aparece una advertencia para entornos etiquetados.
3. Con la integración de shell, Gloamux espera por cada bloque, se detiene en el primer fallo y mantiene el estado de salida y salida de cada bloque.

Los resultados siguen el texto de la orden cuando mueves un bloque. Compruebe el destino y la hora junto a cada resultado. Un libro de instrucciones de más de 2 MiB sólo muestra una vista previa. Puede ejecutar bloques completos individuales, pero ejecutar todo el archivo requiere dividirlo primero.

### Escribir en varios terminales

- Los tipos ⌥⌘I en todos los paneles de una división.
- **Ejecución múltiple** le permite seleccionar las pestañas de destino en la ventana. Compruebe las etiquetas de selección y producción antes de enviar. Se omiten las pestañas de solo lectura y desconectadas.
- La barra de composición Classic envía una línea a **Todas las sesiones**.

### Paleta de comandos

⇧⌘P encuentra una sesión guardada, una pestaña abierta o cualquier acción del espacio de trabajo, como divisiones, diseños, temas, grabaciones y directorios. Escriba `user@host` para conectarse directamente, o pegue un comando `sftp` para guardarlo como sesión.

## 11. Seguridad

### Entornos

Etiqueta una sesión o carpeta como Producción, Estadificación, Prueba o Desarrollo desde el menú **Entorno** con el botón derecho. Las sesiones heredan la etiqueta de su carpeta. La etiqueta colorea la pestaña, enmarca el panel y se muestra en la barra de herramientas y el título de la ventana de sesión.

Cada panel tiene un contorno, en el color de su etiqueta: fuerte en el panel seleccionado, débil en los demás. Sin una etiqueta, el contorno del panel seleccionado tiene el color de acento del tema. Mientras que el tecleo va a cada panel, todos ellos se esbozan en naranja.

### Comandos de riesgo

En los entornos elegidos bajo **Ajustes › Seguridad › Confirmar comandos de riesgo en** (Producción y Estadificación al principio), un comando que coincide con un patrón espera a que usted lo confirme. Los patrones cubren comandos como `rm -rf`, `shutdown`, `mkfs`, `dd of=`, `DROP TABLE`, `DELETE FROM` sin `WHERE`, `kubectl delete`, `terraform destroy`, `git push --force`, `systemctl stop` y `chmod -R`. Edítelos bajo **Patrones**, una expresión regular por línea, o elija **Restaurar valores predeterminados**.

### Accesibilidad del host

**Mostrar accesibilidad de hosts** abre y cierra una conexión TCP con el puerto SSH de cada host guardado visible cada pocos minutos, sin iniciar sesión, y muestra el resultado como un punto en el árbol. Apágalo en **Ajustes › Seguridad**.

### Portapapeles

Los programas pueden copiar en su portapapeles con OSC 52 sólo después de encender **Permitir que los programas copien al portapapeles**. Nunca pueden leerlo.

## 12. Importación, exportación y copias de seguridad

### Sincronización cifrada con iCloud (Plus)

1. Habilitar iCloud Drive en ambos Mac con la misma cuenta de Apple. En **Configuración → General → Sincronización cifrada de iCloud**, elija **Configurar → Primera Mac**. Guarde la clave generada en un lugar seguro, confirme y active la sincronización. Espera a que la carga termine.
2. En el otro Mac, elija **Otra Mac** e introduzca la misma tecla. Elegir First Mac de nuevo crea un conjunto separado. Su catálogo personal se fusiona por identificación. Las preferencias sincronizadas inicialmente siguen al primer Mac.
3. Mientras que el espacio de trabajo está desbloqueado y Plus está activo, la aplicación comprueba cada 30 segundos. Elija **Sincronizar ahora** para comprobar inmediatamente. Los cambios y supresiones se propagan. Si ambos Macs cambiaron el mismo elemento fuera de línea, elija qué edita para guardar. Para nombres duplicados o configuraciones locales incompatibles, arregle las entradas afectadas y vuelva a intentarlo. Respaldo primero si ambos Macs ya tienen catálogos.

Sync incluye jerarquía de carpetas, orden, etiquetas de entorno, destinos de conexión y nombres de usuario, el tema, tamaño de texto de la aplicación, fuente terminal, cursor, espaciado, opacidad, contraste, ligaduras, ancho de carácter ambiguo, campana y rebote Dock. Los puertos seriales, las rutas de proxy o salto, los escritorios de puerta de enlace y las conexiones clave de la sesión permanecen locales. Se excluyen contraseñas, datos de bóveda, claves y agentes SSH, decisiones de confianza, comandos de inicio, rutas locales y datos Team. Añadir credenciales en cada Mac. Evita poner secretos en los nombres.

**Desactivar** elimina la clave de sincronización de este Mac y deja el catálogo local y los archivos cifrados en iCloud Drive. Quédate con tu llave. Gloamux no puede recuperarlo. Sync es opcional y no reemplaza una copia de seguridad.

Con la aplicación abierta, utilice `gloamux config sync-status` o `gloamux config sync-now`. Las opciones de configuración y conflicto permanecen en Configuración. Nunca pongas una tecla de sincronización en la línea de comandos.

### Importar sesiones

Elija **Importar sesiones** en el menú **Nueva conexión** de la barra de herramientas, o **Importar** en el menú **+** del árbol. Gloamux muestra una vista previa primero.

| Fuente | Archivo |
|---|---|
| Xshell | Un archivo de sesión, una carpeta de sesiones o una copia de seguridad compatible con `.xts` |
| OpenSSH | `~/.ssh/config` u otro archivo de configuración |
| MobaXterm | `.mxtsessions` o `MobaXterm.ini` |
| PUTY y KITY | Períodos de sesiones exportados del registro (`.reg`) |
| CSV | Un archivo con una columna `host` |
| Gloamux | Un archivo `.gloamuxsessions` |

Gloamux mantiene carpetas y lee usuarios, puertos, claves, proxys y hosts de salto. Las pasarelas de MobaXterm SSH y los proxys PuTTY SSH se convierten en sesiones de host de salto, y se mantienen los puertos de PuTTY hacia adelante. Las contraseñas nunca se importan. Las listas de vista previa omiten entradas y configuraciones para revisar, como archivos clave que estaban en Windows.

### Exportar sesiones

**Exportar todas las sesiones** en el menú **+**, o **Carpeta de exportación** desde el menú de clic derecho de una carpeta, escribe un archivo de sesiones Gloamux, un archivo CSV o configuración OpenSSH. Estas exportaciones contienen detalles de conexión y rutas clave. Revísalos antes de compartirlos. Se excluyen las contraseñas y los contenidos de claves privadas. Las rutas clave en su carpeta principal se escriben como `~/…`.

Columnas CSV: `host` (requerido), y opcionalmente `folder` (por ejemplo `Team/Prod`), `name`, `port`, `username`, `protocol` (`ssh` o `sftp`), `identity file`, `proxy type`, `proxy host`, `proxy port` y `jump` (otra fila `folder/name` o `user@host:port`).

### Todos los ajustes en un archivo

**Ajustes › General › Todos los ajustes › Exportar** guarda sesiones con sus cuentas, comandos rápidos, disparadores, runbooks, teclas de host, el tema, el diseño, la configuración y el almacén de contraseñas en un archivo `.gloamuxconfig`, con un archivo `.sha256` al lado.

La aplicación te pide que confirmes una contraseña de respaldo. Manténgala separada de la contraseña maestra de la bóveda. Las copias de seguridad más viejas siguen abiertas. Con la aplicación cerrada, utilice `gloamux config export PATH --password-stdin` o `gloamux config import PATH --password-stdin` y proporcione una línea sobre la entrada estándar. El CLI cifra por defecto y solicita una contraseña oculta en un terminal. Utilice `--plaintext` sólo para una copia de seguridad deliberadamente legible. Para una restauración de legado, utilice `config import PATH --plaintext` para revisar el origen y cambiar las categorías, luego agregue `--confirm-restore` para aplicarlo.

- La bóveda permanece sellada bajo su contraseña maestra, que no está en el archivo. Las contraseñas recordadas en este Mac no están incluidas.
- **Importar** comprueba el archivo contra su `.sha256`, reemplaza todos ellos, y reinicia Gloamux. Los anteriores se guardan primero en la carpeta `Backups` de la carpeta de datos de Gloamux.
- Una copia de seguridad sin bóveda deja la bóveda actual sola.

## 13. Apariencia y texto

- **Tema del espacio de trabajo** en la barra de herramientas o la paleta de comandos ofrece 87 temas de espacio de trabajo: los propios de Gloamux, paletas Linux como Ubuntu, Kali, GNOME, KDE Breeze, Tango y la consola Linux, y temas populares de Visual Studio Code como GitHub, One Dark Pro, Drácula, Tokyo Night, Catppuccin, Nord y Gruvbox. Buscar en la lista por nombre. Cada terminal utiliza el tema seleccionado.
- **Ajustes › Texto** establece la fuente y el tamaño de la sesión, un bloque, subrayado o barra de cursor que puede parpadear, y la opacidad de fondo sobre un escritorio borroso.
- Los iconos del prompt de Powerline y Nerd Font funcionan con **Monoespaciada del sistema** y otras fuentes de sesión. Gloamux incluye un símbolo de respaldo, por lo que estos iconos no necesitan ninguna instalación de fuente separada. Para utilizar una cara de texto parcheada completa, instálela y selecciónela en **Ajustes › Texto › Fuente**.
- ⌘+, ⌘−, y ⌘0 cambian la fuente de sesión en un terminal. Fuera de una sesión, o con ⌥ añadido en cualquier lugar, cambian la **Tamaño de letra de la aplicación** (8 a 28 pt), que mide el resto de la interfaz, incluyendo botones y menús.
- **Idioma** en **Ajustes › General** ofrece inglés, chino tradicional, chino simplificado, japonés y español. Por defecto, Gloamux sigue el lenguaje del Mac. El propio texto de Gloamux cambia a la vez, y los menús macOS dibuja cambiar la próxima vez que se abre Gloamux.

## 14. Integración con el Mac

- **Barra de menús** · El icono de terminal en la barra de menús encuentra y abre sesiones guardadas, reabre las sesiones recientes, inicia y detiene las sesiones con reglas de reenvío guardadas (que muestran cuántos reenvíos se están ejecutando), y lista las pestañas cuyos comandos terminaron. Apágalo con **Mostrar en la barra de menús** en **Ajustes › General**.
- **Spotlight** · Las sesiones guardadas aparecen en Spotlight por nombre, usuario y host, nunca contraseñas. Elegir uno lo abre en Gloamux. Apágalo con `gloamux settings set spotlight off`.
- **Accesos rápidos** · La aplicación Shortcuts ofrece **Abrir sesión guardada** y **Nueva terminal local**.
- **Siri renunció a la protección** · Un espacio de trabajo abierto permanece en funcionamiento cuando el servicio de tareas de Siri envía su solicitud de limpieza. Todavía puedes dejar Gloamux con ⌘Q o el Dock.
- **Vínculos** · `gloamux://open?id=SESSION_ID` abre una sesión guardada, y `gloamux://new-terminal` abre una terminal local.
- **Dock** · Haga clic derecho en el icono Dock para **Nueva ventana**.
- **Volver a abrir las pestañas al iniciar** · En **Ajustes › General**, se abren las sesiones y terminales locales que estaban abiertos cuando Gloamux paró.

## 15. Agentes de IA (MCP)

El acceso a los agentes está apagado hasta que lo enciendas.

1. Abra **Ajustes › Agentes** y encienda **Permitir agentes de IA**.
2. Copie la **Comando MCP** (`gloamux mcp`) en la configuración MCP de su agente. Código Claude: `claude mcp add gloamux -- /Applications/Gloamux.app/Contents/Resources/bin/gloamux mcp`.
3. En **Sesiones permitidas**, elija **Añadir**, o utilice **Permitir agentes de IA** en el menú de clic derecho de una sesión.

Lo que un agente puede hacer:

- Utilice `get_workspace_status` para ver las sesiones permitidas, las herramientas disponibles para cada pestaña abierta, las políticas de revisión configuradas y efectivas, y los recuentos actuales de revisión y salida compartida. `list_sessions` muestra la misma información de sesión. Las contraseñas y las claves nunca se incluyen.
- Abrir una sesión permitida con `open_session`. Espera hasta cinco segundos por defecto e informa si la sesión está lista, conectando o esperando el inicio de sesión, incluyendo Touch ID o la contraseña de Mac, o la verificación del host en Gloamux. Utilice la lista de capacidades de la pestaña para elegir una herramienta. El protocolo de conexión por sí solo no puede establecer qué sintaxis de comando acepta un host.
- Lea el texto que comparte con **Terminal › Salida y uso compartido › Compartir con agentes**: la selección, la salida del último comando o la pantalla. Las contraseñas, tokens y claves privadas reconocidas se sustituyen primero por `[REDACTED]`. Compruebe lo que comparte, porque un secreto en otra forma se puede perder.
- Ejecute un comando en una sesión SSH que esté abierta y conectada (`run_command`). Se ejecuta al lado de su terminal, en la misma conexión, y el agente obtiene su salida, texto de error y estado de salida. Cuando la política de sesión requiere revisión, Gloamux muestra el agente, sesión, destino, razón y comando completo en la pestaña de la sesión. Elija **Ejecutar** para aprobar. Si Gloamux está delante, la pestaña se adelanta. Si está en segundo plano, se queda allí para que no tome su escritura, y una notificación dice que un agente está esperando, sin el comando; elija la notificación para ir a la pestaña. Mientras corre y durante unos segundos después, el panel muestra lo que corrió y su estado de salida. La captura se limita a 128 KiB por comando a través de ambas corrientes; el control de terminal, como colores y secuencias de escape, se elimina y se editan secretos reconocidos; y un comando se detiene después de 30 segundos a menos que el agente solicite hasta 600. En ese límite, los servidores que ejecutan SSH como root detienen el comando; otros lo dejan terminar.
- Ejecute una línea en el terminal en vivo y reciba lo que imprime (`run_terminal_command`), sin que lo comparta. Esto mantiene la carpeta, los modos y los inicios de sesión de la terminal, y funciona en dispositivos de red y otras líneas de comandos interactivas donde `run_command` no puede. Sigue la política de aprobación de la sesión y [lo que deja a los agentes recibir](#salida-del-terminal-para-agentes). Gloamux lo escribe sólo a un prompt, sin nada ya tecleado. El comando de un agente a la vez se sigue en una terminal.
- Enviar varias líneas, o iniciar un programa que se mantiene abierto, con `propose_command`. Devuelve a la vez, y `get_proposal` luego da la salida cuando el terminal estaba en un prompt. De lo contrario, o con **Solo lo que comparto**, `sent` significa sólo que Gloamux aceptó la entrada; utilice **Terminal › Salida y uso compartido › Compartir con agentes** cuando el resultado esté en pantalla. El agente puede leer extractos de la pestaña o sesión y utilizar el cursor `shared_output_after` de la propuesta para encontrar los más nuevos.
- Lea un archivo de texto de hasta 1 MB (`read_file`) sobre la conexión de archivos de la sesión: SFTP o SCP en SSH, o FTP y FTPS. La pestaña muestra la ruta completa y le pide a **Permitir** ella, bajo las mismas reglas que `run_command` abajo; una ruta de la carpeta de inicio de sesión como `~/app.env` se escribe en su totalidad. Los secretos reconocidos se sustituyen por `[REDACTED]` antes de que el agente obtenga el texto, que viene en partes de hasta 2.000 líneas y 64 KB. Un archivo que falta, una carpeta, un archivo de más de 1 MB, o uno que no es el texto UTF-8 se rechaza antes de que se le solicite.
- Para un archivo dotenv, llame a `read_file` con `names_only` ajustado a true. Opcionalmente suministrar hasta 128 `keys` distintos. La respuesta enumera cada nombre y su estado: `set`, `empty`, `missing`, o `unknown`. Sin una lista se muestran asignaciones reconocidas. Los nombres usan letras, dígitos y subrayados de ASCII y no pueden comenzar con un dígito. Un nombre es `missing` sólo cuando todo el archivo fue leído y entendido. Es `unknown` cuando el archivo tiene líneas en otro formato, define el nombre dos veces con diferentes valores, no es UTF-8, llegó sólo en parte, o no se pudo leer. `unknown_reason` entonces dice por qué, un campo con una razón propia tiene `reason`, y `next_step` sugiere qué hacer. Los Estados que podrían ser informados se mantienen. Los valores nunca se devuelven. Las páginas cuentan nombres y omiten la versión del archivo. En la revisión de un archivo ordinario leído, elija **Enviar solo nombres** para compartir estos estados en lugar del texto. Se aplica la política habitual de las sesiones. Esta opción evita la revisión adicional de rutas sensibles.
- Leer contenido sensible del archivo requiere revisión incluso en Permitir todo, y también lo hacen los comandos que imprimen credenciales sin nombrar un archivo: variables de entorno (`env`, `printenv`, `export -p`), configuración de servicio (`systemctl show`, `systemctl cat`), configuración de contenedor (`docker inspect`, `docker compose config`, `kubectl get pod -o yaml`), y secretos almacenados (`vault kv get`, `gh auth token`). Una forma que se mantiene en campos inofensivos, como `systemctl show -p ActiveState` o `docker inspect -f '{{.State.Status}}'`, sigue la política habitual. Gloamux va por nombres y texto de órdenes, por lo que un script o un archivo con un nombre ordinario todavía puede imprimir un secreto. Inspeccione las reglas personalizadas con `gloamux agents sensitive`. Eliminarlos en la aplicación. Los listados de directorios y estados de campo evitan esta revisión adicional.
- Compruebe `gloamux agents output` para la política de salida. Los secretos reconocidos son enmascarados por defecto. Puede requerir revisión o bloqueo de la salida afectada, y requerir revisión de la salida de producción. La salida no aprobada se retiene después de 15 minutos. El enmascaramiento puede perder formatos desconocidos.

- Liste un directorio con `list_directory` sobre la misma conexión de archivos y bajo la misma política de revisión que `read_file`. Las entradas incluyen un nombre, tipo y tamaño cuando están disponibles. Utilice `next_offset` para la página siguiente cuando el resultado esté cerrado.
- Buscar nombres en un directorio con `search_files` o líneas coincidentes en un archivo con `search_file_content`. Tanto la revisión de archivos como las consultas literales, sensibles a los casos, en el texto redactado. Utilice `limit` (hasta 50) y `offset` desde `next_offset`. Las coincidencias de archivos pueden incluir hasta cinco `context_lines` en cada lado. Para una coincidencia recortada, utilice `read_file` en su número de línea. Para una línea dividida, pase tanto `next_offset` como `next_line_byte_offset` como `offset` y `line_byte_offset` en la siguiente lectura. Cada lectura recoge el archivo actual.
- Seleccionar por ID de sesión cuando los nombres se superponen. Utilice una pestaña ID cuando varias pestañas califican. Gloamux rechaza objetivos ambiguos y comprueba la conexión y los permisos de nuevo antes de la ejecución. Solo se podrá presentar una continuación para cada plan fallido.
- Utilice `get_session_context` para funciones de pestañas, políticas y observaciones de este MCP se ejecutan en la conexión actual (hasta una hora, limitada a solicitudes retenidas). Un comando que funcionó una vez no establece la compatibilidad de la shell. `preview_operation` comprueba la política y la sintaxis común falla localmente. No se ejecuta ningún comando y no se concede ninguna aprobación. `requires_review` informa de la política local actual sin invocar un modelo. Enviar cheques de acceso y rutas remotas de nuevo.
- Para comandos, ediciones, planes, navegación del navegador y acciones del navegador, envíe una `idempotency_key` única (1-128 UTF-8 bytes). Los reintentos idénticos en esta conexión MCP devuelven la solicitud retenida. Dentro de siete días, una clave correspondiente bajo el mismo nombre de cliente bloquea la reejecución incluso después de reiniciar. Una conexión diferente no puede recuperar la salida original. Verificar los efectos sobre un resultado no disponible o después de la caducidad.
- Pase `wait_seconds` (0-25) a `read_shared_output` con la ficha fuente y el último identificador de extracto. Para `read_file` y `search_file_content`, pase el `file_version` devuelto en las páginas siguientes para detectar cambios en el texto redactado. En `file_changed`, deseche las páginas anteriores y comience de nuevo.
- Con Plus, pasar el `revision` del plan como `since_revision` a `get_proposal` para el progreso y `changed_steps`. Mantenga los pasos anteriores localmente. Con `wait_seconds`, la llamada puede volver tan pronto como un paso cambie.
- Con Plus, llame a `begin_task` antes de comenzar a trabajar y mantenga el token de recuperación privado. Llamarlo de nuevo gira el token. Durante siete días, `recover_task` puede mostrar las últimas 200 solicitudes de no navegador rastreadas desde la inscripción, sujetas al acceso de la sesión actual. Dar el token sólo a un destinatario previsto. La recuperación muestra estado, estados de paso, caminos cambiados y cuenta de instantáneas. No concede derechos de ejecución. Después de reiniciar, se desconocen los resultados de los informes guardados. Verifique los efectos remotos antes de reanudar.
- Utilice `list_proposals` para encontrar identificaciones recientes en esta conexión MCP. Encuestar `get_proposal` con `compact: true` para omitir la salida de órdenes. Compruebe `approval` y `execution.outcome` por separado. Siga `suggested_action` en los errores. Un tiempo de espera deja el resultado remoto incierto.
- `read_proposal_output` también puede buscar (`query`, con hasta cinco `context_lines`), devolver las últimas líneas (`tail_lines`), o dar un contorno (`summary`: contar líneas, primera y última líneas, y líneas que parecen errores, elegidos por reglas y no por un modelo). Con `cursor` y `wait_seconds` sigue un comando terminal que todavía está en ejecución y devuelve sólo lo que es nuevo. `max_output_bytes` (256–65536) limita lo que devuelve una respuesta.
- `read_shared_output` devuelve los extractos más recientes que caben, y sólo los más nuevos después de un cursor (`next_after`, `remaining_count`). Lea un extracto largo en partes con `excerpt`.
- Las previsualizaciones de comandos muestran hasta 16 KiB por secuencia, o 8 KiB para comandos de terminales. Pase `stdout_cursor` o `stderr_cursor` como `cursor` a `read_proposal_output` con el ID de la propuesta, secuencia y el paso del plan de una base, si procede. Siga `next_cursor` mientras esté presente. Los bytes más allá del límite de captura (`capture_truncated`) se pierden.
- Los comandos exec de SSH y los pasos de planificación tienen estado de shell independiente. Usa caminos absolutos. Con Plus, compruebe los efectos del paso fallido antes de usar `resume_plan` en la misma conexión. Suministrar la sesión, la propuesta original ID y un comando `replacement`. Gloamux aplica las reglas de revisión actuales al reemplazo y omite los pasos como un nuevo plan.
- Cambiar un archivo de texto de hasta 1 MB, o crear uno (`propose_file_edit`). El agente nombra el texto a reemplazar, que debe ocurrir exactamente una vez en el archivo, o da el contenido de un nuevo archivo. Cuando la política de sesión requiere revisión, la pestaña muestra la diferencia exacta con líneas eliminadas en rojo y líneas añadidas en verde. Elija **Guardar** para aprobar. Gloamux luego comprueba que el archivo sigue siendo exactamente como era cuando se propuso el cambio, escribe la nueva versión junto a él, mantiene los permisos del archivo, y lo mueve a su lugar en un paso; si el archivo cambió mientras tanto, no se escribe nada y se le dice al agente que lo lea de nuevo. Una nota en la parte inferior de la pestaña entonces dice que el archivo fue guardado, o que no lo fue y por qué.
- Con Plus, ejecute un plan (`propose_plan`): hasta 20 comandos en orden en una sesión SSH, después de una revisión que numera cada comando. Corren al lado de su terminal como `run_command`, se detienen en el primero que falla (un estado de salida no cero, el límite de tiempo, o un error), y omiten el resto; el agente obtiene el estado de cada paso, salida y estado de salida. Un plan se ejecuta sin revisión sólo cuando cada paso podría por su cuenta.
- Con Plus, use el [panel del navegador](#panel-del-navegador), una vez que **Panel del navegador** esté encendido en **Ajustes › Agentes**. Véase infra.

### Salida del terminal para agentes

**Ajustes › Agentes › Salida del terminal** establece lo que los agentes reciben de sus terminales:

| Elección | Qué agentes reciben |
|---|---|
| **Solo lo que comparto** | Texto que comparte con **Terminal › Salida y uso compartido › Compartir con agentes**. |
| **Resultados de los comandos que envían los agentes** (por defecto) | También lo que un comando un agente enviado impreso, para esa conexión de agente por sí solo. |
| **Resultados y la pantalla actual** | También lo que muestra la terminal de una sesión permitida (`read_terminal_screen`), quien la escribió. Con un cursor, sólo lo que es nuevo. |

Cada sesión permitida puede tener su propia elección en su menú. La pantalla de una sesión de producción se comparte sólo cuando se elige en esa sesión. Bajo cada sesión se ve la elección que se mantiene y de dónde viene: set para esta sesión, la configuración general, o el límite de producción. `gloamux agents status` (`terminal-output`, `terminal-output-source`) y agentes (`terminal_sharing`, `terminal_sharing_source`) obtienen el mismo. `gloamux agents manual-output [SESSION]` devuelve una sesión, o cada terminal, a compartir a mano.

Volviendo a compartir a mano, o terminando el acceso de un agente, también recupera resultados anteriores. Se quedan de vuelta cuando compartes resultados de nuevo más tarde. El texto que compartes a mano no se ve afectado.

Gloamux sigue un comando desde el prompt que fue tecleado al siguiente, y le dice al agente lo seguro que es el final:

| `completion` | `confidence` | Significado |
|---|---|---|
| `shell_integration` | alta | El proyectil informó del estado de fin y de salida (OSC 133). |
| `prompt` | medio | El mismo aviso volvió. Los dispositivos de red no reportan estado de salida. |
| `changed_prompt`, `similar_prompt` | baja | Un prompt relacionado, como `sw1(config)#`, u otra línea que parece un prompt. |

Seguir también termina cuando el comando se detiene en un paginador, una pregunta o una contraseña (`awaiting_input`), en el límite de tiempo (`timed_out`: 30 segundos, o hasta 600; el comando no se detiene), cuando se escribe en el terminal (`interrupted`), cuando se abre un programa de pantalla completa, o cuando la conexión termina. Lo que viene después no se envía, y un agente no puede escribir en un prompt de contraseña. Los secretos reconocidos son reemplazados primero, y a lo sumo 128 KiB se guardan. Un secreto en una forma inusual se puede pasar por alto.

### Recursos y prompts de MCP

Los clientes que admiten recursos MCP pueden adjuntar `gloamux://guide` para la guía de herramientas y `gloamux://workspace` para la misma visión general del espacio de trabajo en vivo que `get_workspace_status`.

Con Plus, abra **Terminal › Runbooks**, haga clic con el botón derecho en una Runbook, y elija **Compartir el runbook con agentes de IA**. La versión guardada de Markdown aparece en `gloamux://runbooks` y como un indicador seleccionable en clientes que soportan los avisos MCP. Runbooks comienza privada. Compartir permisos de acceso de lectura mientras el acceso de agente está activado y el espacio de trabajo está desbloqueado. Gloamux edita secretos reconocidos. Revisa el Markdown antes de compartir. Si lo editas, comparte la versión guardada de nuevo. Para revocar el acceso, elija **Dejar de compartir el runbook** o ejecute `gloamux runbooks unshare NAME`. Actualizar la lista del cliente para ver los cambios en el uso compartido.

El indica agentes guía `diagnose-session`, `safe-edit-remote-file` y `debug-browser-page` a través de flujos de trabajo comunes. El indicador del navegador aparece cuando los agentes tienen acceso al panel del navegador Plus. Prompts y Runbooks proporcionan contexto. Las herramientas siguen las reglas actuales de aprobación del espacio de trabajo y la sesión.

En una sesión interactiva de Claude Code, escriba `@` para encontrar un recurso o `/` para encontrar un prompt. Con el servidor registrado como `gloamux`, use `@gloamux:gloamux://guide` o `/mcp__gloamux__diagnose-session`. [Guía MCP de código Claude](https://code.claude.com/docs/en/mcp#use-mcp-resources)

**El panel del navegador para los agentes** (Plus):

- `browser_open` abre una dirección en una nueva página privada, sin sus cookies o inicios de sesión, como un servidor de desarrollo en `localhost`. Su pestaña muestra un destello, y el campo de dirección dice qué agente lo abrió. El agente puede leer el texto de sus propias páginas (`browser_read`), tomar una foto de lo que muestra el panel o de toda la página (`browser_screenshot`), y leer sus mensajes de consola, errores y promesas rechazadas (`browser_console`) de inmediato, sin revisión.
- `browser_list` muestra al agente sólo el host de sus propias páginas, nunca su dirección o título. Leer uno de ellos o tomar una foto de él espera su revisión.
- `browser_read` también puede numerar los botones, enlaces y campos visibles de la página; el valor de un campo de contraseña nunca aparece en la lista. Con `browser_act` el agente pide hacer clic en uno, escribir texto en él, pulsar una tecla (Entrar en un formulario lo envía), o elegir una opción. Una petición que te espera flota como una carta en la parte inferior de la página con exactamente lo que va a pasar, su riesgo y por qué, la dirección a la que va, los campos que llena, y la razón del agente, con **Permitir** y **Rechazar**; el botón **!** dice lo que va de nuevo al agente. Otras peticiones para la misma página esperan detrás de ella. Los números de elemento pertenecen a una página: un elemento que ya no es el que lee el agente no se utiliza, y al agente se le dice que lea la página de nuevo. Los agentes actúan sólo en las páginas privadas que abrieron; sus propias páginas se niegan con `not_your_page`, y leerlas espera su revisión.
- **Acciones en sus propias páginas** en **Ajustes › Agentes** decide lo que va adelante sin ti: **Revisar cada acción** (el valor predeterminado para nuevos espacios de trabajo), **Permitir acciones habituales** o **Permitir acciones habituales y, tras una espera, las de bajo riesgo** con **Tiempo para responder** de 5, 10 (el valor predeterminado), 15 o 30 segundos. Un espacio de trabajo que tenía **Actuar en sus propias páginas sin revisión** en inicios con **Permitir acciones habituales**; iniciar sesión, pagar, eliminar y las otras acciones de alto riesgo ahora siempre esperan.
  - Rutina, sin revisión: siguiendo un enlace plano, escribiendo en una búsqueda o un campo ordinario, eligiendo de una lista, abriendo una sección o un menú que sólo cambia lo que la página muestra, desplazándose, yendo hacia atrás o hacia adelante. Mientras se ejecuta, y durante dos segundos después, la página no puede enviar formularios, `fetch`, XHR, balizas o mensajes WebSocket, ni abrir una dirección que actúa; si lo intenta, la acción termina como **No se hizo: la página intentó enviar datos** y las solicitudes posteriores en ese sitio le esperan.
  - Bajo riesgo, después del retraso: marcar una casilla, abrir un menú con un efecto poco claro, enviar un formulario de búsqueda. La tarjeta cuenta hacia abajo (**Adelante en N segundos sin respuesta**) sólo mientras la página se muestra y se selecciona, el Mac está despierto y desbloqueado, y el espacio de trabajo está desbloqueado; de lo contrario espera. **Detener la cuenta atrás** lo mantiene esperando. Antes de seguir adelante Gloamux comprueba la página, la dirección y el elemento de nuevo; si algo cambió termina como **La página cambió antes**. Sólo una petición por página cuenta atrás, y después de rechazar cualquier cosa en un sitio en una conversación, nada allí va adelante por sí mismo otra vez.
  - Las acciones en una página se ejecutan una a la vez. Si cambias a **Revisar cada acción**, o declinas algo en ese sitio, mientras que una acción que no necesitaba revisión todavía está en camino, no se hace y termina como **Revocada**.
  - Siempre revisado: inicio de sesión o salida y registro, contraseñas y códigos de una sola vez, campos de pago, compra y suscripción, eliminación, envío o publicación, cambio de configuración o cuentas, formularios enviados con POST, enlaces cuya dirección se retira, elimina o autoriza, y cualquier cosa Gloamux no puede clasificar. Una contraseña, código o número de tarjeta mecanografiados nunca se guardan en la solicitud o en su informe.
  - Nunca desde páginas de agentes: elegir un archivo para cargar, descargar y abrir otra aplicación.
  - Cada solicitud termina como terminada, rechazada, cancelada, programada, `element_changed` (el objetivo se ha ido o diferente), o `outcome_unknown` cuando la respuesta se perdió después de que algo fue enviado; tal solicitud nunca se envía de nuevo por sí misma, y se le dice al agente que lea la página primero.
- `browser_read` lee una página en partes para guardar tokens: `summary` o `outline` (encabezados y cuentas), `section`, `query` con `context_lines`, `tail_lines`, un `cursor` para continuar, `since` con el `version` de la página sólo para lo que cambió, y `element_query` con `max_elements` para unos pocos elementos.
- Lo que una página hace en un trabajador web, o con una solicitud GET que cambia algo, no se puede ver; los marcos y la sombra DOM no se ofrecen a los agentes; y la clasificación sólo lee lo que dice la página, por lo que el bloque de envío es la salvaguardia para las acciones de rutina.
- Los mensajes de texto de página y de consola han reconocido secretos reemplazados por `[REDACTED]` y se comprueba si hay texto similar a instrucciones, como se indica a continuación. Una imagen va al agente tal como es, con cualquier cosa que la página muestra. Cada dirección abierta por un agente y cada solicitud está en su informe; el texto de la página no se conserva.
- Desactivar **Panel del navegador** o `gloamux agents browser-off`, impide que los agentes lo usen y termina sus solicitudes esperando su revisión.

Un agente puede usar `get_proposal` con `wait_seconds` (0-25) para esperar un cambio en el estado de una solicitud. Cancelar esa consulta termina su espera. La cancelación de una solicitud MCP en curso puede retirar su revisión pendiente o solicitar que cese el trabajo activo. Una operación ya comprometida todavía puede terminar. La lista de herramientas del navegador se actualiza cuando el acceso al panel cambia.

Como máximo 20 comandos esperan la revisión a la vez; a un agente que pide más se le dice que espere. Un comando no revisado en 15 minutos expira y ya no puede ejecutarse.

**Política de aprobación del período de sesiones** junto a cada sesión permitida elige cómo se revisan las solicitudes de esa sesión:

- **Revisar todo** (predeterminado): cada comando, plan, lectura de archivo y cambio de archivo espera su revisión manual.
- **Restringido** (Plus) permite que los agentes ejecuten sólo diagnósticos SSH fijos en esta sesión. Elija en Configuración › Agentes o la Agent Control Center. Cancela las solicitudes pendientes y pone fin a las subvenciones de duración limitada. El trabajo ya enviado a un servidor puede continuar. Los agentes no pueden enviar comandos, planes o operaciones de archivos, iniciar trabajos o leer la salida de terminal. Cambia el modo en la aplicación. La producción todavía requiere confirmación para el diagnóstico automático.
  - `run_diagnostic` toma una sesión y una `diagnostic`. Para Linux, `system` devuelve el sistema operativo, la versión y la arquitectura. `memory` y `disk` (sistema de archivos raíz) informe total, usado y disponible KiB. `service` toma una unidad systemada en `service` y reporta carga, estado activo y subestado. `failed_services`, `processes` y `ports` devuelven hasta 256 nombres de unidades diferentes, nombres de programas sin argumentos ni pares de protocolo/puerto. Las herramientas faltantes o la salida no reconocida pueden hacer que un diagnóstico no esté disponible. No hay retrocesos en la producción en bruto.
- **Solo lectura**: comandos integrados de sólo lectura (`cat`, `date`, `df`, `du`, `free`, `grep`, `groups`, `head`, `hostname`, `id`, `ls`, `lsblk`, `lscpu`, `nproc`, `ps`, `pwd`, `stat`, `systemctl` subcomandos de informes, `tail`, `uname`, `uptime`, `w`, `wc`, `which`, `who`, `whoami` con argumentos simples, además de coincidir con **Reglas**) y `read_file` se ejecutan a la vez sin revisión; todo lo demás y todos los cambios de archivo siguen esperando por usted.
- **Notas de riesgo de inteligencia de Apple** (Plus, `apple-ai`). Todavía se aplican permisos explícitos y reglas de solo lectura elegibles. Otras solicitudes necesitan su aprobación, incluso cuando el modelo las describe como de bajo riesgo. Las peticiones de alto riesgo y sensibles van directamente a usted. Para otras solicitudes pendientes el modelo local puede explicar los efectos probables. Un tiempo muerto, modelo no disponible o explicación faltante nunca concede permiso. Desactivar Apple Intelligence devuelve esta política a Revisar todo.
- **Permitir todo** (Plus): permite ejecutar comandos, planes, lecturas de archivos y ediciones de archivos sin revisión para **15 minutos**, **1 hora**, **4 horas**, **Hasta cerrar la conexión** (sólo en memoria), o **Permanente** (pregunta por confirmación). Los permisos programados y con el alcance de la conexión vuelven automáticamente a **Revisar todo** cuando caducan; las copias de seguridad de archivos se mantienen en **Cambios de archivos**, y el terminal y el Centro de Control muestran una insignia con un botón **Revisar todo** de un clic.
- Las sesiones etiquetadas por defecto **Producción** a **Revisar todo** y requieren una confirmación explícita de alto riesgo antes de cambiar a cualquier modo automático; volver a marcar una sesión como Production revierte las políticas no confirmadas a **Revisar todo**. `gloamux agents status` informa de la política de cada sesión, y `gloamux agents review SESSION` cambia cualquier sesión a **Revisar todo** (las permisos sólo se pueden conceder en Gloamux, nunca desde la línea de comandos).

Con Plus, la revisión también dice **Lo que hace**, en la medida en que Gloamux puede distinguir de programas comunes y sintaxis de la shell: se ejecuta como otro usuario, elimina o sobrescribe datos, escribe archivos, se conecta a otras máquinas, reinicia los servicios, cambia el software o ejecuta varios comandos. La notificación para una solicitud de espera tiene **Rechazar**, que la declina sin abrir Gloamux; dejar que siga adelante todavía sucede en Gloamux, después de leerlo.

**Centro de control de agentes** (Plus; **Agentes** en el interruptor en la parte superior de la ventana, o **Ventana › Centro de control de agentes**, ⌥⌘A, que lo abre en su propia ventana en los diseños Classic y Workbench) es un escritorio de revisión para cada ventana. Mientras se muestra, una nueva solicitud espera en su lista en lugar de cambiar a su terminal, y el árbol de conexión se aparta, ya que la vista lista las sesiones de los agentes en sí; vuelve en las otras vistas. A la izquierda, cada agente con las sesiones que utiliza y lo que hace allí: esperar, correr, terminar, fallar o inactivo; debajo de ellas las sesiones permitidas (ordenadas y agregables en su lugar—haga clic en cualquier fila de sesión para configurar su política de aprobación, permisos de tiempo limitado, conexión o acceso en un popover).

Elija **Todos los agentes** para la cola completa o seleccione un agente para ver sus sesiones. Las sesiones en espera de revisión aparecen primero bajo cada agente, seguidas de sesiones en ejecución. Seleccione una sesión para ver sólo la cola de revisión de ese agente y la línea de tiempo para la sesión. Para comparar varios hosts uno al lado del otro, haga clic derecho en cada sesión y elija **Abrir en una ventana nueva**. Cada ventana tiene su propia línea de tiempo de búsqueda y filtros.

La cola muestra primero la solicitud más antigua e incluye las solicitudes del navegador. Mover con las teclas de flecha, leer el seleccionado, a continuación, pulse ⌘Return para dejarlo ir adelante o ⌘Delete para rechazarlo. **Mostrar pestaña**, o **Mostrar página** para una petición del navegador, va a lo que se trata. **Ventana › Mostrar la siguiente revisión del agente** (⌥⌘J) trae la pestaña de la solicitud de espera más antigua hacia adelante.

**Reglas** (Plus), en la cabecera **Sesiones permitidas**, añade comandos de sólo lectura por etiqueta de entorno (sin etiqueta, Desarrollo, Prueba, Estadificación): tubos de comandos de sólo lectura en `grep`, `head`, `tail`, `wc`, `cut`, `tr`, `sort`, `uniq` o `nl`; registros del sistema (`journalctl`, `dmesg`, sin opciones que rotan, limpian o escriben registros); contenedores (reports `docker` o `podman`, sólo desde el propio motor del servidor); Kubernetes (`kubectl get`, `describe`, `logs`, `top`, y otros informes, sólo desde el nombre de configuración del propio servidor); y sus propios comandos, dados por sus primeras palabras, como `nginx -t`. Las reglas se aplican sólo cuando los comandos de sólo lectura ya se ejecutan por su cuenta, y nunca en Producción.

**Permisos por tiempo limitado** (Plus): el botón del temporizador junto a una sesión conectada permite que un agente, o cualquier agente, ejecute comandos de sólo lectura y archivos de lectura, o comandos que comienzan con palabras que usted da, como `systemctl restart nginx`, sin revisión durante 15 minutos o una hora. El terminal muestra el permiso con el tiempo que queda y un botón **Finalizar**. Cubre las conexiones abiertas cuando se le dio y termina cuando terminan, cuando se termina su tiempo, cuando se termina, o cuando se elimina el acceso a la sesión; se mantiene sólo mientras se ejecuta Gloamux, y las sesiones de producción nunca consiguen una. Los agentes se nombran a sí mismos, por lo que un permiso para un agente mantiene a los agentes separados, pero no prueba quién está pidiendo.

**Salida similar a la instrucción** (Plus): lo que se remonta a un agente de un comando, un paso de plan, un archivo leído o un texto compartido se comprueba para el texto que se lee como instrucciones a un agente de IA, como una inyección rápida colocada en un registro o un archivo. La respuesta del agente entonces lleva una advertencia que nombra las líneas y dice que el texto vino del servidor, no de usted; se eliminan los caracteres invisibles que pueden ocultar el texto; y **Actividad** lo señala. Esto marca; no prueba que nada sea inofensivo.

**Informes** (Plus), en el encabezado **Actividad**, muestra cada conexión de agente, generalmente una conversación, como una ejecución: lo que el agente pidió, en qué sesión y host, quién lo aprobó o lo que lo dejó ejecutar sin revisión, lo que corrió, su estado de salida y salida, y cuánto tiempo tomó. Registrelos por orden, ruta, sesión o salida; copie un informe, o exportelo como Markdown o JSON para un ticket o una auditoría. Gloamux mantiene las últimas 2.000 peticiones en la carpeta de espacio de trabajo, legibles sólo por su cuenta, con hasta 8.000 caracteres de cada salida; el texto de archivo no se mantiene un agente de lectura. Los informes están en inglés y nombre la cuenta macOS que aprobó cada solicitud.

**Cambios de archivo y 3-Tier** (Plus), en **Ajustes › Agentes › Actividad**, **Informes** y la línea de tiempo **Centro de control de agentes**, le permite volver a rodar más allá de las ediciones de agentes de IA y comandos incluso después de que muchos comandos posteriores se ejecutan:

- **Nivel 1 — Fotos exactas de archivos** mantiene copias cifradas para `propose_file_edit` y operaciones de shell compatibles (`>`, `>>`, `tee`, `sed -i`, `cp`, `mv`, `rm` en archivos individuales, `touch`, `truncate`). Gloamux mantiene hasta 500 instantáneas y podas entradas a partir de los 90 días de carga y apéndice. Las copias de seguridad de configuración excluyen las instantáneas. Secretos reconocidos de máscara **Comparar ahora** y **Restaurar** en la vista previa. Restauración utiliza los bytes originales y se detiene si falla la autenticación. **Revertir ejecución** restaura cada archivo distinto en orden inverso.
- **Nivel 2 — Comandos inversos precapturados**: Antes de que se ejecuten comandos reversibles estándar (grabación de `chmod` en modo octal previo, control de `systemctl start/stop/enable/disable` en estado anterior, `mkdir`, `mv`, `ln -s`, `docker`/`podman` iniciar/parar/componer, instalar `apt`/`pip`/`npm`/`brew`), Gloamux guarda el comando inverso exacto junto con la entrada de ejecución y escanea todos los comandos posteriores en la misma sesión para resaltar conflictos superpuestos.
- **Nivel 3 — Planificador de reversión de la inteligencia local de Apple**: Para comandos históricos arbitrarios sin una instantánea exacta o inversa, **Proponer con Apple Intelligence** inspecciona el comando, su salida editada y los comandos subsiguientes localmente en esta Mac para proponer pasos de reversión editables — o honestamente marca la acción como **Irreversible** (como eliminación recursiva sin respaldo, caídas de la base de datos o escrituras HTTP externas) en lugar de inventar comandos inseguros. Los comandos de shell de retroceso nunca se ejecutan automáticamente; siempre revisas y haces clic en **Ejecutar reversión** (`gloamux agents rollback-list`, `rollback-plan ENTRY_ID [--ai]`, `rollback-run RUN_ID [--force]`).

Cuando varias conexiones MCP compartan un nombre de agente y una sesión, seleccione la sesión y utilice **Ejecución MCP** para filtrar la cola de revisión y la línea de tiempo. Una ventana separada mantiene su ejecución seleccionada. Los eventos más antiguos sin una identificación de ejecución aparecen sólo bajo **Todas las ejecuciones**.

**Restauración por lotes** se detiene en el primer conflicto o error. Revise los resultados de cada archivo y utilice **Reintentar pendientes** para saltarse los archivos ya restaurados. **Restaurar de todos modos** anula sólo el conflicto mostrado. En `gloamux agents rollback-run RUN_ID`, compruebe `complete` y el archivo `results`. La matriz `restored` incluye sólo operaciones exitosas. La opción CLI `--force` se aplica a todos los archivos restantes.

**Resultado desconocido** — la conexión puede terminar después de un cambio de archivo o un paso del plan se envió y antes de que el servidor respondió. La solicitud muestra **Resultado desconocido** en lugar de un fallo, y al agente se le dice que compruebe el servidor antes de intentarlo de nuevo. Gloamux no lo envía de nuevo. Mientras que el servidor todavía se puede preguntar, Gloamux mira si su propia carga se trasladó a su lugar e informa de lo que encuentra. Un plan también mantiene su progreso: los pasos antes de que el desconocido se termine, y los que después de que no funcionó.

**Sin confirmar** — la versión anterior de un archivo permanece en **Cambios de archivos** cuando nadie sabe si el cambio del agente fue hecho, o lo que un comando dejó, por ejemplo porque la sesión reconectada o el acceso fue eliminado antes de que el comando terminara. **Restaurar** entonces pregunta antes de que reemplace nada, y nunca elimina un archivo que puede no ser el agente. `gloamux agents changes` lista un cambio con `unconfirmed`.

**Calendario de presentación de informes** — comparar la misma ejecución y `version` al comprobar `gloamux agents runs` contra `gloamux agents report RUN`. El conteo cubre las solicitudes terminadas. `in_flight` cuenta las solicitudes en espera y en ejecución. El tiempo de finalización está vacío hasta que termina la primera solicitud.

Si los registros no pueden ser guardados, la advertencia nombra el archivo y la razón, como un disco completo o un permiso que falta. Arreglar la causa, a continuación, elegir **Reintentar** antes de cerrar Gloamux. Hasta que un salvo tenga éxito, los cambios sólo existen en la memoria. Los equivalentes CLI son `gloamux agents storage` y `gloamux agents storage retry` para los registros de agentes, y `gloamux storage files` y `gloamux storage retry` para cada lista guardada.

Un archivo que no se puede leer nunca se escribe encima. Repáralo y elige **Reintentar**, o abre **Datos guardados** y elige **Apartar**: el archivo dañado permanece en la misma carpeta bajo otro nombre y Gloamux inicia una nueva. Una vez reparado, **Recuperar** añade sus entradas a la lista actual y dice cuántos regresaron, ya estaban allí, o no encajaron. Los trabajos de fondo en ejecución o no verificados y las transferencias sin terminar siempre vuelven. Cuando algo no encajaba, el archivo se queda. Un archivo que no puede ser eliminado, hecho privado o comprobado se enumera con la razón y **Reintentar**. Uno que fue reemplazado o cambiado mientras tanto no se elimina. Los mismos pasos en la línea de comandos son `gloamux storage set-aside FILE --yes` y `gloamux storage bring-back FILE PATH`.

**Producción de trabajo de fondo.** Un agente obtiene la salida de un trabajo sólo mientras que puede utilizar esa sesión y el trabajo es propio o se le entregó. Gloamux comprueba esto de nuevo después de cada espera, por lo que bloquear el espacio de trabajo, revocar el acceso, elegir **Restringido** o retirar una entrega también detiene una respuesta que ya está en camino. La salida que dejas pasar es esa salida exacta para esa conversación con un agente. Otra conversación, o nueva salida del mismo trabajo, se decide de nuevo. Sólo se lee el final de una salida larga. Sus primeras líneas se dejan fuera cuando pueden pertenecer a un secreto que comienza antes. Cuando el servidor no puede enviar toda la respuesta, la razón se muestra con **Reintentar**, y un agente obtiene `output_error` con el último estado conocido en lugar de una salida vacía.

**Actividad** enumera cada solicitud, incluyendo las rechazadas y las realizadas mientras el espacio de trabajo está bloqueado, y cada comando que un agente ejecutaba, con su estado de salida. La misma petición repetida con el mismo resultado, como un agente que comprueba si hay texto compartido, se muestra una vez con un conteo. Cuando la lista está llena, tales cheques van primero, por lo que no pueden expulsar las solicitudes rechazadas. **Revocar todo el acceso** desactiva el acceso del agente, elimina las sesiones permitidas y las acciones Runbook, y detiene los comandos esperando la revisión.

En **Actividad**, selecciona **Borrar** y luego **Borrar historial** para eliminar de forma permanente el historial de todos los agentes de este espacio de trabajo. Elige **Cancelar** para conservarlo.

**MCP o la línea de comandos.** MCP le da a un agente sólo las sesiones permitidas, su revisión, eliminación secreta y la lista de actividades. `gloamux` en la línea de comandos actúa con su acceso completo en su lugar: `gloamux tabs read` devuelve texto terminal tal como es, y tipos `gloamux tabs run` sin revisión (confirmación de órdenes de riesgo en entornos etiquetados todavía se aplica). Un agente que puede ejecutar comandos de shell en este Mac puede utilizar cualquiera de los dos. Para mantener a un agente a las reglas MCP, deniega los comandos `gloamux` en la configuración de permisos del propio agente.

## 16. Actualizaciones

Elija **Gloamux › Acerca de Gloamux** para ver la versión de la copia en ejecución, construir, ruta de instalación y estado de actualización. Si **Buscar actualizaciones** está atenuado, About explica por qué. La versión le permite encender **Buscar actualizaciones automáticamente** en **Ajustes › General**.

Elija **Gloamux › Buscar actualizaciones** para ir directamente a la última versión soportada por su Mac y licencia, incluso si se perdió varias versiones. Elija de nuevo mientras una oferta está abierta para comprobar si hay una versión más reciente. Las descargas y las instalaciones ya en curso continúan.

Con la búsqueda automática activada, Gloamux comprueba si hay actualizaciones al abrirse. Solo muestra un aviso si hay una versión compatible más reciente.

- **Cerrar** o el botón rojo de la ventana ocultan el aviso hasta la próxima vez que abras Gloamux.
- **No volver a mostrar** desactiva la búsqueda automática para todas las versiones. Puedes buscar actualizaciones manualmente o volver a activar la opción en **Ajustes › General**.
- **Actualizar** descarga e instala la nueva versión y reinicia Gloamux. Guarda tu trabajo antes de pulsar el botón.

A partir de la versión 2.1.23, las novedades aparecen en inglés y chino tradicional. Consulta el [historial de versiones](https://gloamux.gloamkit.net/es/releases/).

[Descargar Gloamux para Mac](https://updates.gloamux.gloamkit.net/Gloamux.dmg). Las actualizaciones automáticas y manuales utilizan AWS CloudFront. Si no está disponible, vuelva a intentarlo más tarde. Las transferencias de archivos de FTPS siguen disponibles.

**Gloamux Dev** no tiene alimentación de actualización. Instale la versión como `Gloamux.app` y la construcción de desarrollo como `Gloamux Dev.app` para mantener ambos. Utilizan preferencias separadas y espacios de trabajo predeterminados. Cada aplicación incluye su propia `Contents/Resources/bin/gloamux`. Ejecute `gloamux --version --json` para comprobar qué copia usa su shell.

## 17. Menús

| Menú | Tema | Acceso rápido |
|---|---|---|
| **Gloamux** | **Acerca de Gloamux** | |
| | **Buscar actualizaciones** | |
| | **Ajustes** | ⌘, |
| **Archivo** | **Nueva ventana** | ⌘N |
| | **Nueva conexión** | ⇧⌘N |
| | **Nuevo terminal local** | ⌘T |
| **Editar** | **Buscar** | ⌘F |
| | **Buscar siguiente** | ⌘G |
| | **Buscar anterior** | ⇧⌘G |
| **Visualización** | **Texto más grande** / **Texto más pequeño** / **Tamaño real** | ⌘+ / ⌘− / ⌘0 |
| | **Texto de la app más grande** / **Texto de la app más pequeño** / **Tamaño real del texto de la app** | ⌥⌘+ / ⌥⌘− / ⌥⌘0 |
| | **Dividir en horizontal** | ⌘D |
| | **Dividir en vertical** | ⇧⌘D |
| | **Maximizar panel** / **Restaurar panel** | ⇧⌘↩ |
| | **Escribir en todos los paneles** | ⌥⌘I |
| | **Cerrar vista dividida** | |
| **Terminal** | **paleta de comandos** | ⇧⌘P |
| | **Indicador anterior** / **Siguiente indicador** | ⌘↑ / ⌘↓ |
| | **Seleccionar la salida del último comando** | ⇧⌘A |
| | **Compartir con agentes** | |
| | **Activar la integración con el shell** | |
| | **Iniciar la grabación de texto** / **Detener la grabación de texto** | ⌥⌘R |
| | **Grabar vídeo de la ventana** / **Detener vídeo de la ventana** | ⇧⌘R |
| | **Grabaciones** | |
| | **Iniciar registro de sesión** / **Detener registro de sesión** | ⌥⌘L |
| | **Historial de conexiones** | |
| | **Mostrar registros de sesión** | |
| | **Guardar salida** | ⇧⌘S |
| | **Abrir la salida en un editor de texto** | |
| | **Solo lectura** | |
| | **Pegar desde el historial** | ⇧⌘H |
| | **Modo de copia** | ⇧⌘C |
| | **Mostrar marcas de tiempo** | ⇧⌘E |
| | **Importar esquema de colores** / **Importar conjunto de resaltados** / **Usar los colores predeterminados** | |
| | **Restablecer terminal** / **Borrar historial de desplazamiento** / **Enviar señal** / **Reiniciar sesión** | |
| | **Codificación de texto** | |
| | **Runbooks** | |
| **Ventana** | **Mostrar pestaña siguiente** / **Mostrar pestaña anterior** | ⇧⌘] / ⇧⌘[ |
| | **Mover sesión a la izquierda** / **Mover sesión a la derecha** | |
| | **Renombrar sesión** / **Duplicar sesión** | |
| | **Mover sesión a una ventana nueva** / **Mover ventana a la barra de pestañas** | |
| | **Tab 1** a **Cuadro 8** / **Última pestaña** | ⌘1 a ⌘8 / ⌘9 |
| | **Bloquear espacio de trabajo** | ⌃⌘L |

## 18. Atajos de teclado

| Acceso rápido | Medidas adoptadas |
|---|---|
| ⌘N | Ventana nueva |
| ⇧⌘N | Nueva conexión |
| ⌘T | Nueva terminal local |
| ⌃⌘S | Mostrar u ocultar el árbol de conexión |
| ⌘, | Configuración |
| ⇧⌘P | paleta de comandos |
| ⌘F, ⌘G, ⇧⌘G | Buscar, encontrar siguiente, encontrar anterior, en el terminal o la página del panel del navegador que tiene el teclado |
| ⌘D, ⇧⌘D | Dividir lado a lado, dividir superior e inferior |
| ⇧⌘↩ | Maximizar o restaurar el panel |
| ⌥⌘I | Escriba en todos los paneles |
| ⌘1 a ⌘8, ⌘9 | Seleccione una pestaña, la última pestaña |
| ⇧⌘], ⇧⌘[ | Siguiente pestaña, pestaña anterior |
| ⌘↑, ⌘↓ | Indicador anterior o siguiente (integración de shell); en la barra lateral de archivos, ⌘↑ sube a una carpeta |
| ⇧⌘A | Seleccione la salida del último comando |
| ⌥⌘R | Iniciar o detener una grabación de texto de terminal |
| ⇧⌘R | Iniciar o detener el vídeo de la ventana |
| ⌥⌘L | Iniciar o detener el registro de sesiones |
| ⇧⌘S | Guardar salida |
| ⇧⌘H | Pegar de la historia |
| ⇧⌘C | Modo de copia |
| ⇧⌘E | Mostrar marcas de tiempo |
| Elegido en la configuración | Mostrar u ocultar la ventana desplegable de cualquier aplicación |
| ⌘+, ⌘−, ⌘0 | Tamaño de texto de sesión, o el zoom de la página del panel del navegador que tiene el teclado |
| ⌥⌘+, ⌥⌘−, ⌥⌘0 | Tamaño del texto de la aplicación |
| ⌃⌘L | Bloquear el espacio de trabajo |
| ⌘-click | Abrir un enlace en el terminal |
| Opción-draga | Seleccionar texto mientras un programa utiliza el ratón |
| Control-click | Mostrar el menú de terminal cuando se pega con el botón derecho del ratón |
| Espacio | Vista rápida en la transferencia de archivos; reproducir o pausar en grabaciones |

## 19. Ajustes

Abrir configuración con **Gloamux › Ajustes** (⌘,). Se abre en el último panel que utilizó, y la ventana mantiene un tamaño: paneles más largos se desplazan. El texto de la aplicación más grande hace que la ventana sea más grande. Los cambios se aplican inmediatamente. Cada configuración tiene un botón **!** con más detalle. La mayoría de las configuraciones también se pueden leer y cambiar con `gloamux settings`; el nombre está entre paréntesis.

### General

Los ajustes se agrupan bajo **Aplicación**, **Espacio de trabajo**, **Acceso rápido**, **Navegador**, **Vídeo de la ventana** y **Copia de seguridad**.

| Ajuste | Lo que hace |
|---|---|
| **Idioma** (`language`) | El lenguaje de interfaz, o el Mac. |
| **Volver a abrir las pestañas al iniciar** (`workspace.reopen-tabs`) | Abre las sesiones y los terminales locales que estaban abiertos cuando Gloamux dejó de funcionar. Cada uno se conecta por su cuenta. |
| **Bloquear el espacio de trabajo** (`workspace.lock-after-minutes`) | Bloquea el espacio de trabajo después de tanto tiempo sin usar, o **Nunca**. |
| **Mostrar en la barra de menús** (`menu-bar-extra`) | El icono de la barra de menú con conexión rápida, sesiones recientes y túneles. |
| **Ventana desplegable** (`dropdown-hotkey`) | Una clave (⌃\`, ⌥\`, ⌥Space, o F12) que muestra una ventana Gloamux en la parte superior de la pantalla desde cualquier aplicación, y la oculta de nuevo. Sus pestañas permanecen abiertas mientras se oculta. Una advertencia muestra cuando otra aplicación ya usa la clave. `gloamux layout dropdown` hace lo mismo. |
| **Buscar actualizaciones automáticamente** (`updates.check-automatically`) | Busca actualizaciones al abrir Gloamux. La descarga e instalación solo comienzan cuando pulsas **Actualizar**. |
| **Todos los ajustes** · **Exportar** / **Importar** | Guarda o restaura todo en un archivo. Véase [Copia de seguridad](#todos-los-ajustes-en-un-archivo). |

#### Configuración del navegador

Estos se aplican al [panel del navegador](#panel-del-navegador). **Ajustes del navegador** en el menú **Más** del panel los abre.

| Ajuste | Lo que hace |
|---|---|
| **Buscar con** (`web.search-engine`) | Con qué campo de dirección se busca cuando el texto no es una dirección: **Google** (`google`, el predeterminado), **DuckDuckGo** (`duckduckgo`) o **Bing** (`bing`). |
| **Guardar descargas en** (`web.download-folder`) | La carpeta para descargas. **Descargas** por defecto (un valor vacío). |
| **Guardar historial** (`web.history`) | Añade las páginas que abres a **Historial de navegación**. Activado por defecto. Desactivarlo mantiene las páginas ya listadas; eliminarlas con **Borrar datos de navegación**. |
| **Mantener sesiones al salir** (`web.keep-sign-ins`) | Mantiene las cookies, los inicios de sesión y las cachés del panel cuando se cierra Gloamux, en los datos del sitio web que solo utiliza Gloamux, aparte de Safari. Deshabilitado por defecto: duran hasta que Gloamux sale. Desactivarlo elimina los datos guardados y abre las páginas de nuevo. |
| **Inspector web** (`web.inspector`) | Añade **Inspeccione elementos** al menú de acceso directo de una página, para ver su HTML, peticiones de red y consola. Desactivado por defecto. |

#### Configuración de vídeo de la ventana

Estos se aplican a la siguiente [vídeo de la ventana](#vídeo-de-la-ventana). Los videos nunca incluyen sonido.

| Ajuste | Lo que hace |
|---|---|
| **Formato** (`video.format`) | **MP4** (`mp4`, por defecto) o **MOV** (`mov`). Ambos tienen vídeo H.264. |
| **Calidad** (`video.quality`) | **Estándar** (`standard`) registra la ventana a su tamaño en puntos, para archivos pequeños. **Alta** (`high`, el valor predeterminado) registra cada píxel de una pantalla de Retina. **Máxima** (`best`) también duplica la tasa de bits, por lo que el texto se mantiene nítido mientras se desplaza. |
| **Fotogramas por segundo** (`video.frame-rate`) | `30` (el valor predeterminado) o `60` por segundo. 60 hace que los archivos sean el doble de grandes. |
| **Mostrar el puntero** (`video.show-pointer`) | Muestra el puntero del ratón cuando está sobre la ventana. Activado por defecto. |
| **Guardar vídeos en** (`video.folder`) | La carpeta para vídeos nuevos. **Descargas** por defecto (un valor vacío). |

### Terminal

Los ajustes se agrupan bajo **Pestañas nuevas**, **Integración con el shell**, **Conexiones SSH**, **Pantalla y entrada** y **Registros e historial**, y los rollos del panel.

| Ajuste | Lo que hace |
|---|---|
| **Las pestañas nuevas abren** (`terminal.new-tab`) | Lo que los botones **+** abren: **Predeterminado (127.0.0.1)**, un terminal en este Mac (`local`); el **Formulario de nueva conexión** (`form`); o una sesión guardada, que se conecta a la vez. El CLI toma la identificación de la sesión o un nombre que sólo una sesión tiene. |
| **Integración con el shell local** (`shell-integration.local`) | zsh informa indica, comandos, estado de salida y carpetas. |
| **Integración con el shell por SSH** (`shell-integration.ssh`) | Escriba un gancho de una línea en bash o zsh después de que se abra un terminal SSH. |
| **Avisar tras comandos largos** (`notify-after-seconds`) | Notifica cuando un comando que se ejecuta este largo termina en una pestaña que no está mirando, o **Desactivado**. |
| **Comprobar conexiones SSH inactivas** (`ssh.keepalive-seconds`) | Después de este tiempo sin salida, pide al servidor una respuesta, por lo que los routers mantienen la conexión abierta y uno muerto se nota. |
| **Tipo de terminal** (`terminal.type`) | Lo que se dice a los servidores SSH y Telnet es esta terminal. Por defecto a `xterm-256color`, que casi todos los servidores ya tienen, así que nada necesita ser instalado. También `xterm`, `screen-256color` y `tmux-256color`. **Compatibilidad con equipos antiguos** contiene Linux Console (`linux`), `vt220` y `vt100`. |
| **Reconectar automáticamente** (`ssh.reconnect`) | Reconecta conexiones caídas, guardadas o no, después de 1, 5, 10, 15 y 30 segundos. |
| **Historial de desplazamiento** (`terminal.scrollback`) | Líneas mantenidas sobre la pantalla en cada terminal. |
| **Campana** (`terminal.bell`) | **Destello**, **Sonido**, o **Desactivado**. |
| **Hacer rebotar el icono del Dock con la campana** (`terminal.bell-bounces-dock`) | Mientras que Gloamux está en el fondo. Activado por defecto. |
| **Caracteres de ancho ambiguo son anchos** (`terminal.ambiguous-wide`) | Griego, cirílico, dibujo de cajas y símbolos como 1 toman dos celdas, como muchos servidores chinos, japoneses y coreanos esperan. Se aplica a nuevas terminales. |
| **Mostrar imágenes en línea** (`terminal.inline-images`) | Sixel, iTerm2 e imágenes en línea de gatito. Cuando está apagado, los programas que preguntan si el trabajo de los gráficos gatitos no obtienen respuesta. Activado por defecto. Se aplica a nuevas terminales. |
| **Transferencia de archivos ZMODEM** (`terminal.zmodem`) | Detecta `sz` y `rz` por defecto. Aprobar cada lote entrante de hasta 32 archivos, 256 MiB por archivo y 512 MiB total. |
| **Guardar los archivos recibidos en** (`terminal.zmodem-folder`) | Dónde van los archivos de `sz`. Descargas a menos que se establezca. |
| **Caracteres de palabra** (`terminal.word-characters`) | Caracteres que hacen doble clic se mantienen dentro de una palabra, además de letras y dígitos. Predeterminado `/-+\~_.`. |
| **Copiar al seleccionar** (`terminal.copy-on-select`) | Copia el texto tan pronto como lo seleccione. |
| **Clic central pega** (`terminal.middle-click-paste`) | Activado por defecto. |
| **Clic para mover el cursor en un comando** (`terminal.command-cursor`) | Un clic en el comando en un shell prompt mueve el cursor allí, y ↑ y ↓ se mueven entre sus líneas. Activado por defecto. |
| **Quitar espacios al pegar** (`terminal.paste-trims`) | Elimina espacios y saltos de línea alrededor del texto pegado. |
| **Pegar en una sola línea** (`terminal.paste-joins-lines`) | Une líneas pegadas con espacios. |
| **Confirmar pegado de varias líneas** (`terminal.confirm-multiline-paste`) | Muestra texto pegado con saltos de línea antes de enviarlo. |
| **Enviar el ratón a los programas** (`terminal.mouse-reporting`) | vim, tmux, y htop obtener clics, arrastra, y la rueda. |
| **Confirmar antes de cerrar** (`terminal.confirm-close`) | Pregunta antes de cerrar una pestaña conectada, o una terminal local que ejecuta un comando. |
| **Clic derecho pega** (`terminal.right-click-paste`) | Como en Putty. Control-click todavía muestra el menú. |
| **Usar Opción como Meta** (`terminal.option-as-meta`) | Opción y una clave enviar Escape y la clave, para el movimiento de la palabra en conchas y Emacs. |
| **Permitir que los programas copien al portapapeles** (`terminal.allow-clipboard-writes`) | Permite que OSC 52 portapapeles escriba. Los programas nunca pueden leer el portapapeles. |
| **Registrar todas las sesiones** (`terminal.log-every-session`) | Registra cada terminal desde cuando se abre hasta que se cierra. |
| **Formato del registro** (`terminal.log-format`) | **Texto sin formato**, o **Con secuencias de escape** para mantener los colores. |
| **Registros de sesión** · **Mostrar en el Finder** | Abre la carpeta de registro. |
| **Guardar el historial de conexiones** (`history.enabled`) | Guarda un registro para cada conexión. Activado por defecto. |
| **Registrar comandos** (`history.commands`) | Añade los comandos y su salida capturada al registro de conexión. Activado por defecto. |

Con el tipo de terminal predeterminado, los tonos ANSI básicos usan una paleta silenciada. El tema seleccionado todavía establece la apariencia del espacio de trabajo, el fondo de la terminal y el color predeterminado del texto. Un esquema de color de sesión tiene prioridad sobre la paleta silenciada.

### Texto

| Ajuste | Lo que hace |
|---|---|
| **Tamaño de letra de la aplicación** (`app.font-size`) | Listas, formularios, barras de herramientas y ajustes, de 8 a 28 pt. |
| **Fuente** (`terminal.font`) | La fuente de la sesión, o **Monoespaciada del sistema**. |
| **Tamaño de letra de la sesión** (`terminal.font-size`) | El tamaño del texto terminal. |
| **Cursor** (`terminal.cursor`) | **Bloque**, **Subrayado**, o **Barra**. |
| **Cursor parpadeante** (`terminal.cursor-blinks`) | Programas como vim todavía pueden cambiarlo mientras se ejecutan. |
| **Opacidad del fondo** (`terminal.opacity`) | Por debajo del 100%, lo que está detrás de la ventana se muestra a través, borrosa. |
| **Ligaduras de la fuente** (`terminal.ligatures`) | Une pares de caracteres como `->` y `!=` en fuentes que tienen ligaduras. Deshabilitado por defecto, por lo que cada carácter mantiene su celda. |
| **Interlineado** (`terminal.line-spacing`) / **Espaciado entre caracteres** (`terminal.character-spacing`) | De 0.8 a 2.0 veces el espacio propio de la fuente. |
| **Contraste mínimo** (`terminal.minimum-contrast`) | De 1 (off) a 7. Texto cuyo color está demasiado cerca de su fondo es aligerado u oscurecido hasta que alcanza esta relación de contraste WCAG. |

### Activadores

**Disparadores de salida**: **Añadir disparador**, **Editar** o **Quitar disparador**. Véase [Disparadores de salida](#acciones-según-la-salida).

### Seguridad

| Ajuste | Lo que hace |
|---|---|
| **Confirmar comandos de riesgo en** (`safety.confirm-environments`) | Los ambientes donde los comandos riesgosos esperan la confirmación. |
| **Patrones** (`safety.risky-patterns`) | Una expresión regular por línea, ignorando el caso. **Restaurar valores predeterminados** los reinicia. |
| **Mostrar accesibilidad de hosts** (`reachability`) | Los puntos de alcance en el árbol de sesiones. |
| **Historial de claves de host** · **Mostrar** | Cada decisión clave del anfitrión. |

### Agentes

El panel tiene tres partes:

- **Acceso**: **Permitir agentes de IA**, **Comando MCP** con **Copiar**, **Panel del navegador** (Plus; permite a los agentes utilizar el panel del navegador), **Acciones en sus propias páginas** (Plus), **Centro de control de agentes** con **Abrir** (Plus), **Salida de terminal** y **Revocar todo el acceso**.
- **Sesiones permitidas**: la lista con **Reglas** (Plus), **Añadir**, **Comandos de solo lectura**, el botón del temporizador para un permiso de tiempo limitado (Plus), y **Quitar**.
- **Actividad**: la lista con **Retorno**, **Informes**, y **Cambios en el archivo** (Plus), y **Borrar**.

Véase [Agentes de inteligencia artificial](#15-agentes-de-ia-mcp).

### Solo desde la línea de comandos

| Nombre | Lo que hace |
|---|---|
| `spotlight` | Listas de sesiones guardadas en Spotlight. |
| `desktop.share-clipboard` | El portapapeles que comparten por defecto para escritorios remotos que no establecen su propio. |

## 20. Referencia de la línea de comandos

Mientras la aplicación está abierta, el propietario de Mac aprueba cada operación CLI durante cinco minutos, visorizado al espacio de trabajo y el proceso que lanzó el CLI. Por ejemplo, aprobar `tabs read` permite leer pestañas en este espacio de trabajo. El envío de información requiere una aprobación separada. Elija **Ventana → Revocar el acceso a CLI** o bloquee el espacio de trabajo para finalizar el acceso de inmediato. MCP utiliza las reglas de revisión del agente. Compruebe el ID de conexión al lado del nombre al conceder acceso temporal a un agente. La reconexión requiere una nueva subvención.

`Gloamux.app` incluye el comando `gloamux`, y `gloam` como un nombre corto para él. Añádalo a tu camino:

```sh
export PATH="/Applications/Gloamux.app/Contents/Resources/bin:$PATH"
```

Los comandos del espacio de trabajo toman `--workspace PATH` para utilizar un espacio de trabajo Gloamux separado. Los comandos de utilidad como `--version` y `completion` no utilizan un espacio de trabajo. Los comandos de gestión imprimen JSON. Los códigos de salida son 0 para el éxito, 1 para una operación fallida, 2 para el uso inválido y 130 cuando Ctrl-C detiene un comando. Ejecute `gloamux COMMAND --help` para más detalles.

Mientras Gloamux está abierto, los comandos de espacio de trabajo se ejecutan en la aplicación. Un comando que espera por Touch ID o una búsqueda de host no contiene otros comandos. Si Gloamux no selecciona un comando en 20 segundos, el comando se retira y no se ejecuta, por lo que es seguro volver a intentarlo. Si Gloamux lo recogió pero no ha respondido después de 5 minutos, o se retira mientras se ejecuta, el comando lo dice y no se vuelve a juzgar; compruebe si entró en vigor primero. Una configuración que espera a Touch ID no se guarda si la sesión cambió durante la espera; ejecute el comando de nuevo.

Utilice `gloamux history status` para comprobar si el registro es legible y si Gloamux ha reportado un problema de almacenamiento. Para exportar sesiones coincidentes, utilice `gloamux history export results.json "deploy"`. El CSV contiene resúmenes. El JSON incluye todos los eventos y la salida guardada de los comandos de cada sesión coincidente. `gloamux history log ID PATH` guarda una sesión con su salida en un archivo de texto. Mantenga los archivos exportados en privado.

En la versión gratuita y en Plus, añada `--search-output` a `history list` o `history export` para incluir respuestas de comandos en una búsqueda de texto. Por ejemplo, `gloamux history list 20 "permission denied" --search-output` devuelve resúmenes sin imprimir las respuestas. En Plus, use `--semantic` para buscar por significado. Elija un modo de búsqueda por comando.

Con Plus, seleccione **Comparar resultados** en el registro de sesiones y elija dos comandos con salida guardada. En la CLI, consulte el `commandID` de cada uno con `gloamux history show RECORD_ID` y ejecute `gloamux history compare OLD_ID NEW_ID [--ignore-time] [--ignore-uuid]`. Las opciones permiten ignorar las marcas de tiempo y los UUID, respectivamente. La comparación usa la salida guardada sin volver a ejecutar los comandos.

| Comando | Operaciones |
|---|---|
| `gloamux feedback` | Enviar comentarios generales o un informe de problema. `--rating 1..5`, `--message TEXT` o `--message-stdin`, `--category feedback\|bug\|feature\|other`, `--area AREA`, `--steps TEXT`, opcional `--email ADDRESS`, `--dry-run`. |
| `gloamux ssh SESSION` | Abre el shell de una sesión SSH guardada en este terminal y sale con el estado del shell remoto. Opciones: `--password-stdin`, `--vault-password-stdin`, `--host-key FINGERPRINT`, `--interactive`. |
| `gloamux files OP --session S` | `ls`, `pwd`, `stat`, `get`, `put`, `mkdir`, `mv`, `rm`, `rmdir`, `chmod`. Opciones: `--protocol sftp\|scp\|ftp\|ftps`, `--recursive`, `--overwrite`, `--resume`, `--allow-plain-ftp`, `--json`, y las opciones de inicio de sesión de `ssh`. Ctrl-C elimina el archivo parcial. |
| `gloamux sftp SESSION` | Inicia sesión una vez y lee los comandos `sftp` (`ls`, `cd`, `get`, `put`, `mkdir`, `rename`, `rm`, `chmod` y más) desde el terminal o entrada estándar. También toma opciones `sftp` con un host, o un comando entero pegado con `--command FILE\|-`. Opciones: `--password-stdin` (la contraseña o la clave de sesión), `--vault-password-stdin`, `--host-key FINGERPRINT`, `--overwrite`. |
| `gloamux history` | `status`, `list [COUNT [SEARCH]] [--search-output]`, `show ID`, `log ID PATH`, `export PATH.csv\|PATH.json [SEARCH] [--search-output]`, `remove`, `clear`. |
| `gloamux sessions` | `list`, `show`, `mkdir`, `add`, `edit`, `options` (`confirm` por defecto. Para las sesiones guardadas de SSH, FTP y FTPS, `verify-owner=on` requiere verificación macOS, incluso con una bóveda desbloqueada. Cambiar cualquiera de las opciones requiere Touch ID o la contraseña de Mac en Gloamux. Con `agent=on`, SSH intenta tanto el archivo de claves como el agente SSH.), `add-other`, `edit-other`, `serial-ports`, `rename`, `move`, `remove`, `env`, `auth`, `cert` (una huella digital de certificado de FTPS, o `-` para olvidarlo), `from-sftp`, `import`, `export`. |
| `gloamux hosts` | `list`, `history`, `clear-history`, `trust`, `replace`, `remove`, `export` (como `known_hosts`), `discover bonjour\|tailscale\|aws`. |
| `gloamux web` | La [panel del navegador](#panel-del-navegador): `show [URL]`, `hide`, `list`, `open URL` (una nueva página), `private [URL]` (una página privada), `select PAGE`, `close PAGE`, `status PAGE`, `go PAGE URL`, `back PAGE`, `forward PAGE`, `reload PAGE`, `stop PAGE`, `zoom PAGE PERCENT` (50 a 300), `external PAGE`, `find PAGE [TEXT [next\|previous]]` (ningún TEXTO cierra la barra de búsqueda), `print PAGE` (el panel de impresión), `pdf PAGE PATH`, `screenshot PAGE PATH [visible\|whole]`, `device PAGE fit\|phone\|small-phone\|tablet\|laptop\|rotate\|WIDTHxHEIGHT`, `appearance PAGE auto\|light\|dark`, `trust PAGE SHA256`, `refuse PAGE`, `history [TEXT]`, `remove-history ID`, `clear-history [hour\|today\|all]`, `bookmarks [TEXT]`, `bookmark PAGE`, `unbookmark ID`, `downloads`, `cancel-download ID`, `clear-downloads [hour\|today\|all]` y `clear-data [hour\|today\|all]`. PÁGINA es `current` o un ID de página de `list`. Necesita la aplicación en ejecución. |
| `gloamux servers` | El panel del navegador [servidores](#servidores): `list [FOLDER]` (los guardados en Gloamux y el proyecto, de FOLDER o la carpeta del terminal local seleccionado de la aplicación), `add NAME FOLDER PORT COMMAND [--path PATH]`, `add-remote NAME SESSION PORT [--path PATH]`, `edit SERVER name\|port\|path\|folder\|command\|connection VALUE` (`path -` elimina la ruta), y `remove SERVER`. Con la aplicación en ejecución: `start SERVER [FOLDER]` (espera hasta un minuto para el puerto, luego abre la página), `stop SERVER`, `open SERVER` y `output SERVER [LINES]` (las últimas líneas de su terminal, 100 por defecto). Los servidores de un proyecto se cambian en su `.claude/launch.json`. |
| `gloamux tabs` | `list`, `show`, `open`, `open-window`, `connect`, `local`, `select`, `rename`, `duplicate`, `close`, `disconnect`, `reconnect`, `restart`, `reset`, `clear-scrollback`, `signal` (`INT`, `TERM`, `HUP`, `QUIT`, `KILL`, `BREAK`), `split`, `unsplit`, `workspace` (`status`, `rename NAME`, `session-bar on\|off`, `readonly on\|off`, `ungroup`, `close`), `broadcast`, `multiexec`, `window`, `attach`, `read`, `send`, `run`, `paste-history`, `readonly`, `session-bar`, `timestamps`, `copy-mode`, `zmodem TAB_ID` (`status`, `receive` para un lote `sz` pendiente con aprobación del propietario cada vez, `send PATH...` para responder `rz`, `cancel`), `log`, `record`, `encoding`, `integration`, `view`, `colors`, `highlights` (`-` para cualquiera de los dos restaura los colores predeterminados). `connect USER@HOST[:PORT]` también toma `key=PATH`, `agent=on` (uno o ambos) y los ajustes de `sessions options` excepto `confirm` y `verify-owner`, `run TAB ''` envía únicamente la tecla Retorno. `show` incluye lo que el menú Terminal muestra verificado: tiempos, modo de copia, sesión, color, espacio de trabajo y relieve. Necesita la aplicación en ejecución. |
| `gloamux forwards` | `list`, `add`, `remove` (reglas guardadas); `live-list`, `start`, `stop` (correr hacia adelante). Tipos: `local`, `remote`, `dynamic`. |
| `gloamux commands` | `list`, `add`, `edit`, `remove`, `send`, `run` (ordenes rápidos). |
| `gloamux triggers` | `list`, `add`, `edit`, `enable`, `disable`, `remove`. Acciones: `notify`, `sound`, `mark`. |
| `gloamux runbooks` | `list`, `show`, `create`, `import`, `delete`, `run`. Plus añade `unshare`. |
| `gloamux recordings` | `list`, `export` (como `.cast`), `remove`. |
| `gloamux videos` | `start [--window N] [--yes]`, `stop [--window N]`, `status`, `list`, `export FILE PATH`, `remove FILE`, `forget FILE`, `clear`. Los números de ventana son los de `gloamux tabs list`. `start`, `stop` y `status` necesitan la aplicación en ejecución y el permiso de grabación de pantalla; el primer `start` necesita `--yes`. Los vídeos se guardan en Descargas o `video.folder`; `list` da la ruta de cada uno y `exists`, falso para un archivo movido o eliminado fuera de Gloamux. `remove` mueve el archivo a la Papelera; `forget` y `clear` sólo cambian la lista. |
| `gloamux appearance` | `list`, `get`, `set THEME_ID`. |
| `gloamux settings` | `list`, `get`, `set`, `reset`. Los nombres están en la [referencia de configuración](#19-ajustes). |
| `gloamux layout` | `get`, `set default\|classic\|workbench`, `dropdown` (muestra u oculta la ventana desplegable). |
| `gloamux config` | `export PATH`, `import PATH` (basta Gloamux primero). Con Plus abierto, `sync-status`, `sync-now`. |
| `gloamux mcp` | Sirve sesiones permitidas a un agente de IA sobre MCP. |
| `gloamux agents` | `status` (con la configuración de salida de sólo lectura y terminal de cada sesión), `manual-output [SESSION]` (el terminal de una sesión, o cada uno, se comparte sólo a mano; se permite más en Gloamux), `history`, `clear-history`, `review SESSION` (cada comando espera para revisión de nuevo; dejar que se ejecuten comandos de sólo lectura se establece en Gloamux), `revoke`, `off`. Con Plus: `changes` (los agentes de archivos cambiaron, primero los más nuevos), `diff ID`, `restore ID` (devuelve el archivo, o elimina un archivo creado por el agente, en una pestaña conectada; un archivo que cambió de nuevo desde que necesita `--force`), `clear-changes`, `runs [TEXT]` (cada conexión de agente, primero los más recientes, o los que mencionan TEXTO), `report RUN [PATH]` (como JSON, o escrito a PATH como Markdown, o JSON para una ruta `.json`), `clear-reports`, `grants` (permisos de tiempo limitado en vigor; se dan en Gloamux), `end-grant [ID]` (uno o todos), `rules` (configurado en Gloamux), `browser-off` (los agentes ya no pueden usar el panel del navegador; `status` muestra si pueden, lo que está permitido en Gloamux), `browser-review` (acciones en las propias páginas de los agentes esperan a revisión de nuevo). |
| `gloamux vault` | `status`, `lock`. |
| `gloamux signins` | `list`, `remove` (después de Touch ID o la contraseña de Mac; las contraseñas nunca se imprimen). |
| `gloamux workspace` | `lock`. |
| `gloamux xserver` | `status`, `start` (XQuartz). |
| `gloamux completion` | `zsh`, `bash`. |
| `gloamux benchmark` | Mide el rendimiento terminal, el redibujo y el tiempo de eco. |
| `gloamux --version [--json]` | Imprime la versión de la aplicación. Añadir `--json` para la configuración de construcción, ruta de instalación y actualización. |
| `gloamux --self-test` | Revisa los nueve contratos de características incluidos. |

Ejemplos:

```sh
gloamux sessions add "Work server" ssh server.example.com deploy
gloamux sessions options "Work server" jump=Bastion x11=on
gloamux sessions options "Work server" jump=Bastion,Inner   # through Bastion, then Inner
gloamux sessions options "Old switch" algorithms=compatible
gloamux ssh "Work server"
gloamux files get --session "Work server" /var/log/app.log ./app.log
gloamux files put --session "Work server" ./build.tar.gz /srv/releases/ --overwrite
gloamux tabs list
gloamux tabs run TAB_ID "uptime"
gloamux tabs connect deploy@server.example.com key=~/.ssh/id_ed25519 jump=Bastion
gloamux forwards start TAB_ID local 8080 localhost 80
gloamux hosts discover bonjour
gloamux settings set terminal.font-size 14
```

Para completar el shell, ejecute `source <(gloamux completion zsh)` en zsh (después de `autoload -Uz compinit && compinit`), o guarde `gloamux completion bash` en un archivo y `source` en bash.

### Comentarios

`gloamux feedback` se envía directamente sobre HTTPS sin abrir un espacio de trabajo o la aplicación. La retroalimentación general acepta una calificación de 1 a 5, texto, o ambos. Un informe de fallo requiere una descripción de problema y `--area connection|terminal|file_transfer|remote_desktop|other`; `--steps` añade pasos de reproducción opcional. Las categorías `feature` y `other` más antiguas requieren texto. Los resultados son JSON con la identificación del informe. El fallo en la notificación no invalida un informe ya guardado.

```sh
gloamux feedback --rating 5 --dry-run
gloamux feedback --message 'A useful feature' --dry-run
gloamux feedback --category bug --area terminal --message 'Describe the problem' --steps 'Describe how to reproduce it' --dry-run
```

`--dry-run` imprime la carga útil exacta y no envía nada. Retíralo sólo cuando esté listo para enviar. `--message-stdin` lee un mensaje UTF-8 limitado en lugar de poner su texto en argumentos de shell. El correo electrónico de contacto es opcional. El comando envía contenido suministrado, calificación, área de problema, fuente (`cli`) y la versión de la aplicación al servicio de retroalimentación. No adjunta salida de terminal, hosts, credenciales o registros. No hay reintento automático; un resultado incierto podría haber sido ya salvado.

## 21. Ayuda, comentarios y solución de problemas

### Ayuda y comentarios

**Ayuda › Ayuda de Gloamux** (⌘?) y la opción equivalente de la paleta de comandos abren la guía sin conexión en el navegador, en el idioma de la aplicación. Cambia de idioma al principio de la página o busca con ⌘F.

**Help › Enviar comentarios** abre una pequeña ventana: elige de una a cinco estrellas, añade un comentario si quieres, y pulsa **Enviar**. **Help › Informar de un problema** abre otra: elige el tipo de problema (conexión, terminal, transferencia de archivos, escritorio remoto, o algo más), describe lo que pasó, y opcionalmente añade los pasos para reproducirlo y una dirección de correo electrónico para una respuesta. La paleta de comandos tiene ambas. Después de enviar, la ventana le agradece la retroalimentación. Si el servicio no puede ser alcanzado, nada se pierde: la ventana guarda lo que escribió, dice si se envió algo, y ofrece **Enviar por correo**, que abre un mensaje prellenado a support@gloamkit.net en su aplicación de correo.

Gloamux pregunta como máximo dos veces, con 60 días de diferencia, si desea enviar comentarios: sólo después de 14 días y siete días de uso, en el lanzamiento, mientras que Gloamux está delante y nada está conectado. **No volver a preguntar** o el envío de un informe lo detiene. El recordatorio se mantiene en este Mac y no envía nada por sí mismo.

Ni las ventanas ni `gloamux feedback` (ver [Comentarios](#comentarios)) adjuntan salida de terminal, hosts, archivos o registros. Los informes útiles incluyen la versión macOS, el modelo Mac, el tipo de conexión, el software del servidor si lo sabes, y una captura de pantalla o grabación corta para problemas de interfaz. Deja fuera los nombres de host, nombres de usuario y claves que no quieres compartir.

### Solución de problemas

- **macOS dice "Gloamux" no abierto.** Aprobar una vez en **System Settings › Privacy & Security**, como en [Instalar y primer lanzamiento](#instalación-y-primer-inicio).
- **La llave de un servidor cambió.** Gloamux bloquea la conexión. Consulte con el administrador del servidor antes de aceptar la nueva clave; véase [Claves de host](#claves-de-host).
- **Un servidor o dispositivo de red más antiguo se niega a conectarse.** Conjunto **Algoritmos SSH** a **Compatibles** en **Propiedades de la sesión**.
- Los agentes **Un comando dice “Open Gloamux primero”, o un agente dice que Gloamux no está abierto.** `gloamux tabs`, `gloamux web` y AI actúan en la aplicación en ejecución: abrir Gloamux y desbloquear el espacio de trabajo si está bloqueado.
- **Un agente de IA no puede ver una sesión.** Enciende **Ajustes › Agentes › Permitir agentes de IA** y añade la sesión bajo **Ajustes › Agentes › Sesiones permitidas**. Un comando que esperó más de 15 minutos para la revisión ha expirado; pídale al agente que lo envíe de nuevo.
- **Algo más.** Elige **Help › Informar de un problema**.

## Referencia rápida de la versión de desarrollo

- Compare el mismo comando entre hosts con `gloamux agents compare --differences`. Comprobar las escrituras superpuestas potenciales con `gloamux agents conflicts`.
- Encontrar un trabajo con `gloamux jobs list` y consultar el servidor con `gloamux jobs check JOB`. Los trabajos pueden continuar después de desconectarse. Verifique los efectos antes de volver a intentar un trabajo `unverified`.
- Después de reiniciar, utilice `gloamux transfers unfinished`, luego `gloamux transfers check ID`. Verifique la fuente, destino y copia temporal antes de ejecutar `gloamux transfers resume ID`. En la aplicación en ejecución, `gloamux transfers list` muestra las filas `recovery` y `final-name`, `retry ID [--start-over]` intenta una de nuevo, y `remove ID` elimina una final y borra su copia.
- Lista de diseños guardados con `gloamux arrangements list`. Generar un informe enmascarado con `gloamux hosts diagnose SESSION --report` y revisarlo antes de compartir. Con un proxy o un servidor de salto, el diagnóstico lo nombra y dice si el problema está allí o en el servidor detrás de él.
- Previsualización de la limpieza con `gloamux storage preview all`. Limpiar los registros de trabajo locales deja archivos de trabajo remotos en su lugar.
- `gloamux storage clean KIND --yes` lista lo que fue eliminado, lo que se quedó porque estaba en uso o había cambiado, y lo que no se pudo eliminar con la razón. `gloamux storage list` muestra la última limpieza automática. Gloamux repite una limpieza automática fallida después de 10 minutos y una vez más una hora después, luego espera la siguiente ronda, seis horas encendidas, o tu **Reintentar**.

### Consultar el plan y los precios de lanzamiento

Free funciona fuera de línea sin iniciar sesión. En Configuración → Cuenta, inicie una prueba Plus de 30 días sin una cuenta o tarjeta. Usted puede solicitar un reembolso completo dentro de los 14 días naturales de su primera compra Plus. La ventana de reembolso comienza en la fecha de compra, independientemente de la prueba. Cuando termine la prueba, podrá exportar sus datos. Plus es de US$49 una vez para hasta 2 Macs, incluyendo un año de actualizaciones. Su versión instalada sigue funcionando después de ese año. Team requiere una cuenta e incluye Plus a razón de US$5 por asiento por mes. Se prevé una opción anual de 49 dólares de los EE.UU. por asiento. La salida está desactivada durante la vista previa.

Cuando se habiliten los pagos, podrás comprar Plus sin iniciar sesión. Comprueba tu correo antes de pagar. Guarda el número de serie que recibirás por correo e introdúcelo para activar Plus. Puedes vincularlo a una cuenta o verificar tu correo de compra para reemplazarlo si lo pierdes. Si compras con la sesión iniciada en la app, se usa el correo de tu cuenta, se vincula la licencia y recibes un número de serie de respaldo. Desactiva el Mac anterior antes de cambiar de equipo. Una licencia firmada permite usar Plus sin conexión hasta 90 días en compras personales o hasta 7 días en Team sin superar el vencimiento de la plaza. Vuelve a conectarte para actualizarla.

Comenzando con 2.1.18, Gloamux comprueba si se han revocado series cuando empieza y cada cinco minutos mientras se ejecuta en línea. Una vez confirmadas, todas las ventanas pierden los derechos proporcionados por ese serial. Miembros Team, escaños independientes pagados y cualquier prueba restante permanecen intactos.

Ingrese su correo electrónico, elija Enviar código y luego introduzca el código de seis dígitos. Si su cuenta no se carga después de la verificación, elija Retry. Los tres precios del plan aparecen lado a lado, o uno por fila en una ventana estrecha.

Si cierras el panel de cuenta, vuelve a abrirlo en la misma sesión de la aplicación para introducir el código vigente. La cuenta atrás solo limita el reenvío. Puedes cambiar el correo si lo escribiste mal.

Elige **Gestionar licencia → Desvincular licencia** y confirma. Enviaremos el número de serie original al correo de compra o al de la cuenta actual si se emitió manualmente. Si se solicita, introduce el número original. Si el envío falla, la licencia sigue vinculada. Los Mac activados conservan Plus. El acceso a Team asociado a este número termina. No se solicita un reembolso.

En **Cuenta y suscripción**, introduzca su serie, clave de licencia o código promocional en el mismo campo bajo **Gloamux Plus**. Presione Return o elija **Canjear**. Puede activar una compra web sin iniciar sesión. Inicie sesión antes de canjear un código promocional, por lo que se aplica a la cuenta correcta. Si el resultado es incierto, elija **Actualizar** antes de intentarlo de nuevo.

Al reabrir Gloamux, la barra lateral mantiene tu último nombre de inicio de sesión mientras la aplicación comprueba tu cuenta en segundo plano. Si ve **Sin conexión**, Gloamux se repite cuando la red vuelve. También puede elegir **Reintentar** en la cuenta. Inicie sesión de nuevo si su sesión ha expirado.

Si usted tenía un asiento activo, Team mantiene su lugar en el conmutador superior y está disponible una vez que se verifique su asiento. Si sólo tiene una compra personal, una prueba o una invitación pendiente, inicie sesión y utilice Configuración → Cuenta → Crear o unirse a un equipo. Perder el último asiento al ver Team devuelve esa ventana a Terminal.

En las versiones con asientos Team individuales, inicie sesión después de activar un serie Plus + Team y elija **Activar Team**. Confirme la dirección de correo electrónico antes de enlazar. Esto asigna la calificación Team a una cuenta. Una activación más antigua puede mostrar **Vincular licencia para Team**. Una licencia vinculada no añade otras personas a un equipo.

El encabezado Team separa el número de miembros de los asientos pagados por equipo. Un miembro invitado que ya tiene un plan Team individual elegible o una licencia vinculada Plus + Team se une sin usar un asiento pagado por el equipo. Por ejemplo, un equipo con cinco miembros patrocinados incluyendo al propietario y dos miembros con sus propios planes muestra siete miembros y **5 / 5** asientos pagados por el equipo. Un asiento pagado por otro equipo no se transfiere. Si un plan individual expira, el equipo no se factura automáticamente.

Utilice **+** para crear o unirse a otro equipo. Elija el nombre del equipo para cambiar de equipo. Después de enviar una invitación, **Invitaciones** muestra su estado y ofrece reenviar y revocar acciones. Los equipos más grandes pueden buscar la lista de miembros por correo electrónico.

Cuando un asiento expira, pierdes el acceso a los activos de ese equipo. Una compra personal u otro asiento válido mantiene Plus disponible. Elija Recargar después de reconectar para actualizar su acceso.

### Conexiones de equipo (2.1.17)

1. En **Equipo**, elija **Sesiones de equipo** para usar la barra lateral completa de Terminal. Haga clic en las flechas diagonales internas para restaurar la barra lateral combinada. La lista del equipo permanece abierta. Haga clic en el chevron izquierdo o el título para colapsar la lista, o haga clic en las flechas diagonales hacia el exterior en el mismo lugar a la derecha para utilizar la barra lateral completa de nuevo. Si tienes varios equipos, haz clic en el nombre del equipo o **Cambiar** para elegir otro equipo.
2. Busca o expande carpetas. Haga doble clic en una sesión de SSH o SFTP o pulse Return. Compruebe el host y el puerto, luego conéctese con su propio nombre de usuario y método de autenticación local.
3. Elija **+ → Nueva carpeta personal** o haga clic con el botón derecho en una carpeta para anidar otra. Arrastre sesiones o elija **Mover a carpeta**. Sus carpetas, orden de orden y estado de expansión son privados de este espacio de trabajo, cuenta y equipo en este Mac. Al eliminar una carpeta, su contenido sube un nivel. Los propietarios y administradores pueden eliminar una sesión compartida para todos en el espacio de trabajo Team.
4. Los propietarios y administradores pueden elegir **+ → Añadir sesión compartida**. Para compartir las sesiones guardadas de SSH o SFTP, haga clic en las entradas individuales o en Shift-click en un rango en el Administrador de sesiones. Haga clic con el botón derecho y elija **Compartir con el equipo**. Si perteneces a varios equipos, el submenú enumera los equipos con los que puedes compartir. Su equipo activo permanece seleccionado.
5. Revisa el destino y las entradas antes de compartir. Los miembros sólo reciben el nombre, protocolo, host y puerto. Las entradas idénticas se saltan. Si un lote se detiene, refresque el destino y compruebe qué elementos permanecen antes de volver a intentarlo. Mover o borrar sesiones personales deja intactas las copias compartidas.

### Cambiar el nombre, transferir o eliminar un equipo

Los propietarios pueden usar **…** en Team o hacer clic con el botón derecho en el equipo de la barra lateral para cambiar el nombre o eliminarlo. El renombramiento mantiene los miembros y conexiones existentes. La supresión revoca el acceso para todos y elimina permanentemente los activos compartidos y las invitaciones. Las sesiones personales permanecen en cada Mac. Con otros miembros presentes, escriba el nombre completo del equipo para confirmar. Suscripciones activas y la eliminación de bloques de cheques pendientes.

Para mantener el equipo, elija **Transferir propiedad** en el menú de un miembro activo. Si estás solo, invita a un sucesor y espera a que se unan. Te conviertes en administrador. Las compras personales permanecen con su cuenta y los asientos heredados respaldados sólo por esa cuenta expiran en la transferencia. Resolver la propiedad de todos los equipos antes de eliminar su cuenta en la nube.
