# FRIDAY Hub Android

Proyecto para usar un teléfono Android como terminal de voz de FRIDAY. La primera prueba busca responder una pregunta concreta. ¿Puede el teléfono mantener una conversación con micrófono y altavoz USB mientras se carga?

**V1.3 · Fases 0 y 1 · Diseño y protocolo de validación**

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
