# FRIDAY Hub Android

Proyecto para usar un teléfono Android como terminal de voz de FRIDAY. La primera prueba busca responder una pregunta concreta. ¿Puede el teléfono mantener una conversación con micrófono y altavoz USB mientras se carga?

**V1.3 · Fases 0 y 1 · Diseño y protocolo de validación**

![Reactor de FRIDAY en espera, diseño de referencia](assets/reactor.svg)

[Modo app y kiosco en Android](docs/kiosco.md) · Instalación, pantalla completa, reactor de voz y salida segura.

## Cómo trabaja FRIDAY con otros servicios

«¿Qué tengo mañana?» requiere leer un calendario. «Recuérdamelo en diez minutos» puede significar crear una tarea o hacer sonar el teléfono. FRIDAY debe distinguir qué resultado se espera antes de elegir una herramienta.

El **Model Context Protocol (MCP)** permite a una aplicación descubrir herramientas y llamarlas con argumentos estructurados. Cada conector traduce una operación concreta al servicio correspondiente. El catálogo depende de la sesión y de los permisos concedidos.

| Guía | Qué encontrarás |
| --- | --- |
| [De la petición al resultado](docs/mcp.md) | Arquitectura, negociación MCP, mensajes JSON-RPC y errores |
| [Conectores de FRIDAY](docs/conectores.md) | Agenda, tareas, correo, alarmas, domótica, energía y Hermes |
| [Integración y pruebas](docs/integracion.md) | Flujo de referencia en n8n, permisos, privacidad y pruebas con datos ficticios |

Las guías describen las operaciones que ofrecen los conectores y cómo validarlas. El repositorio contiene documentación. Clonarlo no conecta cuentas ni instala un servidor MCP. La disponibilidad de cada herramienta en el modo de voz de Android debe comprobarse por separado.

Esta edición pública recoge el diseño y las pruebas previstas. La compatibilidad física está pendiente de verificación. La aplicación Kotlin y el gateway para Android se desarrollarán en fases posteriores.

## Dos vías de voz independientes

| Vía | Objetivo | Primera comprobación |
| --- | --- | --- |
| Conversación | Usar el modo de voz de la aplicación oficial de ChatGPT con inicio de sesión manual | Comprobar qué micrófono y qué altavoz utiliza durante una conversación |
| Operaciones | Usar Hermes como respaldo para consultas de agenda y domótica mediante n8n y Home Assistant | Verificar permisos con una consulta de solo lectura y comprobar el resultado |

El diseño prevé conservar el terminal anterior como respaldo durante las pruebas. El futuro gateway deberá autenticar al cliente y limitar las acciones a las autorizadas. ADB se reserva para diagnóstico.

## Plan de trabajo

1. [Validar audio USB y alimentación](docs/audio.md) con un OnePlus 8T y un NUROUM A15 como dispositivos de referencia.
2. [Registrar los resultados](docs/pruebas.md) y recuperar la configuración inicial.
3. Preparar el entorno de compilación con JDK, Android SDK y Gradle Wrapper compatibles. En el prototipo Kotlin, comparar las rutas que enumera AudioManager con las que se oyen en las pruebas físicas.
4. Validar por separado la integración con Hermes antes de activar operaciones que cambien el estado de otros sistemas.

La documentación pública omite el inventario de infraestructura, los registros originales y la configuración de los servicios.
