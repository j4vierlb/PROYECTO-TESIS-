# Pruebas de Android en Redmi 15C contra el servidor

**Registro iniciado el 26/11/2026 y actualizado el 29/11/2026, hora de Chile.**
Juan Francisco Bórquez ejecutó el recorrido en el Redmi con el APK `1.0.0+7`.
Se conservan resultados comunicados por Juan, evidencia visual y consultas de
API, indicando el alcance de cada fuente. La prueba de cuenta desactivada es
del 28/11; se distingue del ensayo offline del 26/11.

La [revisión de archivos](Revision_evidencias_2026-11-29.md) contiene el catálogo,
los tiempos de los videos y la explicación de cada resultado. La primera
[revisión del 28/11](Revision_evidencias_2026-11-28.md) se conserva como antecedente.

## Entorno y preparación

| Dato | Registro |
| --- | --- |
| Modelo | Xiaomi Redmi 15C. |
| Versión de Android | Por confirmar desde Ajustes del teléfono. |
| App instalada | `1.0.0+7`, confirmada por Juan el 26/11. |
| Código del APK | `aa648eb595f8be019ea480f4b6e7e4a8beab3690`. |
| Paquete y arquitectura | `com.killbichosia.app_movil`, `arm64-v8a`. |
| Variante | Release con firma de desarrollo. |
| SHA-256 del APK entregado | `cf18c16974ff4f5f0041ffa15fbf02750980f93a35124c04e0ee05d89cd3e08e`. |
| API compilada | `https://killbichos-api.duckdns.org`. |
| Panel de comprobación | `https://killbichos-panel.duckdns.org/`. |
| Cuenta técnica | `tecnico1@killbichos.cl`, cuenta de prueba habitual. |
| Cliente de prueba | `QA Redmi 26-11-2026`, datos sintéticos y ubicación pública de referencia en Plaza Ñuñoa. |
| Visita | `947e4a44-71d9-42b7-9144-7996a25d4200`, 26/11/2026 a las 17:00, inicialmente Agendada. |
| Commit del backend | Por confirmar con Javier; `/health` no informa el commit. |
| Rama e identidad Git | `juan`; `juborquez`, `ju.borquezb@duocuc.cl`. |

La [preparación del 24/11](../android_servidor_2026-11-24/README.md) identifica
compilación, firma y **205/205 pruebas Flutter** de ese día. Son resultados
separados del recorrido físico. La revisión de medios no ejecutó suites nuevas.

Desde el computador se comprobó HTTP 200 del panel y de `/health`, que respondió
`{"status":"ok"}`, y que el bundle publicado usa la misma API HTTPS que el APK.
[Disponibilidad y hash del bundle](disponibilidad_https.json).

Juan pidió crear una visita para el día del ensayo. Se creó por API, asignada
al técnico de prueba, a las 17:00, dentro del horario configurado y antes de la
hora de ejecución. Se consultó su persistencia en `GET /panel/visitas`.
[Datos de la visita](visita_prueba.json). Las fotos y los videos muestran la
misma fecha, hora y estado inicial en el teléfono.

## Casos ejecutados

Las horas siguientes son las de la barra del teléfono, con precisión de minuto.
Las marcas `00:24`, por ejemplo, son posiciones dentro de un video. Los códigos
HTTP solo se atribuyen a las consultas que los registraron, no a imágenes de la UI.

