# Gloamux

[English](../README.md) · [繁體中文](../public-profile/README.zh-TW.md) · [简体中文](../public-profile/README.zh-CN.md) · [日本語](../public-profile/README.ja.md) · **Español**

## SSH, SFTP y escritorios remotos para Mac con chip de Apple

Abre dos terminales SSH en paralelo, consulta los archivos del servidor seleccionado y pasa a un escritorio de Windows en el mismo espacio de trabajo. Gloamux requiere macOS 14 o posterior.

**[Descargar gratis para Mac · 2.1.23](https://updates.gloamux.gloamkit.net/Gloamux.dmg)**

Si la búsqueda automática está activa, Gloamux te avisa al abrirse si hay una versión compatible más reciente. Tú decides cuándo descargarla. Gloamux pide confirmación antes de borrar el historial de actividad de todos los agentes del espacio de trabajo actual.

Prueba Plus gratis durante 30 días en **Ajustes → Cuenta**. No necesitas cuenta ni tarjeta. Al terminar, puedes seguir usando la versión gratuita.

**[Sitio oficial](https://gloamux.gloamkit.net/es/)** · [Notas de versión](https://gloamux.gloamkit.net/es/releases/)

![Estado de nginx en web-01 junto al registro de acceso de web-02](images/ssh-workspace.png)

## Gestionar varios servidores

- Agrupa los equipos por entorno. Comprueba las etiquetas PROD antes de enviar un comando a varias terminales.
- Sube un archivo desde el panel lateral o usa la cola de transferencia de dos paneles para una carpeta.
- Abre RDP y VNC en pestañas, directamente o a través de un servidor de salto SSH guardado.

## Buscar en el registro de sesiones

En Free, busca en la salida guardada con `gloamux history list 20 "deploy" --search-output`. Plus añade búsqueda semántica sin conexión, comparación de resultados y sincronización cifrada de conexiones y preferencias personales mediante iCloud. Las contraseñas, claves y registros se quedan en el Mac.

![Comandos, resultados y cargas de web-01 en el historial de conexiones](images/session-log.png)

## Revisar comandos de IA

Free incluye la CLI y la revisión individual de comandos MCP en las sesiones autorizadas. Plus añade el centro de control de la imagen, reglas por entorno e instantáneas para restaurar archivos.

![Propuesta de cambio de gzip en web-01 en el centro de control de agentes de Plus](images/file-review.png)

## Guías

[Guía de usuario en español](../docs/es/USER-GUIDE.md) · [English guide](../docs/en/USER-GUIDE.md)

[Importar sesiones](https://gloamux.gloamkit.net/es/import/) · [RDP y VNC por SSH](https://gloamux.gloamkit.net/es/rdp-ssh-tunnel/) · [MCP](https://gloamux.gloamkit.net/es/mcp/) · [CLI](https://gloamux.gloamkit.net/es/cli/) · [Seguridad](https://gloamux.gloamkit.net/es/security/)
