# Revisión de fotos y videos de Android

**Antecedente de la primera revisión.** El estado vigente se encuentra en la
[ampliación del 29/11](Revision_evidencias_2026-11-29.md). Los conteos y pendientes
que siguen corresponden a lo recuperado el 28/11 y conservan su fecha.

Revisión realizada el **28 de noviembre de 2026**, en la rama `juan`, de las
evidencias entregadas por Juan Francisco Bórquez desde su chat consigo mismo
en WhatsApp. Se recuperaron **dos videos y una foto** de un álbum de tres fotos
y once videos. Los otros once archivos todavía requieren recuperación: el
selector de guardado de WhatsApp dejó de aceptar la interacción automática.

Los originales recuperados se conservaron fuera del repositorio. Los archivos
publicados, sus tamaños, hashes SHA-256, máscaras y segundos de extracción
están en [manifest_evidencias.json](manifest_evidencias.json). Las copias de
video omiten audio y metadatos. El video de cuenta desactivada tiene máscaras
negras sobre la entrada de contraseña, el teclado y los contactos de otras
cuentas. Las capturas de resultados conservan los mensajes y ocultan los
campos o contactos indicados en el manifiesto. No se modificaron estados ni
mensajes de la aplicación.

## Cuenta desactivada y recuperación del acceso

**Resultado visual: pasó RED-09.** En Chrome del Redmi se desactiva la cuenta
de prueba `tecnico1@killbichos.cl`. Al volver a la app y actualizar la agenda,
la app regresa al login. El intento de ingreso es rechazado mientras la cuenta
está desactivada. Luego se reactiva desde Equipo y la app permite un nuevo
ingreso. El HTTP de las peticiones no se muestra en la grabación.

El panel de Chrome muestra **28/11/2026** al comienzo del video; la barra del
teléfono muestra **23:03 y 23:04** durante el recorrido. Esta ejecución es
posterior al ensayo offline del 26/11. Las horas del teléfono tienen precisión
de minuto; los segundos siguientes son posiciones dentro del archivo.

Video: [cuenta desactivada y nuevo ingreso](videos/09_cuenta_desactivada_redactado.mp4).

| Posición aproximada | Observación comprobada | Captura |
| --- | --- | --- |
| 00:05 | Agenda del panel en Chrome con fecha 28/11/2026. | [Fecha del panel](capturas/09_fecha_panel_28_noviembre.png) |
| 00:16 | Confirmación «Desactivar técnico», para Juan Técnico. | [Diálogo de desactivación](capturas/09_confirmacion_desactivar.png) |
| 00:20 | Equipo muestra «Técnico desactivado. Ya no puede iniciar sesión» y Juan Técnico Inactivo. | [Cuenta inactiva](capturas/09_equipo_inactivo.png) |
| 00:26–00:28 | La agenda de la app consulta y regresa a Iniciar sesión. | [Regreso al login](capturas/09_sesion_revocada_login.png) |
| 00:56 | El login muestra «Usuario o clave incorrectos». | [Ingreso rechazado](capturas/09_ingreso_rechazado.png) |
| 01:12 | Confirmación «Reactivar técnico». | [Diálogo de reactivación](capturas/09_confirmacion_reactivar.png) |
| 01:15 | Equipo muestra «Técnico reactivado» y Juan Técnico Activo. | [Cuenta activa](capturas/09_equipo_reactivado.png) |
| 01:32 | Después de ingresar nuevamente, la app muestra la agenda. | [Acceso recuperado](capturas/09_nuevo_ingreso_agenda.png) |

La agenda final está vacía para el día mostrado. La visita sintética del ensayo
offline corresponde al 26/11; la agenda de este video corresponde al 28/11.
El mensaje genérico de credenciales incorrectas coincide con la implementación
de autenticación, que busca operadores activos. Juan declaró que utilizó la
contraseña correcta. La evidencia visual acredita el rechazo y el ingreso
posterior; no permite certificar por sí sola el código HTTP 401.

## Visita completada y croquis de consulta

**Resultado visual: pasó la consulta de RED-08.** El segundo video muestra la
visita `QA Redmi 26-11-2026` a las **17:00**, en estado **Completada**. La barra
del teléfono cambia de **23:06 a 23:07**. La fecha de ejecución del 26/11
proviene del registro de la sesión y de lo comunicado por Juan; el archivo
exportado por WhatsApp el 28/11 no contiene una fecha de grabación verificable.