| Caso | Comprobación | Resultado y alcance | Hora del teléfono | Evidencia |
| --- | --- | --- | --- | --- |
| RED-01 | Login y logout manual como técnico. | Pasó según Juan el 26/11. La pérdida y recuperación de acceso se ve en RED-09, pero falta el video 14 para revisar el logout manual. | Hora de ejecución por comprobar en ese video. | [RED-09](videos/09_cuenta_desactivada_redactado.mp4); archivo específico pendiente. |
| RED-02 | Visitas asignadas del día, detalle, fecha, estado y hora. | Pasó, comprobado visualmente: visita QA del 26/11 a las 17:00, Agendada; apertura del detalle. Después se registra Completada. | 22:07, 22:14 y 22:31 para la consulta inicial; 23:04–23:07 para el estado final. | [Agenda inicial](capturas/02_agenda_agendada_2207.jpeg), [detalle](capturas/02_detalle_agendada_2214.jpeg), [video](videos/03_agenda_y_navegacion_maps.mp4), [agenda final](capturas/02_agenda_1700_completada_2304.jpeg). |
| RED-03 | Abrir navegación desde la visita. | Pasó la apertura de Google Maps con origen, destino público y panel En automóvil. El video muestra búsqueda de ruta, sin acreditar su cálculo final. La URL `/maps/dir/` se verificó en el código, no en una barra de URL del video. | 22:31. | [Video](videos/03_agenda_y_navegacion_maps.mp4) y [ruta con ubicación actual oculta](capturas/03_google_maps_ruta.png). |
| RED-04 | Abrir marcador del cliente. | Pasó, comprobado visualmente: marcador con `+1 202-555-0126`. Se abre además WhatsApp con el número sintético. No se realiza una llamada. | 22:46. | [Video](videos/04_marcador_y_whatsapp.mp4) y [marcador](capturas/04_marcador_numero_prueba.png). |
| RED-05 | Precargar croquis, activar modo avión y hacer cuatro cambios. | Pasó, comprobado visualmente: iniciar visita, agregar cebadero, foto y nota; cola de cuatro cambios y guardado local. | 22:53–22:54. | [Video](videos/05_cuatro_cambios_offline.mp4), [foto en cola](capturas/05_foto_offline_tres_pendientes.png), [cuatro pendientes](capturas/05_cuatro_pendientes_y_notas.png). |
| RED-06 | Reconectar y observar envío automático y estado final. | Pasó el envío automático: cerca de 00:24 aparece Enviando cambios; cerca de 00:31 desaparece la franja. Juan reportó unos 20 s. API confirma estado, nota, nueva T-04 y foto. Orden y aplicación única pendientes de logs. | 22:56–22:57. Consulta posterior de API a las 22:58:22. | [Video](videos/06_sincronizacion_automatica.mp4), [enviando](capturas/06_enviando_cambios.png), [cola finalizada](capturas/06_cola_finalizada.png), [JSON posterior](despues_sincronizacion.json). |
| RED-07 | Editar offline y cerrar la visita en el servidor antes de reconectar. | Preparación y resultado final respaldados. El video 5 termina con una nota y un pendiente. Cierre por API y conservación de la nota previa registrados. Aviso y cero pendientes reportados por Juan; el video 4 aún no se pudo recuperar. | Preparación a las 23:01; cierre del servidor a las 23:02:28; consulta posterior a las 23:05:11. | [Preparación](videos/07_conflicto_preparacion_offline.mp4), [nota pendiente](capturas/07_nota_conflicto_un_pendiente.png), JSON del conflicto y [croquis final](videos/08_croquis_solo_consulta.mp4). |
| RED-08 | Mapa, pin, trampas, catálogo de plagas, fotos y reapertura. | Pasó, comprobado visualmente: alta de trampas, catálogo actualizado, fotografía guardada, reapertura con fotos y croquis de consulta al completar. La opción GPS aparece, pero el recorrido usa el mapa y no certifica precisión GPS. | 22:47–22:52; reapertura a las 23:01; consulta final a las 23:06–23:07. | [Primera trampa](videos/08_primera_trampa_mapa.mp4), [altas y foto](videos/08_altas_foto_y_notas_con_red.mp4), [catálogo](capturas/08_catalogo_plagas.png), [reapertura](capturas/08_reapertura_fotos_t03_t04.png), [consulta final](videos/08_croquis_solo_consulta.mp4). |
| RED-09 | Desactivar, perder acceso, rechazar ingreso, reactivar e ingresar otra vez. | Pasó, comprobado en video: Equipo confirma ambas acciones; agenda vuelve al login, se rechaza con Usuario o clave incorrectos y se permite el nuevo ingreso. El HTTP de esas peticiones requiere logs. | 28/11, 23:03–23:04. Fecha visible en Chrome al comienzo. | [Video redactado](videos/09_cuenta_desactivada_redactado.mp4), [rechazo](capturas/09_ingreso_rechazado.png), [cuenta activa](capturas/09_equipo_reactivado.png), [nuevo ingreso](capturas/09_nuevo_ingreso_agenda.png). |

