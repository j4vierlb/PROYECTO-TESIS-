# Revisión de las pruebas de Android del Redmi

**Actualización del 29 de noviembre de 2026.** Juan Francisco Bórquez ejecutó
las pruebas con un Xiaomi Redmi 15C y confirmó el APK `1.0.0+7`. El ensayo de
agenda, croquis y offline corresponde al **26/11**; la cuenta desactivada se
probó el **28/11**. El primer registro de revisión del 28/11 se conserva como
antecedente. Este documento reúne el estado actualizado de las evidencias.

## Archivos originales y copias para el repositorio

El álbum contiene **14 originales: 11 videos y 3 fotos**. Se han recuperado
**12 originales válidos: 9 videos y las 3 fotos**. Quedan dos videos sin
recuperar, de aproximadamente 19 y 12 segundos. WhatsApp muestra «No se pudo
guardar. Revisa la conexión de tu teléfono y vuelve a intentarlo». El reintento
del video 4 después de que Juan confirmó el Redmi conectado produjo el mismo
error. Los archivos vacíos de esos intentos se excluyen del conteo y de Git.

Cada descarga válida tiene un nombre único, numerado según su posición en el
álbum. Los originales se conservan fuera del repositorio. Se publican **9 copias
de video y 32 imágenes: 3 fotos originales y 29 fotogramas extraídos**. Los
fotogramas son derivados de los videos y no se cuentan como nuevos originales.

Las copias de video omiten audio y metadatos. Se ocultan con máscaras negras
la entrada de contraseña, contactos y conversaciones de otras cuentas, el
nombre de una red Wi-Fi y el mapa que muestra la ubicación actual del teléfono.
Se conservan el destino público de la prueba y los mensajes de resultado.
Los hashes SHA-256 y las transformaciones están en el
[manifiesto](manifest_evidencias.json). Las posiciones de tiempo que se citan
son segundos dentro del archivo original; no son horas de peticiones HTTP.

| Posición del álbum | Archivo original recuperado | Qué permite comprobar | Copia del repositorio |
| --- | --- | --- | --- |
| 1 | `01_cuenta_desactivada.mp4` | Desactivar/reactivar en Chrome y pérdida/recuperación de acceso. | [Cuenta desactivada](videos/09_cuenta_desactivada_redactado.mp4) |
| 2 | `02_galeria.mp4` | Croquis de una visita completada, mapa, pin y fotos. | [Consulta del croquis](videos/08_croquis_solo_consulta.mp4) |
| 3 | `03_galeria.jpeg` | Agenda a las 23:04, visita QA a las 17:00, Completada. | [Agenda final](capturas/02_agenda_1700_completada_2304.jpeg) |
| 4 | Sin recuperar; vista previa de 19 s. | La resolución del conflicto aún requiere su archivo. | Sin copia válida. |
| 5 | `05_conflicto.mp4` | Reapertura de fotos y preparación de una nota offline para el conflicto. | [Preparación del conflicto](videos/07_conflicto_preparacion_offline.mp4) |
| 6 | `06_sincronizacion.mp4` | Reconexión, envío automático y desaparición de la cola. | [Sincronización](videos/06_sincronizacion_automatica.mp4) |
| 7 | `07_galeria.mp4` | Cuatro cambios offline con contador y avisos de guardado local. | [Cuatro cambios offline](videos/05_cuatro_cambios_offline.mp4) |
| 8 | `08_galeria.mp4` | Altas con conexión, catálogo de plagas, opciones GPS/mapa, foto y notas. | [Altas y fotografía](videos/08_altas_foto_y_notas_con_red.mp4) |
| 9 | `09_galeria.mp4` | Croquis, pin rojo y alta inicial de T-01. | [Primera trampa](videos/08_primera_trampa_mapa.mp4) |
| 10 | `10_galeria.mp4` | Apertura de WhatsApp y del marcador con el número sintético. | [Marcador](videos/04_marcador_y_whatsapp.mp4) |
| 11 | `11_galeria.mp4` | Agenda, detalle y apertura de Google Maps en la vista de ruta. | [Navegación](videos/03_agenda_y_navegacion_maps.mp4) |
| 12 | `12_galeria.jpeg` | Detalle de visita: fecha 26/11, 17:00, Agendada, a las 22:14. | [Detalle inicial](capturas/02_detalle_agendada_2214.jpeg) |
| 13 | `13_galeria.jpeg` | Agenda: visita QA a las 17:00, Agendada, a las 22:07. | [Agenda inicial](capturas/02_agenda_agendada_2207.jpeg) |
| 14 | Sin recuperar; vista previa de 12 s. | El login/logout manual aún requiere su archivo. | Sin copia válida. |

