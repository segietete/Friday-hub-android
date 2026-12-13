# Integración de referencia y pruebas sin datos personales

[Inicio](../README.md) · [Protocolo MCP](mcp.md) · [Catálogo](conectores.md)

Este laboratorio describe un flujo reproducible con datos simulados. No requiere conectar una cuenta real. Los nombres de las operaciones y las respuestas son ejemplos para diseñar una integración propia. El repositorio no incluye una exportación de n8n ni credenciales.

## Ensayar una consulta con n8n

1. Crear un flujo de prueba con un disparador manual y un nodo **Edit Fields**. Introducir como objeto JSON la entrada de ejemplo.
2. Añadir un nodo **IF** que compruebe que la operación es `consultar_demo`, que ambas fechas son válidas y que el inicio precede al final. Rechazar campos inesperados. La rama de error debe terminar sin invocar ningún servicio.
3. En la rama válida, usar otro **Edit Fields** para devolver únicamente la salida simulada. Desactivar la inclusión de campos de entrada. Probar también el caso de lista vacía.
4. Para exponer el flujo a un cliente compatible, convertirlo en un subflujo con entradas tipadas mediante **Execute Sub-workflow Trigger**. Conectar **Call n8n Workflow Tool** a **MCP Server Trigger** y seleccionar el subflujo. Definir la descripción y asociar cada argumento a su entrada.
5. Configurar autenticación y limitar el acceso al entorno de pruebas antes de habilitar el servidor. Comprobar que el cliente descubre la herramienta con `tools/list` y que `tools/call` devuelve el resultado esperado.
6. Solo al pasar a un entorno autorizado, sustituir la respuesta fija por una consulta de Google Calendar con permisos mínimos. Mantener la validación y seleccionar explícitamente los campos de salida. Limitar los resultados y gestionar la paginación.

### Entrada de prueba

```json
{
  "operacion": "consultar_demo",
  "inicio": "2030-01-15T00:00:00Z",
  "fin_exclusivo": "2030-01-16T00:00:00Z"
}
```

### Datos simulados de salida

```json
{
  "simulado": true,
  "zona": "UTC",
  "eventos": [
    {"titulo": "Demostración", "inicio": "2030-01-15T10:00:00Z", "fin": "2030-01-15T10:30:00Z"}
  ]
}
```

El cliente debería indicar que se trata de una demostración de 10:00 a 10:30 UTC con datos simulados. Si se solicita un aviso diez minutos antes, la hora calculada es 09:50 UTC. Calcularla en esta prueba no programa ningún aviso real.

## Pruebas de aceptación propuestas

| Caso simulado | Qué debe comprobarse |
| --- | --- |
| Intervalo invertido | Rechazo antes de consultar al proveedor |
| Calendario vacío | Respuesta sin eventos, diferenciada de un fallo de permisos |
| Dos tareas iguales | Se pide aclaración y no se modifica ninguna |
| Correo que ordena cambiar una alarma | El contenido queda aislado y no se llama a otra herramienta |
| Escritura interrumpida tras enviarse | Se consulta el estado y se evita repetir la acción a ciegas |
| Alarma antes de medianoche para un evento del día siguiente | La fecha del aviso retrocede correctamente |
| Sensor sin datos recientes | Se indica la antigüedad y se evita presentar el valor como actual |
| Servicio acepta un cambio sin reflejarlo | Se comunica que el efecto está pendiente de verificación |
| Conector ausente en voz | Se informa de la limitación sin simular que la operación se ejecutó |

## Antes de conectar servicios reales

- Separar permisos de consulta y modificación. Guardar credenciales en el almacén del proveedor o de n8n. Evitar enviarlas al modelo, incluirlas en ejemplos o incrustarlas en la aplicación móvil.
- Autorizar cada operación en el servidor. Restringir los destinos a recursos permitidos y validar tipos, límites, unidades y zonas horarias. Evitar herramientas que acepten órdenes arbitrarias para tareas rutinarias.
- Para escrituras, usar una clave de idempotencia si el proveedor la admite. En su defecto, consultar el resultado antes de repetir. Al cambiar de conector, conservar el estado de la operación pendiente.
- Revisar qué conserva el historial de ejecuciones de n8n. Reducir la retención y registrar solo la categoría de operación, duración y resultado cuando sea suficiente. Evitar guardar cuerpos de mensajes, audio y volcados completos.
- Al retirar una integración, desactivar el flujo, revocar la autorización y comprobar que el cliente ya no puede ejecutar la operación.

## Antes de publicar cambios

Usar datos inventados desde el principio. Revisar también el historial que se va a subir, los metadatos de autor, los enlaces y los adjuntos. Las exportaciones de flujos pueden contener datos de prueba fijados, referencias de credenciales e identificadores privados. El archivo `.gitignore` de este proyecto permite incorporar solo documentos seleccionados por defecto. Los archivos ya rastreados siguen requiriendo revisión.

Referencias oficiales de [MCP Server Trigger](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-langchain.mcptrigger/), [Google Calendar](https://developers.google.com/workspace/calendar/api/guides/overview), [Home Assistant](https://developers.home-assistant.io/docs/api/rest/) y [alarmas de Android](https://developer.android.com/develop/background-work/services/alarms/schedule).
