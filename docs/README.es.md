# OhMyUnityMCP

[中文](https://github.com/sanshiyiye/OhMyUnityMCP/blob/codex/unity-2021.3-compatibility/README.md) · [English](https://github.com/sanshiyiye/OhMyUnityMCP/blob/codex/unity-2021.3-compatibility/docs/README.en.md) · [日本語](https://github.com/sanshiyiye/OhMyUnityMCP/blob/codex/unity-2021.3-compatibility/docs/README.ja.md) · **Español** · [فارسی](https://github.com/sanshiyiye/OhMyUnityMCP/blob/codex/unity-2021.3-compatibility/docs/README.fa.md) · [हिन्दी](https://github.com/sanshiyiye/OhMyUnityMCP/blob/codex/unity-2021.3-compatibility/docs/README.hi.md) · [العربية](https://github.com/sanshiyiye/OhMyUnityMCP/blob/codex/unity-2021.3-compatibility/docs/README.ar.md)

Conecta tu asistente de IA al editor de Unity para inspeccionar escenas, detectar referencias rotas en prefabs y ejecutar pruebas de EditMode.

Expón métodos de C# de tu proyecto con `[AiTool]`. Este repositorio contiene el plugin de Unity y la CLI. La conexión local usa el servidor compartido [GameDev-MCP-Server](https://github.com/IvanMurzak/GameDev-MCP-Server).

Mantenemos esta bifurcación de [IvanMurzak/Unity-MCP](https://github.com/IvanMurzak/Unity-MCP) para proyectos con Unity 2021.3. Conservamos el identificador `com.ivanmurzak.unity.mcp`. En 2021.3 no se exponen las variantes de material ni los hijos eliminados de prefabs.

## Inicio rápido

Instala Git y usa una ruta de proyecto sin espacios. En **Window → Package Manager → + → Add package from git URL**, pega esta URL:

```text
https://github.com/sanshiyiye/OhMyUnityMCP.git?path=/Unity-MCP-Plugin/Packages/com.ivanmurzak.unity.mcp#codex/unity-2021.3-compatibility
```

Para una copia local, elige **Add package from disk** y selecciona `Unity-MCP-Plugin/Packages/com.ivanmurzak.unity.mcp/package.json`

Abre **Window → AI Game Dev**. Elige **Custom** para el servidor local o **Cloud → Authorize** para la nube. Pulsa **Configure** para tu cliente.

> Prueba con «Enumera los objetos raíz de la escena activa sin modificar nada».

## Uso

**Habla con tu agente.** Describe el resultado que quieres; cuanto más preciso, mejor.

```text
Explica la jerarquía de mi escena
Crea un material dorado metálico y asígnalo a una nueva esfera
Encuentra cada prefab de enemigo sin Rigidbody y añádele uno
```

**Lo que puede hacer tu agente** (herramientas visibles por defecto):

| Capacidad | Herramienta | Prompt de ejemplo |
| --- | --- | --- |
| Escenas y GameObjects | `rql-query`, `rql-mutate` | *"Lista todos los GameObjects desactivados en la escena abierta"* |
| Assets y prefabs | `rql-query`, `rql-mutate` | *"Crea un material rojo y asígnalo a todos los cubos"* |
| Consola y estado del Editor | `rql-query` | *"¿Qué errores hay en la consola?"* |
| C# en el Editor | `csharp-exec` | *"Ejecuta C# que coloque 100 árboles en puntos aleatorios del terreno"* |
| Tests | `tests-run` | *"Ejecuta los tests EditMode y arregla lo que falle"* |
| Capturas de pantalla | `screenshot-isolated` | *"Muéstrame el modelo del Player de frente"* |
| Paquetes y Asset Store | `package-*`, `assetstore-*` | *"Instala Cinemachine"* |
| Lista de herramientas | `unity-tool-list` | *"¿Qué herramientas puedes usar aquí?"* |

No necesitas aprender RQL: el agente lo escribe y consulta `rql-schema` para cada fuente, tipo y llamada que necesita. Medido en el Editor de Unity: las mismas tareas requirieron unas 5 veces menos tokens de prompt y menos llamadas a herramientas que con una herramienta por acción, con la misma tasa de éxito ([benchmark](benchmark.es.md)). En un mundo de juego de prueba (sandbox), con RQL un agente necesita unas 2–3 llamadas a herramientas y 7–8k tokens por tarea, con un 100% de éxito, frente a 30–37 llamadas y 125–170k tokens, con un 67–91% de éxito, usando herramientas de reflexión simples ([resultados](https://github.com/IvanMurzak/RQL/blob/main/RESULTS.md#33-rql-vs-conventional-reflection-tools)). Hay más herramientas instaladas pero ocultas hasta que las muestres. Lista completa: **[Herramientas MCP por defecto](default-mcp-tools.es.md)** o [ai-game.dev/docs/tools](https://ai-game.dev/docs/tools).

**Desde la terminal** (inicia un editor headless si no hay ninguno en ejecución):

```bash
unity-mcp-cli rql 'objects | where name starts-with "Tree" | count'
unity-mcp-cli compile ./MyGame
unity-mcp-cli test ./MyGame --mode PlayMode
```

**Tu propia herramienta.** Basta con una clase con `[AiToolType]` y un método con `[AiTool]`:

```csharp
[AiToolType]
public class Tool_Score
{
    [AiTool("score-reset", Title = "Reset the score")]
    [Description("Sets the player's score to zero.")]
    public string Reset()
    {
        return MainThread.Instance.Run(() =>
        {
            ScoreManager.Instance.Score = 0;
            return "[Success] Score reset.";
        });
    }
}
```

Guarda las herramientas solo para el Editor en una carpeta `Editor`; en otro sitio envuélvelas en `#if UNITY_EDITOR || UNITY_MCP_RUNTIME ... #endif`, porque las builds del juego no incluyen OhMyUnityMCP por defecto. Prompts, herramientas en runtime (en el juego) y un ejemplo completo: **[Herramientas propias y runtime](custom-tools.es.md)**.

## Configuración de clientes

El botón **Configure** de la ventana de AI Game Dev, o `unity-mcp-cli setup-mcp <agent> ./MyUnityProject`, escribe estos archivos por ti (Cloud por defecto, local con `--transport stdio`). A mano, para un servidor local: pon el plugin en **Custom**, toma `<port>` de la ventana y usa el binario de tu plataforma desde `<project>/Library/mcp-server/<rid>/` (`win-x64/gamedev-mcp-server.exe`, `osx-arm64/gamedev-mcp-server`, `linux-x64/gamedev-mcp-server`, …).

<details>
<summary><b>Claude Code</b> — <code>.mcp.json</code> en la raíz del proyecto</summary>

```json
{
  "mcpServers": {
    "ai-game-developer": {
      "command": "<project>/Library/mcp-server/win-x64/gamedev-mcp-server.exe",
      "args": ["port=<port>", "client-transport=stdio"]
    }
  }
}
```

</details>

<details>
<summary><b>Cursor</b> — <code>.cursor/mcp.json</code></summary>

```json
{
  "mcpServers": {
    "ai-game-developer": {
      "type": "stdio",
      "command": "<project>/Library/mcp-server/win-x64/gamedev-mcp-server.exe",
      "args": ["port=<port>", "client-transport=stdio"]
    }
  }
}
```

</details>

<details>
<summary><b>Codex</b> — <code>.codex/config.toml</code></summary>

```toml
[mcp_servers.ai-game-developer]
enabled = true
command = "<project>/Library/mcp-server/win-x64/gamedev-mcp-server.exe"
args = ["port=<port>", "client-transport=stdio"]
tool_timeout_sec = 300
```

</details>

Otros agentes y configuración manual: [Guía de instalación](installation.es.md).

## Seguridad y privacidad

**Configuración más privada:** conexión **Custom** (servidor local en `127.0.0.1`, sin cuenta, los datos del proyecto se quedan en tu máquina) con **Authorization Token** en `token` en **Window ▸ AI Game Dev**, y después **Configure** de nuevo para que tu agente envíe el secreto.

✅ **El plugin no abre ningún puerto** — se conecta hacia fuera al servidor MCP.\
✅ **Servidor local en loopback** — `gamedev-mcp-server` se enlaza a `127.0.0.1` salvo que definas `MCP_BIND` para alojarlo.\
✅ **Comprobación de origen** — las solicitudes del navegador con un `Origin` no permitido se rechazan (403) en todos los modos de autenticación.\
✅ **Modos de autenticación** — `none` (predeterminado en local), `token` (un secreto compartido que el agente y el plugin deben enviar), `oauth` (cuenta de ai-game.dev).\
✅ **Relay de Cloud** — un relay sin estado: enruta las llamadas a herramientas entre tu agente y el Editor sin inspeccionar ni conservar su contenido, y no recopila conversaciones, código fuente, archivos del proyecto, assets ni datos de escenas. Registra metadatos de eventos MCP (tipo de evento, tiempos, estado, identificadores de sesión, el nombre de la herramienta, del prompt o del recurso, detalles de errores), que se usan dentro de una ventana móvil de 90 días ([Política de privacidad](https://ai-game.dev/legal/privacy)).\
⚠️ **Sin protección** — en modo `none` cualquier proceso de tu máquina que alcance el puerto puede llamar a herramientas, y las herramientas se ejecutan con los permisos del Editor (`csharp-exec` ejecuta C#). Usa el modo `token` en máquinas compartidas.

Opciones del servidor y Docker: [Servidor MCP y conexión](mcp-server.es.md).

## Extensiones

Las extensiones son paquetes UPM opcionales que añaden herramientas para funciones concretas de Unity.

```bash
unity-mcp-cli install-extension com.ivanmurzak.unity.mcp.cinemachine ./MyUnityProject
```

| Extensión | Añade | Requiere |
| --- | --- | --- |
| [Animation](https://github.com/sanshiyiye/OhMyUnityMCP/blob/codex/unity-2021.3-compatibility/extensions/Animation/README.md) | AnimationClips y AnimatorControllers |  |
| [Cinemachine](https://github.com/sanshiyiye/OhMyUnityMCP/blob/codex/unity-2021.3-compatibility/extensions/Cinemachine/README.md) | Cámaras virtuales, objetivos y el pipeline de cámara | `com.unity.cinemachine` 3.1.6+ |
| [InputSystem](https://github.com/sanshiyiye/OhMyUnityMCP/blob/codex/unity-2021.3-compatibility/extensions/InputSystem/README.md) | Assets de acciones de entrada, mapas, acciones y bindings | `com.unity.inputsystem` 1.8.2+ |
| [Navigation](https://github.com/sanshiyiye/OhMyUnityMCP/blob/codex/unity-2021.3-compatibility/extensions/Navigation/README.md) | Superficies NavMesh, horneado, agentes y enlaces | `com.unity.ai.navigation` 1.1.7+ |
| [ParticleSystem](https://github.com/sanshiyiye/OhMyUnityMCP/blob/codex/unity-2021.3-compatibility/extensions/ParticleSystem/README.md) | Emisión, forma, curvas y gradientes de ParticleSystem |  |
| [ProBuilder](https://github.com/sanshiyiye/OhMyUnityMCP/blob/codex/unity-2021.3-compatibility/extensions/ProBuilder/README.md) | Mallas editables: formas, extrusión, bisel, materiales | `com.unity.probuilder` 5.2.4+ |
| [Splines](https://github.com/sanshiyiye/OhMyUnityMCP/blob/codex/unity-2021.3-compatibility/extensions/Splines/README.md) | Contenedores de splines, nudos y tangentes | `com.unity.splines` 2.8.4+ |
| [Terrain](https://github.com/sanshiyiye/OhMyUnityMCP/blob/codex/unity-2021.3-compatibility/extensions/Terrain/README.md) | Terrenos: heightmaps, esculpido y muestreo |  |
| [Tilemap](https://github.com/sanshiyiye/OhMyUnityMCP/blob/codex/unity-2021.3-compatibility/extensions/Tilemap/README.md) | Grids y tilemaps: pintar, rellenar y leer tiles | `com.unity.2d.tilemap.extras` 3.1.3+ |
| [Timeline](https://github.com/sanshiyiye/OhMyUnityMCP/blob/codex/unity-2021.3-compatibility/extensions/Timeline/README.md) | Assets de Timeline, pistas, clips y marcadores | `com.unity.timeline` 1.8.12+ |

Los paquetes de Unity necesarios se instalan con la extensión. También puedes instalar extensiones desde la sección **Extensions** de la ventana de AI Game Dev.

## Documentación

| Página | Contenido |
| --- | --- |
| [Guía de instalación](installation.es.md) | Opciones de instalación, conectar un agente, configuración MCP manual, ajustes de equipo, desinstalación |
| [Benchmark](benchmark.es.md) | Mediciones en el Editor de Unity y en el sandbox: tokens, llamadas a herramientas y éxito con las herramientas RQL |
| [Herramientas MCP por defecto](default-mcp-tools.es.md) | Todas las herramientas integradas, fuentes RQL, herramientas eliminadas en 1.0.0 y sus equivalentes RQL |
| [Herramientas propias y runtime](custom-tools.es.md) | Escribe herramientas y prompts; usa MCP dentro de tu juego |
| [Servidor MCP y conexión](mcp-server.es.md) | Modos Cloud y Custom, variables de entorno del plugin, servidor local |
| [Despliegue con Docker](DOCKER_DEPLOYMENT.es.md) | Ejecuta el servidor MCP en un contenedor |
| [Desactivar en CI](ci-disable.es.md) | Mantén el plugin fuera de las ejecuciones de tests normales en CI |
| [Referencia de la CLI](../cli/docs/README.es.md) | Todos los comandos y opciones de `unity-mcp-cli` |
| [Guía de desarrollo](dev/Development.es.md) | Estructura del repositorio, estilo de código, tests y CI para colaboradores |

## Licencia

**Gratis para el desarrollo de juegos, incluidos los juegos comerciales.** El plugin usa la licencia [Apache-2.0](https://github.com/sanshiyiye/OhMyUnityMCP/blob/codex/unity-2021.3-compatibility/LICENSE). Utiliza [RQL](https://github.com/IvanMurzak/RQL) y [Code-Exec](https://github.com/IvanMurzak/Code-Exec), con licencia PolyForm Shield 1.0.0: esa licencia solo restringe a las empresas que crean herramientas de IA competidoras para el desarrollo de juegos. Los desarrolladores de juegos pueden usarlo todo libremente.
