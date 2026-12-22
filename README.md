# Plugin de Display Ads para Claude

Marketplace con el plugin que conecta Claude con Display Ads por MCP remoto. Display Ads es una plataforma de cartelería digital: pantallas en locales, campañas, medios, textos con IA y flota de equipos.

| Plugin        | Para                                         | Servidor MCP                            |
| ------------- | -------------------------------------------- | --------------------------------------- |
| `display-ads` | Organizaciones que operan cartelería digital | `https://api.displayads.com.ar/api/mcp` |

## Instalación

Se instala desde el directorio de plugins de Claude: buscá «Display Ads» y agregalo.

## Cómo funciona

- Al usarlo, Claude te pide iniciar sesión en tu cuenta de Display Ads y autorizar el acceso por OAuth; ahí elegís la organización. No se pega ninguna clave ni token.
- Todo lo que Claude quiera cambiar se confirma antes. Las acciones con costo de IA muestran la estimación y piden que la aceptes; borrar pide dos confirmaciones. Los textos con IA los escribe el modelo que configura la organización en Display Ads (Gemini de Google por defecto, u OpenAI u OpenRouter si el administrador lo eligió).
- Podés revocar la conexión cuando quieras desde la webapp, en Perfil › Conexiones de IA.

Más detalle del plugin, sus tareas y los permisos en [`plugins/display-ads/README.md`](plugins/display-ads/README.md).

## Documentación y soporte

- Soporte: https://displayads.com.ar/support
- Correo: info@displayads.com.ar

Licencia MIT.