## Agenda navegación y teléfono

**RED-02: pasó.** Las fotos originales y el video 11 muestran
`QA Redmi 26-11-2026`, **17:00**, **Agendada**, y su apertura en Detalle de visita.
El detalle identifica el **26/11/2026**, Plaza Ñuñoa y el número sintético
`+12025550126`. La captura posterior y el video 2 muestran el estado final
Completada. La actividad del servidor del 13/11 conserva su limitación histórica:
no se pudo asociar a un dispositivo concreto.

**RED-03: pasó la apertura de navegación.** El video 11 sale desde la visita y
abre Google Maps con origen «Tu ubicación», destino en Manuel de Salas 95,
Ñuñoa, y el panel **En automóvil**. Cerca de 00:20 muestra «Buscando la mejor
ruta». El video no acredita el cálculo final de distancia o duración. No se ve
una barra de URL: la ruta `/maps/dir/` se comprobó en
`app-movil/lib/utils/enlaces.dart`, función `urlNavegacion`, separadamente de
la observación de la interfaz. [Captura de la ruta](capturas/03_google_maps_ruta.png).

**RED-04: pasó la apertura del marcador.** En el video 10, aproximadamente
00:13–00:16, el marcador contiene `+1 202-555-0126`. No se realiza una llamada.
El mismo archivo muestra la apertura de WhatsApp con ese contacto sintético;
las listas de conversaciones personales se ocultan en la copia pública.
[Captura del marcador](capturas/04_marcador_numero_prueba.png).

## Croquis trampas plagas y fotografías

**RED-08: pasó la consulta y el alta de trampas en los recorridos grabados.**
El video 9 muestra el pin rojo del cliente y el alta de T-01 en el mapa.
El video 8 muestra nuevas altas, fotografía de prueba y el aviso «Foto de T-03
guardada». La captura de 00:12 de ese video muestra el catálogo actualizado:
Cebadero para roedores, trampa de pegamento, trampa de luz y Otro.
[Catálogo de plagas](capturas/08_catalogo_plagas.png).

El mismo video ofrece las opciones «Aquí, donde estoy parado» y «Marcarla en
el mapa»; el operador utiliza el mapa en el recorrido observado. Esto acredita
la presencia de la alternativa GPS, sin certificar una medición física de su
precisión. [Opciones de ubicación](capturas/08_opciones_gps_mapa.png).

El video 5 vuelve a abrir el croquis y carga las fotos de T-03 y T-04. El video
2 entra desde Agenda a la visita completada, muestra «Visita completada: este
croquis es solo de consulta», tres trampas retiradas y T-04 confirmada. Al volver
del mapa a Lista, se consultan las fotos de T-03 y T-04. Se ve el subtítulo
«Ubicación definida por el operador».
[Reapertura de fotos](capturas/08_reapertura_fotos_t03_t04.png) y
[consulta final](capturas/08_fotos_t03_t04.png).

## Cuatro cambios sin conexión y sincronización automática

**RED-05: pasó, comprobado visualmente.** El video 7, a las **22:53–22:54** del
teléfono, muestra la precarga del croquis, el modo avión y estos cambios:

| Secuencia del video 7 | Resultado visible | Referencia |
| --- | --- | --- |
| Inicio de la visita | En curso; «Sin conexión · 1 cambio por enviar». | [Un pendiente](capturas/05_inicio_visita_un_pendiente.png) |
| Alta de un cebadero en el mapa | Se incorpora la trampa nueva en el croquis, antes de abrir la cámara. | [Video de cuatro cambios](videos/05_cuatro_cambios_offline.mp4) |
| Fotografía de prueba | Cámara, confirmación y «Guardado en el teléfono. Se enviará cuando haya señal»; contador de 3 cambios. | [Foto pendiente](capturas/05_foto_offline_tres_pendientes.png) |
| Edición de notas | Se añade «Nota de Prueba Offline.» y el contador llega a 4 cambios. | [Cuatro pendientes](capturas/05_cuatro_pendientes_y_notas.png) |

La preparación anterior con conexión del video 8 usa el texto
`AND-SYNC-20261126-A`; el ensayo principal del video 7 usa el texto real
«Nota de Prueba Offline.». No se reemplaza ese texto por el marcador propuesto
en el guion inicial. El ensayo ejecutado tiene cuatro cambios, frente a los seis
del plan preliminar del 24/11.

**RED-06: pasó el envío automático y la consulta del estado final.** El video
6 comienza con cuatro pendientes. En sus primeros segundos se desactiva el
modo avión y se recupera conectividad. Cerca de **00:24** aparece «Enviando
cambios…»; cerca de **00:31** desaparece la franja. No se pulsa «Enviar ahora»
en ese intervalo. Juan reportó aproximadamente **20 s**; se conservan los
puntos de referencia del video porque desactivar modo avión y recuperar acceso
efectivo a internet no son el mismo instante.
[Inicio del envío](capturas/06_enviando_cambios.png) y
[cola finalizada](capturas/06_cola_finalizada.png).

