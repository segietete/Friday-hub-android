# FRIDAY en modo app y kiosco

[Inicio](../README.md) · [Audio USB](audio.md) · [Conectores](conectores.md)

![Propuesta visual del reactor con el micrófono inactivo](../assets/reactor.svg)

*Ilustración original de referencia. Esta guía describe el comportamiento propuesto para Android. El repositorio no incluye el panel web desplegado, un instalador ni una captura de una sesión real.*

## Qué ve quien usa el panel

Al abrir el icono de FRIDAY se busca mostrar directamente el reactor y los controles de voz. Hay dos decisiones independientes. La primera es cómo presentar el panel sin la barra habitual del navegador. La segunda es si se permite salir de él para utilizar otras aplicaciones.

| Modalidad | Cómo funciona | Cuándo usarla |
| --- | --- | --- |
| Web instalada en modo app | El navegador abre la web en su propia ventana, normalmente sin barra de direcciones | Uso cotidiano con acceso a otras aplicaciones |
| Pantalla completa | La interfaz solicita ocultar elementos del navegador mientras está activa | Mostrar el reactor durante una sesión |
| Fijación de pantalla | Android mantiene la aplicación seleccionada en primer plano hasta que se desfija | Prueba supervisada en un teléfono |
| Kiosco administrado | Un controlador de políticas permite aplicaciones concretas mediante Lock Task Mode | Terminal dedicado con salida administrativa prevista |

## Abrir una web como app

Si existe una versión web del panel, servirla mediante HTTPS desde un origen de confianza. Añadir al HTML un enlace al manifiesto como `<link rel="manifest" href="/manifest.webmanifest">`. Ejemplo para un sitio publicado en la raíz del dominio, con iconos de muestra que debe aportar el integrador.

```json
{
  "name": "FRIDAY Hub",
  "short_name": "FRIDAY",
  "start_url": "/",
  "scope": "/",
  "display": "standalone",
  "background_color": "#050e19",
  "theme_color": "#050e19",
  "icons": [
    {"src": "/icon-192.png", "sizes": "192x192", "type": "image/png"},
    {"src": "/icon-512.png", "sizes": "512x512", "type": "image/png"}
  ]
}
```

1. Abrir la web en un navegador compatible de Android. Si se publica en una subcarpeta, adaptar las rutas del manifiesto, los iconos, el inicio y el ámbito.
2. En el menú, elegir **Instalar aplicación** si está disponible. **Añadir a pantalla de inicio** también puede crear un simple acceso directo. Comprobar qué opción ofrece el navegador.
3. Cerrar la pestaña y abrir el icono desde el lanzador. Verificar que se abre en una ventana independiente. Las páginas fuera del ámbito pueden abrir el navegador.
4. Si el panel ofrece pantalla completa, activarla mediante un botón que solicite `requestFullscreen()` cuando esté disponible. Mantener una salida visible y contemplar el rechazo de la solicitud.

El modo independiente por sí solo no garantiza arranque tras reiniciar, escucha permanente, funcionamiento sin conexión ni pantalla siempre encendida. Para mantener la pantalla activa durante una sesión visible puede solicitarse Screen Wake Lock si el navegador lo admite. Liberarlo al terminar y revisar consumo, brillo y temperatura.

## Cómo interpretar el reactor

El reactor es el indicador visual del estado de voz. En la propuesta, el centro funciona como botón con etiqueta accesible. Los cambios dependen de eventos de la sesión. La animación por sí sola nunca debe indicar que se ha ejecutado una orden.

| Estado | Señal que lo activa | Qué muestra el panel |
| --- | --- | --- |
| En espera | Inicio o fin de sesión | Anillo fijo, micrófono inactivo, botón para empezar |
| Escuchando | Captura de audio confirmada | Pulso según el nivel de entrada, texto y botón de parada |
| Procesando | Fin de captura y consulta pendiente | Segmentos en movimiento y opción de cancelar la espera |
| Hablando | Reproducción iniciada | Intensidad ligada al audio de salida y control para interrumpir |
| Sin conexión o sin permiso | Error del servicio o del dispositivo | Motivo breve y opción de reintentar sin repetir una escritura |

Mostrar texto además del color y respetar la preferencia de movimiento reducido. Al detener la captura, liberar las pistas del micrófono. Si la conversación ocurre en una aplicación externa, el panel debe indicar el cambio de aplicación. Sin una integración que comunique el estado, el panel desconoce si esa aplicación está escuchando.

## Probar el kiosco y recuperar el control

1. Buscar **Fijar aplicaciones** en los ajustes de seguridad de Android. Los nombres varían según la versión. Revisar la opción que exige desbloqueo al salir.
2. Abrir el panel, entrar en aplicaciones recientes y elegir **Fijar** desde el icono de la aplicación si el dispositivo lo permite. Ensayar primero cómo desfijarla siguiendo las indicaciones del sistema.
3. Con navegación por gestos, normalmente se desliza desde abajo y se mantiene pulsado. Con tres botones suele mantenerse pulsado **Atrás** y **Recientes**. Comprobar que se recupera el acceso normal.
4. Probar pérdida de red, denegación del micrófono, desconexión USB y vuelta del reposo. Confirmar que no se muestra contenido privado ni se repiten órdenes anteriores.
5. Si se necesita abrir otra aplicación para conversar, comprobar ese salto antes de fijar la pantalla. La fijación puede impedirlo. En un dispositivo administrado, definir las aplicaciones permitidas y probar la salida de mantenimiento antes de dejarlo sin supervisión.

El kiosco controla la presentación y la navegación. Los permisos de calendario, correo y domótica se verifican por separado en los [conectores](conectores.md). Para un panel compartido, mostrar estados genéricos, ocultar notificaciones privadas y exigir autenticación para consultar datos personales.

Referencias de [manifiesto web](https://developer.mozilla.org/es/docs/Web/Progressive_web_apps/Manifest), [fijación de pantalla](https://support.google.com/android/answer/9455138?hl=es) y [Lock Task Mode](https://developer.android.com/work/dpc/dedicated-devices/lock-task-mode).
