# De la petición al resultado

[Inicio](../README.md) · [Conectores](conectores.md) · [Pruebas](integracion.md)

Imagina que alguien pide «Pon una alarma dentro de diez minutos». La aplicación interpreta la frase, selecciona una herramienta de alarmas y le pasa la duración. Android se encarga de programar el aviso. La respuesta debe distinguir entre haber enviado la petición, haber programado la alarma y haber comprobado que sonó.

## Quién hace cada cosa

```mermaid
sequenceDiagram
    actor U as Usuario
    participant H as Aplicación con cliente MCP
    participant S as Servidor MCP
    participant C as Conector de alarmas
    participant A as Android
    H->>S: initialize
    S-->>H: Versión y capacidades
    H->>S: notifications/initialized
    H->>S: tools/list
    S-->>H: Herramientas y esquemas
    U->>H: Pon una alarma en diez minutos
    H->>S: tools/call con duración
    S->>C: Operación validada y autorizada
    C->>A: Programar aviso local
    A-->>C: Resultado de la programación
    C-->>S: Referencia y hora local
    S-->>H: Resultado de la herramienta
    H-->>U: Hora confirmada o incidencia
```

El diagrama representa funciones lógicas. El servidor y el conector pueden compartir proceso. Un servidor puede exponer varias herramientas y una aplicación puede mantener un cliente por cada servidor. En una consulta de calendario, un flujo de n8n puede ocupar el lugar del conector de alarmas y llamar a Google Calendar.

- **Aplicación anfitriona**. Recoge texto o voz, mantiene el contexto de la conversación y presenta las acciones que requieren aprobación. El modelo propone una herramienta y sus argumentos.
- **Cliente MCP**. Gestiona la sesión, negocia la versión y las capacidades, envía mensajes y relaciona cada respuesta con su solicitud.
- **Servidor MCP**. Anuncia operaciones mediante nombres, descripciones y esquemas de entrada. Debe validar cada llamada y comprobar la autorización incluso si el cliente ya lo hizo.
- **Conector**. Adapta los campos, permisos y errores del servicio externo. Puede usar un flujo de automatización o una integración local. La autorización del cliente ante el servidor y la del conector ante el proveedor son independientes.

MCP también contempla recursos y plantillas de instrucciones. Estas guías se centran en herramientas. Una conexión local puede usar entrada y salida estándar (stdio). Un servicio remoto puede usar Streamable HTTP con transporte cifrado y autorización. La elección depende del cliente y del servidor.

## Ejemplo de intercambio

Mensajes ficticios y abreviados para una sesión ya inicializada. Los nombres de demostración no identifican servicios reales. En una implementación, usar los nombres y esquemas devueltos en la sesión actual.

### 1. Descubrir las operaciones

```json
{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{}}
```

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "tools": [{
      "name": "alarma_demo",
      "description": "Programa una alarma de prueba dentro de un número entero de minutos.",
      "inputSchema": {
        "type": "object",
        "properties": {"delay_minutes": {"type": "integer", "minimum": 1}},
        "required": ["delay_minutes"],
        "additionalProperties": false
      }
    }]
  }
}
```

Si aparece `nextCursor`, el cliente puede pedir la página siguiente con `params.cursor`. Si el catálogo cambia, conviene actualizarlo antes de volver a llamar a una herramienta que ha desaparecido.

### 2. Ejecutar una operación autorizada

```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "method": "tools/call",
  "params": {"name": "alarma_demo", "arguments": {"delay_minutes": 10}}
}
```

### 3. Interpretar la respuesta

```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "result": {
    "content": [{"type": "text", "text": "Alarma de prueba programada a las 10:10 UTC. Referencia DEMO-A."}],
    "isError": false
  }
}
```

La respuesta adecuada sería «Alarma programada para las 10:10 UTC». El número 2 relaciona mensajes JSON-RPC. Para consultar o cancelar la alarma se utiliza la referencia del servicio, aquí DEMO-A. Repetir el número de solicitud no evita que se creen dos alarmas.

## Qué hacer si falla

| Señal | Interpretación | Respuesta del cliente |
| --- | --- | --- |
| Campo JSON-RPC `error` | Fallo de protocolo o solicitud inválida | Revisar método, catálogo y argumentos |
| `result.isError` verdadero | La herramienta informa de un fallo | Comunicar la causa útil sin volcar datos internos |
| Consulta correcta sin elementos | No hay coincidencias en el intervalo consultado | Indicar el intervalo y los filtros |
| Permiso denegado | Falta autoridad para la operación | Identificar el permiso necesario y detener esa acción |
| Desconexión tras escribir | Resultado incierto | Consultar el estado antes de reintentar |
| Acción aceptada sin estado final | El servicio aún no acredita el efecto | Informar de que está pendiente y verificar cuando sea posible |

Más información en la [especificación oficial de MCP](https://modelcontextprotocol.io/specification/) y la [documentación de n8n](https://docs.n8n.io/).
