# Plugin de Display Ads para Claude

Marketplace con el plugin que conecta Claude con Display Ads por MCP remoto. Display Ads es una plataforma de cartelería digital: pantallas en locales, campañas, medios, piezas con IA y flota de equipos.

| Plugin        | Para                                         | Servidor MCP                            |
| ------------- | -------------------------------------------- | --------------------------------------- |
| `display-ads` | Organizaciones que operan cartelería digital | `https://api.displayads.com.ar/api/mcp` |

## Instalación en Claude Code

```
/plugin marketplace add e-burgos/display-ads-claude-plugins
/plugin install display-ads@display-ads
```

## Cómo funciona

- Al usarlo, Claude te pide iniciar sesión en tu cuenta de Display Ads y autorizar el acceso por OAuth; ahí elegís la organización. No se pega ninguna clave ni token.
- Todo lo que Claude quiera cambiar se confirma antes. Las acciones con costo de IA muestran la estimación y piden que la aceptes; las que no se pueden deshacer y las piezas con IA piden dos confirmaciones.
- Podés revocar la conexión cuando quieras desde la webapp, en Perfil › Conexiones de IA.

Más detalle del plugin, sus tareas y los permisos en [`plugins/display-ads/README.md`](plugins/display-ads/README.md).

## Documentación y soporte

- Soporte: https://displayads.com.ar/support
- Correo: info@displayads.com.ar

Licencia MIT.