Las consultas por API del 26/11, a las **22:55:51 y 22:58:22 de Chile**, están en
[antes_sincronizacion.json](antes_sincronizacion.json) y
[despues_sincronizacion.json](despues_sincronizacion.json). Acreditan el paso de
Agendada a En curso, la nota del ensayo, de tres a cuatro trampas y de una a dos
fotos. La nueva T-04 es `8bb416dd-d7b9-49d7-9173-e548ef0a7f9d`; su foto respondió
HTTP 200, `image/jpeg`, 351.656 bytes. Las horas de API y las del video se
relacionan como registros del ensayo, sin asumir relojes sincronizados al segundo.

**La aplicación única y el orden de las escrituras siguen pendientes de los
logs de Javier.** El resultado final y el contador no acreditan por sí solos
el número de peticiones o reintentos. Tampoco se ejecutó un corte de red a mitad
de un envío ya iniciado.

## Conflicto con una visita cerrada en el servidor

**RED-07: preparación y estado final respaldados; aviso pendiente de revisión.**
El video 5, a las **23:01**, carga las fotos, activa modo avión, edita las notas
añadiendo «Prueba de notas offline 3.» y termina con **un cambio pendiente**.
[Nota en cola](capturas/07_nota_conflicto_un_pendiente.png).

Se conservan las instantáneas [anterior al cierre](conflicto_antes_cierre.json),
[posterior al cierre](conflicto_visita_cerrada.json) y
[posterior a la reconexión](conflicto_despues_reconexion.json). El cierre se hizo
con `PATCH /panel/visitas/{id}` y respondió HTTP 200 a las **23:02:28**.
A las **23:05:11**, la API conservaba Completada y la nota anterior, sin el
añadido «Prueba de notas offline 3.». Los registros JSON originales se conservan
con los datos disponibles en el momento de su consulta.

Juan declaró que después pulsó Completar visita en modo avión y que al reconectar
apareció un aviso de que ya estaba terminada en el servidor. También confirmó
cero pendientes. El video 4 aún no se pudo recuperar para comprobar la secuencia
y el mensaje literal. El video 2 sí acredita el estado final Completada y el
croquis de consulta. No se marca el aviso como comprobado visualmente todavía.

## Cuenta desactivada y panel en Chrome del Redmi

**RED-09: pasó, comprobado en el video 1**, el **28/11, 23:03–23:04**. Chrome
muestra 28/11/2026 al comienzo. Equipo confirma desactivación del técnico, la
agenda de la app regresa al login, el ingreso se rechaza con «Usuario o clave
incorrectos», Equipo confirma reactivación y un nuevo ingreso permite consultar
la agenda. Juan declaró utilizar la contraseña correcta. El HTTP de las
peticiones todavía requiere los logs; no se deduce un 401 de la imagen.
[Video redactado](videos/09_cuenta_desactivada_redactado.mp4),
[rechazo](capturas/09_ingreso_rechazado.png),
[reactivación](capturas/09_equipo_reactivado.png) y
[nuevo ingreso](capturas/09_nuevo_ingreso_agenda.png).

**WEB-FIS-01 y SRV-07: parciales.** Hay prueba física de Agenda y Equipo en
Chrome del Redmi y de los controles de desactivar/reactivar. Clientes, WhatsApp
y los demás formularios del panel no aparecen en los archivos revisados.
**WEB-FIS-02 y SRV-06: alta/edición sin evidencia física nueva.** La prueba de
desactivar/reactivar está respaldada y se conserva como un alcance distinto.

## Pendientes concretos

- Recuperar los videos 4 y 14. RED-01 mantiene el login/logout manual reportado
  por Juan; la desactivación acredita un nuevo ingreso, pero no el logout manual.
- Confirmar con Javier orden, reintentos y aplicación única del offline y HTTP
  de cuenta desactivada; identificar el commit del backend desplegado.
- Registrar la versión de Android desde Ajustes. El APK y su configuración se
  identifican en la [preparación del 24/11](../android_servidor_2026-11-24/README.md).
- Pruebas restantes de Chrome, QR remoto SRV-12 y corte de señal durante un envío.

SRV-11 conserva **No aplica al despliegue evaluado**, porque SMTP no está
configurado. Las evidencias del iPhone y los resultados automatizados mantienen
sus propios entornos y fechas. Esta revisión no modificó código de la aplicación
ni ejecutó nuevas suites automatizadas.
