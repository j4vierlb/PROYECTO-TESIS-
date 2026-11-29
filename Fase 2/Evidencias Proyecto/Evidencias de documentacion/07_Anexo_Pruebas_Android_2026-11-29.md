# Resultados de las pruebas físicas de Android

**Actualizado el 29/11/2026. Responsable: Juan Francisco Bórquez.** Este anexo
complementa el [plan de pruebas 07](07_Plan_de_Pruebas_y_Evidencias.docx) con los
resultados del Redmi 15C usando el APK `1.0.0+7` contra la API HTTPS del servidor.
Las pruebas del 26/11 y la cuenta desactivada del 28/11 se registran separadas
de los cortes automatizados del 05/11 y del 24/11.

Estos resultados también se incorporaron al Word 07 el 29/11, en las secciones
9 y 10, y al informe de cierre 10. El anexo conserva las referencias detalladas
por caso; no representa una corrida adicional de pruebas.

| ID del plan | Resultado actualizado | Evidencia y límite |
| --- | --- | --- |
| AND-01 | Ingreso técnico respaldado por video. Caso parcial por falta de apertura documentada de `/docs` remoto desde el Redmi. | RED-09 muestra el ingreso después de reactivar. Login/logout manual del 26/11 reportado por Juan; video específico aún sin recuperar. |
| AND-02 | Pasó. Agenda y detalle de visita QA del 26/11, 17:00, Agendada; después Completada. | Fotos originales y video 11. |
| AND-03 | Pasó. Mapa, pin rojo y altas de trampas con el APK nuevo. | Videos 9, 8 y 7; estado final y UUID de T-04 en API. |
| AND-04 | Pasó. Foto de prueba guardada y consultada al volver a abrir el croquis. | Video 8: Foto de T-03 guardada. Video 7: foto de T-04 offline. Videos 5 y 2: reapertura con ambas fotos. API confirma dos fotos. |
| AND-05 | Pasó. Modo avión y cuatro cambios en cola, con avisos de guardado local. | Video 7: iniciar visita, agregar cebadero, foto y nota. |
| AND-06 | Pasó el envío automático y persistencia. Parcial para el requisito completo de aplicación única y orden. | Video 6: Enviando cambios cerca de 00:24, sin franja cerca de 00:31. API antes/después confirma estado, nota, T-04 y foto. Logs de Javier pendientes. |
| WEB-FIS-01 | Parcial. Chrome del Redmi muestra Agenda y Equipo y permite desactivar/reactivar. | Video 1, 28/11. Clientes, WhatsApp y demás formularios requieren su propia evidencia. |
| WEB-FIS-02 | Alta y edición sin evidencia física nueva. Desactivar/reactivar sí está respaldado. | Se mantiene el alcance concreto de este caso; no se sustituye alta/edición por revocación. |

Se agregan los casos RED-03 y RED-04 para apertura de Google Maps en la vista
de ruta y del marcador con número sintético. RED-08 acredita catálogo actualizado
de plagas, opciones GPS/mapa y subtítulos de trampas. El recorrido utiliza el
mapa y no mide precisión GPS. RED-09 acredita revocación y recuperación del acceso
en la interfaz; su HTTP requiere los logs del backend.

El conflicto RED-07 tiene nota offline en cola, cierre por API y estado final
Completada documentados. El aviso de conflicto y cero pendientes fueron
reportados por Juan; falta recuperar el video 4 para revisarlos visualmente.
La pérdida de señal durante un envío ya iniciado todavía no fue ejecutada.

SRV-11 es **No aplica al despliegue evaluado** por SMTP no configurado. SRV-12
requiere prueba propia del QR remoto. La versión de Android y el commit exacto
del backend están por confirmar. Los resultados físicos no certifican por sí
solos orden, reintentos ni aplicación única de peticiones.

El [registro detallado](../pruebas/android_redmi_2026-11-26/README.md), la
[revisión de archivos y tiempos](../pruebas/android_redmi_2026-11-26/Revision_evidencias_2026-11-29.md)
y el [manifiesto de integridad](../pruebas/android_redmi_2026-11-26/manifest_evidencias.json)
permiten revisar los resultados. Se recuperaron 12 originales válidos de 14:
9 videos y 3 fotos. El repositorio incluye 9 copias de video y 32 imágenes,
compuestas por 3 fotos y 29 fotogramas derivados. Dos videos siguen sin poder
descargarse de WhatsApp. Las copias omiten audio y ocultan contraseña, contactos
y ubicación actual del teléfono.