## Comparación del servidor antes y después del offline

| Registro | Resultado observado |
| --- | --- |
| [Antes de reconectar](antes_sincronizacion.json), 26/11 a las 22:55:51 | Agendada, tres trampas y una foto. Se conservaron sus UUID como referencia. |
| [Después de sincronizar](despues_sincronizacion.json), 22:58:22 | En curso, nota con «Nota de Prueba Offline.», cuatro trampas y dos fotos. Nueva T-04, `8bb416dd-d7b9-49d7-9173-e548ef0a7f9d`. Foto HTTP 200, JPEG, 351.656 bytes. |
| [Antes del cierre](conflicto_antes_cierre.json), 23:02:26 | En curso; nota previa terminada en «Nota de prueba offline 2.». |
| [Cierre por API del panel](conflicto_visita_cerrada.json), 23:02:28 | `PATCH /panel/visitas/{id}` respondió HTTP 200 y la visita quedó Completada. |
| [Después de reconectar](conflicto_despues_reconexion.json), 23:05:11 | Completada; nota previa conservada, cuatro trampas y dos fotos. El añadido offline «Prueba de notas offline 3.» no aparece. |

El video 7 acredita cuatro cambios en este orden local: iniciar visita, alta,
foto y nota. La escritura final coincide con los datos de API. Las consultas
no registran todas las peticiones de envío: para afirmar aplicación única,
orden del servidor y reintentos se necesitan los logs de Javier relacionados
con el UUID de visita y la ventana del ensayo. No se da por sincronizados al
segundo el reloj del teléfono y el de las consultas.

El guion preliminar del 24/11 proponía seis cambios y los marcadores
`AND-SYNC-20261126-A` y `AND-CONF-20261126-A`. El video 8 muestra el primero en
una preparación con red; el ensayo principal grabado usa cuatro cambios y la
nota «Nota de Prueba Offline.». Para el conflicto, el video 5 usa «Prueba de
notas offline 3.». Se registran las acciones y textos reales.

Juan informó que después pulsó Completar visita offline y vio un aviso de que
el servidor ya la había terminado. El video de esa resolución aún no se pudo
recuperar; su texto literal y secuencia siguen por revisar. El estado final sí
está documentado por API y por el video 2 del croquis completado.

## Evidencias e integridad

Se recuperaron 12 de 14 originales: **9 videos y 3 fotos**. Los archivos del
repo son **9 videos y 32 imágenes**, compuestas por las tres fotos y 29
fotogramas derivados. Cada original tiene un nombre único y un hash en el
[manifiesto](manifest_evidencias.json). Los originales con datos personales se
conservan fuera del repositorio; las copias ocultan contraseña, conversaciones
y ubicación actual del teléfono. Los videos omiten audio.

La [verificación de integridad](verificacion_integridad.json) comprueba enlaces,
hashes, formatos y decodificación de los videos. No se incluyen `.env`, tokens,
claves ni el APK en esta evidencia. No se modificó código para hacer pasar casos.

## Pendientes y límites

- Recuperar los videos 4 y 14, de 19 y 12 s, y revisar aviso de conflicto y logout.
- Corroborar con Javier el orden, los reintentos y la aplicación única de las
  escrituras offline; confirmar HTTP de cuenta desactivada y commit del backend.
- Registrar la versión de Android del Redmi.
- Completar Chrome del Redmi: hay prueba de Agenda/Equipo y desactivar/reactivar,
  sin evidencia nueva de Clientes, WhatsApp ni alta/edición de técnicos.
- Ejecutar corte de señal durante un envío y el QR remoto SRV-12.

SRV-11 es **No aplica al despliegue evaluado** porque SMTP no está configurado.
Los resultados del 13 y 14/11 mantienen su versión y fecha en la
[bitácora anterior](../cierre_fase2_2026-11-05/recorrido_redmi.md). Las evidencias
del iPhone se conservan separadas de las del Redmi.
