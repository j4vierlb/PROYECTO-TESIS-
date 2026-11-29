# Recorrido físico de cierre en Redmi

**Plan original del 5 de noviembre de 2026. Seguimiento actualizado el 29/11.**
El plan inicial usaba el APK `1.0.0+5` y el computador en la misma red. La prueba
remota del 13 y 14/11 usó `1.0.0+6` contra el servidor HTTPS. La tabla siguiente
recoge la evidencia disponible y el seguimiento de las pruebas del APK `1.0.0+7`
del 26 y 28/11. La [preparación del 24/11](../android_servidor_2026-11-24/README.md)
identifica el APK; la [nueva sesión](../android_redmi_2026-11-26/README.md) y su
[revisión de videos](../android_redmi_2026-11-26/Revision_evidencias_2026-11-29.md)
conservan los resultados y sus límites.

Para una nueva ejecución, usar una visita sintética abierta y asignada al
técnico de prueba. Abrir la agenda y el croquis con conexión antes del ensayo
offline. La visita local del 05/11 queda como antecedente de esa fecha.

| ID | Comprobación | Resultado físico |
| --- | --- | --- |
| AND-01 | Abrir `/docs` desde el teléfono e iniciar sesión en el APK con el técnico de prueba. | Parcial para el caso completo. Ingreso técnico comprobado en RED-09 el 28/11. `/docs` remoto desde el Redmi no aparece en los archivos revisados. Login/logout manual del 26/11 reportado por Juan; video 14 sin recuperar. |
| AND-02 | Abrir agenda, seleccionar la visita QA y revisar estado y hora. | Pasó, comprobado en fotos y video: `QA Redmi 26-11-2026`, fecha 26/11, 17:00, Agendada, y apertura del detalle. Después Completada. [Agenda inicial](../android_redmi_2026-11-26/capturas/02_agenda_agendada_2207.jpeg) y [detalle](../android_redmi_2026-11-26/capturas/02_detalle_agendada_2214.jpeg). |
| AND-03 | Abrir croquis, verificar mapa y pin del cliente, y agregar una trampa. | Pasó en el APK 1.0.0+7: videos 9, 8 y 7 muestran mapa, pin y altas. Catálogo actualizado de plagas y subtítulos visibles. [Registro RED-08](../android_redmi_2026-11-26/Revision_evidencias_2026-11-29.md). Se conserva el antecedente del 14/11 debajo. |
| AND-04 | Tomar una foto de prueba, guardarla y comprobarla al reabrir el croquis. | Pasó. Video 8: Foto de T-03 guardada. Video 7: fotografía de T-04 offline. Videos 5 y 2: entrada al croquis y consulta de ambas fotos. API del 26/11 confirma dos fotos. [Reapertura](../android_redmi_2026-11-26/capturas/08_reapertura_fotos_t03_t04.png). |
| AND-05 | Cortar la conexión, comprobar «Sin conexión» y guardar una trampa o nota pendiente. | Pasó, comprobado en el video 7 del 26/11: modo avión, inicio de visita, alta, foto y nota; «Sin conexión · 4 cambios por enviar». [Video](../android_redmi_2026-11-26/videos/05_cuatro_cambios_offline.mp4). |
| AND-06 | Reconectar, comprobar que baja el contador de pendientes y que el cambio aparece una sola vez. | Parcial para el requisito completo. Video 6 acredita envío automático, cerca de 00:24 a 00:31, y desaparición de la franja. API antes/después acredita estado, nota, nueva T-04 y foto. Aplicación única y orden pendientes de logs. [Video](../android_redmi_2026-11-26/videos/06_sincronizacion_automatica.mp4). |
| WEB-FIS-01 | En Chrome del Redmi, abrir el panel remoto, revisar Agenda, Clientes, WhatsApp y Equipo, y comprobar que se pueden operar los controles. | Parcial, prueba física del 28/11: Chrome muestra Agenda y Equipo; se desactiva y reactiva al técnico. Clientes, WhatsApp y los demás controles no aparecen en los archivos revisados. [Revisión](../android_redmi_2026-11-26/Revision_evidencias_2026-11-29.md). |
| WEB-FIS-02 | Crear o editar un técnico de prueba en Equipo y revisar el formulario y la confirmación. | Alta/edición sin evidencia en los archivos revisados. La desactivación/reactivación desde Chrome del Redmi sí está comprobada el 28/11 y pertenece a RED-09. No sustituye este caso de alta/edición. |

Para cada fallo, anotar hora, versión, pantalla, acción, mensaje observado,
pasos de reproducción y si se repitió. Una captura puede acompañar el resultado
si muestra solo los datos sintéticos del ensayo. El acta de la empresa es un
registro separado de la prueba técnica de Juan.

