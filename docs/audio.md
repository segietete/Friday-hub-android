# Protocolo de audio USB

## Preparación

- Comprobar el modelo del periférico y usar un adaptador USB-C OTG que admita datos. Anotar los ajustes iniciales de audio, OTG y depuración.
- Verificar localmente la versión de Android y de la aplicación de voz. Si se usa ADB, autorizar únicamente el equipo de diagnóstico.
- Con un solo puerto, el modo host USB puede impedir mantener ADB por cable. Usar diagnóstico local o depuración inalámbrica temporal en una red de confianza. Desactivarla al terminar.

## Comparación

1. Sin el A15, grabar cinco segundos de una frase de prueba sin información personal. Reproducirla y anotar claridad y volumen.
2. Activar OTG si es necesario y conectar el A15. Verificar que Android reconoce el dispositivo USB. Repetir la frase acercándose primero al teléfono y luego al periférico para identificar la entrada. Comprobar por separado de dónde sale el sonido.
3. Repetir en el modo de voz de ChatGPT. Hablar mientras el asistente responde y observar si hay eco, cortes o problemas para interrumpirlo.
4. Desconectar el periférico y comprobar que el teléfono recupera su propia ruta de audio. Reconectar y repetir la prueba tras reposo y reinicio.
5. Con un concentrador alimentado compatible, comprobar si la batería carga mientras siguen funcionando la entrada y la salida USB. Si falta el concentrador, dejar la prueba pendiente.

Si el dispositivo aparece pero el sonido sigue en el teléfono, revisar el enrutamiento de audio USB. Si ni siquiera aparece, comprobar OTG, cable y adaptador. El audio interno permite continuar la prueba conversacional por separado.