Video: [croquis de la visita completada](videos/08_croquis_solo_consulta.mp4).

| Posición aproximada | Observación comprobada | Captura |
| --- | --- | --- |
| 00:00 | Agenda con la visita sintética a las 17:00 y estado Completada. | [Foto de la agenda, 23:04](capturas/02_agenda_1700_completada_2304.jpeg) |
| 00:06 | Aviso «Visita completada: este croquis es solo de consulta». Lista con T-01, T-02 y T-03 retiradas; T-04 confirmada. | [Croquis de consulta](capturas/08_croquis_solo_consulta.png) |
| 00:10 | Mapa satelital y pin rojo del cliente, con nombre de la visita y dirección en Plaza Ñuñoa. | [Pin del cliente](capturas/08_mapa_pin_cliente.png) |
| 00:20 | Selección de T-04, Cebadero, Confirmada, y marcadores morados de trampas retiradas. | [T-04 en el mapa](capturas/08_mapa_trampa_t04.png) |
| 00:27 | La lista presenta las fotos de T-03 y T-04 al volver desde el mapa. | [Fotos consultadas](capturas/08_fotos_t03_t04.png) |

Las tarjetas muestran el subtítulo «Ubicación definida por el operador».
Este video acredita la consulta de trampas y fotos ya registradas. No muestra
la selección de plagas ni el formulario de alta. La comprobación de persistencia
del 26/11 está en [despues_sincronizacion.json](despues_sincronizacion.json):
cuatro trampas, dos fotos y nueva T-04 `8bb416dd-d7b9-49d7-9173-e548ef0a7f9d`.

## Alcance de los resultados y faltantes

| Caso | Respaldo disponible después de esta revisión |
| --- | --- |
| RED-01 | Cierre e inicio manual de sesión reportados por Juan el 26/11. La grabación de RED-09 acredita rechazo y nuevo ingreso; el logout manual aún requiere su archivo. |
| RED-02 | Agenda, nombre de visita, 17:00 y estado final Completada visibles. El estado inicial Agendada fue reportado por Juan y corroborado en la preparación del servidor. |
| RED-03 y RED-04 | Navegación y marcador reportados por Juan. Videos aún sin recuperar; no se certifica visualmente `/maps/dir/` ni `tel:` con estos tres archivos. |
| RED-05 | Juan reportó «Sin conexión · 4 cambios por enviar». La grabación correspondiente aún no se ha recuperado. |
| RED-06 | Envío automático en unos 20 s reportado por Juan y estado final corroborado por API. Grabación por recuperar y orden/aplicación única por revisar en los logs con Javier. |
| RED-07 | Aviso de visita ya terminada y resolución reportados por Juan; instantáneas del servidor conservadas. Falta revisar el video del conflicto. El video de RED-08 sí muestra el estado final Completada. |
| RED-08 | Mapa, pin, cuatro trampas, dos fotos y consulta de visita completada comprobados visualmente en el segundo video. |
| RED-09 | Desactivación, regreso al login, rechazo, reactivación y nuevo ingreso comprobados visualmente. HTTP 401 pendiente de logs. |
| WEB-FIS-01 y SRV-07 | Prueba física parcial: Chrome del Redmi muestra Agenda y Equipo; los controles de desactivar/reactivar funcionan. Clientes, WhatsApp y los demás formularios no aparecen en los archivos revisados. |
| WEB-FIS-02 y SRV-06 | Desactivar/reactivar comprobado. No se observan alta ni edición de técnicos en los tres archivos revisados. |

Falta identificar la versión de Android desde Ajustes y el commit del backend
desplegado. El APK `1.0.0+7`, su hash y su API HTTPS se identifican en la
[preparación del 24/11](../android_servidor_2026-11-24/README.md). Esta revisión
no ejecutó nuevas suites automatizadas ni modificó código de la aplicación.

SRV-11 conserva **No aplica al despliegue evaluado**, por SMTP no configurado.
El recorrido remoto del QR, SRV-12, y la pérdida de señal a mitad de un envío
requieren sus propias evidencias. Los resultados del iPhone se conservan
separados de los del Redmi.
