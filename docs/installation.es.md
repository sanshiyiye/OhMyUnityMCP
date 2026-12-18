[English](installation.md) | [中文](installation.zh-CN.md) | [日本語](installation.ja.md) | <b>Español</b> | [فارسی](installation.fa.md) | [हिन्दी](installation.hi.md) | [العربية](installation.ar.md)

# Guía de instalación

Mantenemos esta bifurcación de Unity-MCP (Ivan Murzak) para proyectos con Unity 2021.3. Conservamos el identificador `com.ivanmurzak.unity.mcp`. En 2021.3 no se exponen las variantes de material ni los hijos eliminados de prefabs.

## Requisitos

- **OhMyUnityMCP: Unity 2021.3+**
- Una ruta de proyecto **sin espacios**. El plugin registra un error al iniciarse cuando la ruta contiene alguno.
  - ✅ `C:/MyProjects/MyProject`
  - ❌ `C:/My Projects/MyProject`
- Para la CLI: [Node.js](https://nodejs.org/) 22.14 o posterior.

## 1. Instalar el plugin

### OhMyUnityMCP

Instala Git y usa una ruta de proyecto sin espacios. En **Window → Package Manager → + → Add package from git URL**, pega esta URL:

```text
https://github.com/sanshiyiye/OhMyUnityMCP.git?path=/Unity-MCP-Plugin/Packages/com.ivanmurzak.unity.mcp#main
```

Para una copia local, elige **Add package from disk** y selecciona `Unity-MCP-Plugin/Packages/com.ivanmurzak.unity.mcp/package.json`

Usa esta URL de Git o el código local para instalar OhMyUnityMCP. OpenUPM y la CLI de npm instalan Unity-MCP original de forma predeterminada.

## 2. Elegir un agente de IA

Necesitas un agente; es la ventana de chat en la que trabajas. Debe admitir Skills o herramientas MCP que se actualicen mientras se ejecuta. Se recomienda Claude Code. La ventana de AI Game Developer y `unity-mcp-cli setup-mcp` escriben la configuración por ti para Claude Code, Claude Desktop, Codex, Cursor, Gemini, GitHub Copilot (CLI, VS Code, Visual Studio), Antigravity, Cline, Open Code, Rider (Junie), Unity AI y otros; `unity-mcp-cli setup-mcp --list` muestra la lista completa. Cualquier otro cliente MCP funciona con la configuración JSON de la ventana.

## 3. Conectar el agente

### Automático

1. Abre el proyecto en Unity.
2. Abre **Window ▸ AI Game Dev**.
3. Haz clic en **Auto-generate** Skills (recomendado), o en **Configure** MCP para tu agente.

![AI Game Developer window](img/ai-connector-window.gif)

Lo mismo desde la terminal:

```bash
unity-mcp-cli setup-skills claude-code ./MyUnityProject
unity-mcp-cli setup-mcp claude-code ./MyUnityProject             # http (default)
unity-mcp-cli setup-mcp cursor ./MyUnityProject --transport stdio
```

### Manual

Si tu agente no está en la lista, copia el JSON que se muestra en la ventana de AI Game Developer en su configuración MCP.

Para un agente que añade servidores desde su propia línea de comandos, construye el `<command>` que inicia el servidor local (modo Custom). Sustituye `<unityProjectPath>` por la ruta completa del proyecto y `<port>` por el puerto de la ventana de AI Game Developer:

| Plataforma | `<command>` |
| --- | --- |
| Windows x64 | `"<unityProjectPath>/Library/mcp-server/win-x64/gamedev-mcp-server.exe" port=<port> client-transport=stdio` |
| Windows x86 | `"<unityProjectPath>/Library/mcp-server/win-x86/gamedev-mcp-server.exe" port=<port> client-transport=stdio` |
| Windows arm64 | `"<unityProjectPath>/Library/mcp-server/win-arm64/gamedev-mcp-server.exe" port=<port> client-transport=stdio` |
| macOS Apple Silicon | `"<unityProjectPath>/Library/mcp-server/osx-arm64/gamedev-mcp-server" port=<port> client-transport=stdio` |
| macOS Intel | `"<unityProjectPath>/Library/mcp-server/osx-x64/gamedev-mcp-server" port=<port> client-transport=stdio` |
| Linux x64 | `"<unityProjectPath>/Library/mcp-server/linux-x64/gamedev-mcp-server" port=<port> client-transport=stdio` |
| Linux arm64 | `"<unityProjectPath>/Library/mcp-server/linux-arm64/gamedev-mcp-server" port=<port> client-transport=stdio` |

Después añádelo:

```bash
claude mcp add ai-game-developer <command>    # Claude Code
gemini mcp add ai-game-developer <command>    # Gemini CLI
```

GitHub Copilot CLI: ejecuta `copilot` y después `/mcp add` con el nombre de servidor `ai-game-developer`, el tipo `local` y el `<command>` anterior.

> En VS Code con Copilot, asegúrate de que el modo **Agent** esté activado.

### Conectar y comprobar un servidor HTTP local

Para usar un servidor local, abre **Window ▸ AI Game Dev**, selecciona **Custom** y **http**, y espera a ver **Unity: Connected**. Configura el cliente MCP con `http://127.0.0.1:<port>/mcp`, usando el puerto que figura en **Server URL** en ese editor. Con **Authorization Token** en `none`, el servidor local acepta conexiones sin credenciales. **Cloud** se conecta a `ai-game.dev` y requiere iniciar sesión aunque el editor se ejecute en tu equipo.

Si tienes varios editores de Unity abiertos, comprueba que el puerto de la URL del cliente corresponda al editor que quieres usar. El nombre de la conexión en el cliente es solo una etiqueta. Ejecuta estas consultas de solo lectura con `rql-query` y compara la ruta de la escena y los objetos raíz con los del editor.

```text
scenes | select name path rootCount
roots | select name
```

## 4. Actualizar el plugin

Antes de actualizar, comprueba la entrada de `com.ivanmurzak.unity.mcp` en `Packages/manifest.json` y su campo `source` en `Packages/packages-lock.json`.

- **Instalación Git desde `#main` de este repositorio.** Selecciona **Tools ▸ AI Game Developer ▸ Updates ▸ Update OhMyUnityMCP** o vuelve a añadir la misma URL Git en Package Manager. Ambas acciones envían una solicitud de actualización a Unity Package Manager aunque la URL sea la misma.
- **Revisión Git fija u OpenUPM.** Para cambiar a `main` de este repositorio, vuelve a añadir la URL Git del paso 1 en Package Manager. Para mantener una revisión fija, usa la URL con la etiqueta o el commit deseado.
- **Referencia local `file:`.** Conserva la referencia. Comprueba que apunte a una copia de OhMyUnityMCP sin cambios locales y en la rama `main`, y ejecuta `git pull --ff-only`. Si hay cambios locales o las ramas han divergido, revisa las diferencias antes de actualizar.

En una instalación Git, comprueba el commit resuelto en el campo `hash` del archivo de bloqueo. En una instalación local, ejecuta `git rev-parse HEAD` en la copia local. Espera a que Unity termine de compilar, comprueba que aparezca **Update OhMyUnityMCP** en el menú y repite la comprobación de solo lectura.

## Configuración del equipo: notificaciones de actualización

Las instalaciones directas de OpenUPM muestran una ventana emergente de actualización al iniciar el Editor cuando OpenUPM tiene una versión más reciente. *"Do not show again"* es una opción por usuario. Para desactivar la ventana emergente para **todo el equipo**, abre **Edit ▸ Project Settings ▸ AI Game Developer** y activa *"Disable update notifications for the entire team"*. La opción se guarda en `ProjectSettings/AI-Game-Developer-UpdateSettings.asset`; haz commit de ese archivo. El mismo interruptor está en **Tools ▸ AI Game Developer ▸ Updates ▸ Disable Update Notifications (Team)**.

## Desinstalar

1. Abre **Window ▸ Package Manager**, selecciona **AI Game Developer — MCP** y haz clic en **Remove** (o ejecuta `unity-mcp-cli remove-plugin ./MyUnityProject`).
2. Cierra Unity y después elimina la carpeta `Assets/Plugins/NuGet` y su archivo `Assets/Plugins/NuGet.meta`.

## Siguiente

- [Herramientas MCP predeterminadas](default-mcp-tools.es.md)
- [Herramientas personalizadas y runtime](custom-tools.es.md)
- [Servidor MCP y conexión](mcp-server.es.md)