## Seguimiento del 8 de noviembre de 2026

Juan indicó que realizará el recorrido posteriormente. Los resultados físicos
de AND-01 a AND-06 y WEB-FIS-01/02 siguen por registrar. La IP del computador
comprobada en esta fecha es `192.168.1.12`, que coincide con la compilación
`1.0.0+5`. La visita QA del 05/11 corresponde a esa fecha. Antes de la nueva
prueba, preparar una visita de prueba para el día elegido y confirmar el técnico
asignado. Comprobar la agenda con señal antes de cortar la conexión.

Para cada fila, registrar quién ejecutó, fecha/hora de Chile, versión del APK o
navegador, resultado observado y referencia a la captura. Utilizar Aprobado,
Falló o Bloqueado según lo observado. Mantener Por registrar hasta ejecutar.

| Evidencia | Dato por completar |
| --- | --- |
| APK instalado | Versión y hash del archivo utilizado |
| Agenda y croquis | Cliente/visita sintéticos y técnico de prueba |
| Foto | Confirmación de subida y de consulta tras reabrir |
| Offline | Pendientes antes/después y cantidad de registros tras sincronizar |
| Chrome del Redmi | URL, versión del navegador y captura de Agenda/Equipo |
| Fallos | Acción, mensaje, pasos y si se pudo repetir |

La comprobación contra el servidor tiene su
[plan y registro propios](validacion_servidor.md). Los estados de la tabla
anterior se actualizaron el 29/11 a partir de los antecedentes que siguen y de
la [revisión de nueve videos y tres fotos](../android_redmi_2026-11-26/Revision_evidencias_2026-11-29.md).
Falta recuperar dos videos del álbum y corroborar con Javier el orden y la
aplicación única de los cambios offline. La versión de Android sigue por indicar.

## Prueba con el servidor del 14 de noviembre de 2026

Juan usó el Redmi 15C con el APK `1.0.0+6` y la cuenta de prueba
`tecnico1@killbichos.cl`. La aplicación apuntaba a la API HTTPS de Kill Bichos.
El 13/11, Juan declaró que pudo iniciar sesión en el Redmi. En el servidor se
registró actividad de inicio de sesión y de agenda ese día. No se pudo asociar
esa actividad a un dispositivo concreto.
El 14/11, Juan creó una visita de prueba y abrió su croquis.

| Hora de Chile | Qué se observó | Evidencia |
| --- | --- | --- |
| 01:06 | El mapa muestra el pin rojo del cliente y dos marcadores de trampa. La franja dice «Sin conexión · 2 cambios por enviar». | Captura original del mapa, conservada localmente. |
| 01:07 | T-01 (cebadero) y T-02 (trampa de pegamento) aparecen confirmadas y con una foto de prueba cada una. Juan reportó haber recuperado la conexión. | [Trampas confirmadas con fotos](redmi_2026-11-14/01_trampas_confirmadas_con_fotos.jpeg). |
| 01:13 | Las dos trampas aparecen retiradas, conservan sus fotos y se ve el aviso «T-02 retirada». | [Trampas retiradas con fotos](redmi_2026-11-14/02_trampas_retiradas_con_fotos.jpeg). |
| 01:14 | El mapa muestra el pin rojo del cliente y los dos marcadores morados de las trampas retiradas. | Captura original del mapa, conservada localmente. |

El croquis del panel desplegado mostró T-01 y T-02 en estado **Retirada**.
Se abrió y cargó la foto de cada una desde el servidor. Javier corroboró en la
base y en los archivos las altas, las fotos y el estado retirado de ambas
trampas. [UUID y horas del servidor](validacion_servidor.md#registros-corroborados-por-javier-el-14-de-noviembre).

Juan declaró que agregó una trampa sin conexión y después se reconectó. La
captura de la 01:06 acredita los dos cambios pendientes en el Redmi. Tras el
reinicio del backend se perdieron los logs de peticiones de esa ventana. Quedó
sin verificar cuáles fueron las dos operaciones de la cola y si se aplicaron
una sola vez.

Las dos capturas del mapa muestran una ubicación precisa y se conservan
fuera del repositorio. Estas huellas identifican los originales recibidos.

| Captura | SHA-256 |
| --- | --- |
| 01:06 · Mapa y cola offline | `b581bbc995ead90f273d97dec0876677d031ef5e18951577763760f3129ad67f` |
| 01:14 · Mapa y trampas retiradas | `b1b9b37a49755ec22d3bbd393aa1438d71ed201fe8197a3341864075aaff42ff` |
