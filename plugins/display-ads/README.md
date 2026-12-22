# Display Ads para Claude

Conecta Claude con tu organización de Display Ads por MCP remoto (`https://api.displayads.com.ar/api/mcp`) y trae ocho tareas listas para usar.

## Instalación en Claude Code

Dentro de Claude Code:

```
/plugin marketplace add e-burgos/display-ads-claude-plugins
/plugin install display-ads@display-ads
```

O desde la terminal, en un solo paso: `claude plugin install display-ads --marketplace e-burgos/display-ads-claude-plugins`.

## Tareas

- `armar-campana`: crear una campaña con sus medios y equipos.
- `revisar-programacion`: ver solapamientos, huecos y qué reproduce cada equipo.
- `subir-y-ordenar-medios`: subir archivos, importarlos desde una URL y ordenarlos en una campaña.
- `poner-en-marcha-un-equipo`: sucursales, código de emparejamiento y pantalla de espera.
- `salud-de-la-flota`: estado de los equipos, registros y acciones remotas.
- `usuarios-y-roles`: invitar personas y manejar roles.
- `negocio-display-ads`: orienta sobre qué tarea usar para cada cosa.

## Qué pueden hacer las herramientas del servidor

Además de leer los datos de la organización, el servidor MCP tiene herramientas que:

- **Crean y modifican:** campañas y su programación, sucursales, grupos, datos de los equipos, plantillas, pantalla de espera, roles y configuración del asistente.
- **Publican en las pantallas:** activar, pausar o asignar una campaña cambia lo que reproducen los equipos de las sucursales.
- **Operan equipos a distancia:** reiniciar el equipo o la aplicación y limpiar su caché.
- **Borran:** campañas, medios, sucursales, grupos, plantillas y roles, y sacan equipos de una sucursal.
- **Envían mails:** la invitación a una persona nueva.
- **Cambian accesos:** invitan, suspenden, reactivan o quitan personas y cambian sus roles.
- **Gastan IA de la organización:** textos (copys, planes de campaña e ideas de temporada), siempre con el monto o los tokens a la vista y dentro del tope mensual. No generan imágenes, videos ni audio: las piezas con IA se hacen en la webapp.

Ninguna de esas acciones se aplica sola: cada una se confirma en el chat antes de aplicarse, borrar pide una segunda confirmación y todo queda en el historial de la organización.

**Dinero:** el conector no transfiere fondos ni hace pagos. Lo único que consume es IA de la propia organización, que se descuenta de su tope mensual y se confirma antes de gastar.

## Quién puede usarlo

Administradores y operadores de la organización con acceso al asistente. El rol de la persona manda: lo que no puede hacer en la webapp tampoco lo puede hacer Claude en su nombre. Las tareas de usuarios y roles son sólo para administradores.

## Elegir la organización

Si tu cuenta pertenece a más de una organización, al autorizar tildás en cuáles entra Claude y elegís la que usa por defecto. Para operar en otra de las tildadas, pedile que liste tus organizaciones (`list_my_organizations`) y que use el `organization_id` que corresponda. Para sumar una que no tildaste, volvé a conectar desde Claude y tildala.

## Confirmaciones y costo

- Las acciones que cambian datos se confirman en la tarjeta del chat o, si el cliente no muestra tarjetas, con `confirm_action` (y se descartan con `reject_action`). Las excepciones son preparar una subida, que después completás vos desde el enlace, y marcar avisos como leídos.
- Todo lo que gasta IA de la organización cuenta para su tope mensual. Antes de generar un texto, Claude muestra el monto estimado que aparece en la confirmación y espera tu OK; si el modelo no tiene precio verificado, la estimación es en tokens.
- Las herramientas que gastan IA las habilita el equipo de Display Ads en el conector; si están apagadas, Claude lo dice y no insiste.

## Revocar la conexión

En la webapp, Perfil › Conexiones de IA, revocá la conexión. Cada acción queda en el historial de la organización.

## Documentación y soporte

Guía completa: https://docs.displayads.com.ar/webapp/conectar-display-ads-con-claude

Soporte: https://displayads.com.ar/support · info@displayads.com.ar

Licencia MIT.
