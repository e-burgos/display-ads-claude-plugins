# Plugin de Display Ads para Claude

Marketplace con el plugin que conecta Claude con Display Ads por MCP remoto. Display Ads es una plataforma de cartelería digital: pantallas en locales, campañas, medios, textos con IA y flota de equipos.

| Plugin        | Para                                         | Servidor MCP                            |
| ------------- | -------------------------------------------- | --------------------------------------- |
| `display-ads` | Organizaciones que operan cartelería digital | `https://api.displayads.com.ar/api/mcp` |

## Instalación

Se instala desde el directorio de Claude: buscá «cartelería digital», elegí Display Ads, agregalo y conectalo desde su ficha.

## Cómo funciona

- Al usarlo, Claude te pide iniciar sesión en tu cuenta de Display Ads y autorizar el acceso por OAuth; ahí elegís las organizaciones. Hace falta que la organización tenga la IA habilitada y que tu rol incluya el Chat IA. No se pega ninguna clave ni token.
- Las acciones que cambian datos las confirmás antes; borrar, quitar o reiniciar un equipo pide dos confirmaciones. Las que gastan IA muestran la estimación y piden que la aceptes. Los textos con IA los escribe el modelo que configura la organización en Display Ads (Gemini de Google por defecto, u OpenAI u OpenRouter si el administrador lo eligió).
- Podés revocar la conexión cuando quieras desde la webapp, en Perfil › Conexiones de IA.

Más detalle del plugin, sus tareas y los permisos en [`plugins/display-ads/README.md`](plugins/display-ads/README.md).

## Documentación y soporte

- Soporte: https://displayads.com.ar/support
- Correo: info@displayads.com.ar

Licencia MIT.
