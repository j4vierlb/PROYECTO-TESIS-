# Preparación de la prueba Android contra el servidor

**24 de noviembre de 2026, hora de Chile.** Juan tiene disponible el Redmi 15C.
Javier revisará los registros del servidor después del recorrido. Los resultados
físicos de esta sesión están por registrar. La corroboración del servidor se
completa cuando Javier entregue los logs y consulte los datos de la visita.

La evidencia histórica se conserva en el [recorrido del Redmi](../cierre_fase2_2026-11-05/recorrido_redmi.md)
y en [validación del servidor](../cierre_fase2_2026-11-05/validacion_servidor.md).

## Entorno y versión

| Dato | Valor |
| --- | --- |
| Código compartido | `aa648eb`, `origin/main` integrado en `juan` |
| Teléfono | Xiaomi Redmi 15C de Juan |
| API | `https://killbichos-api.duckdns.org` |
| Panel | `https://killbichos-panel.duckdns.org` |
| Técnico de prueba | `tecnico1@killbichos.cl` |
| Versión de la app | `1.0.0+7`, `versionCode=7`, paquete `com.killbichosia.app_movil`. |
| Variante y arquitectura | Release para `arm64-v8a`, firmada con el certificado de desarrollo habitual. |
| API y Maps en el APK | URL HTTPS comprobada dentro del binario; clave Android presente en el manifiesto; `MAPS_ENABLED=true` al compilar. |
| Firma | Coincide con la de `1.0.0+6`; el APK puede instalarse como actualización. |
| SHA-256 del APK | `cf18c16974ff4f5f0041ffa15fbf02750980f93a35124c04e0ee05d89cd3e08e` |
| Archivo entregado | `KillBichos-Android-Servidor-1.0.0+7.apk`, Escritorio de Juan, 20.019.823 bytes. |
| Pruebas automatizadas | 205/205 de Flutter aprobadas. [Log de la ejecución](flutter_tests.log). |
| Commit realmente desplegado en el servidor | Por confirmar con Javier. |
| Datos de la visita y UUID | Por registrar antes de activar el modo avión. |

El código de este corte incluye la selección de las plagas reales de la empresa
en la propuesta IA y el subtítulo de cada tipo de trampa. Su presentación en
el Redmi requiere la comprobación física de esta sesión.

La compilación terminó correctamente. Se conservaron avisos de compatibilidad
futura de Kotlin, versión XML del SDK y una API obsoleta de geolocator. Los
metadatos y el resultado de la verificación del APK están en [apk.json](apk.json).
La suite de Flutter usa servidores y almacenamiento simulados para los casos
offline. El resultado de la prueba real se consigna al ejecutar el recorrido.

El panel y `/health` respondieron HTTP 200 desde el PC el 24/11 a las 21:15 de
Chile, `2026-11-25T00:15:06Z`. La API devolvió `{"status":"ok"}`.

## Preparación del Redmi

1. Instalar el APK nuevo como actualización y confirmar que se abre la cuenta
   habitual. Registrar versión y hash del archivo entregado.
2. Crear desde el panel una visita sintética abierta y asignada al técnico.
   Puede figurar en Hoy o Próximas. Registrar el UUID de la visita, su hora y
   su estado inicial `agendada`.
3. Abrir la visita y el croquis con conexión. Confirmar que comienza sin trampas
   y que el contador de pendientes está en cero. Fotografiar solo un objeto de
   prueba. Registrar si se tarda hasta 15 segundos en abrir datos sin señal.
4. Con señal, abrir la selección de tipo de trampa y comprobar sus subtítulos.
   Abrir el formulario IA y comprobar las plagas disponibles. Cerrar ambos
   formularios sin guardar para mantener el croquis vacío antes del ensayo.
5. Activar modo avión y comprobar que Wi-Fi y datos móviles están apagados.

## Seis cambios sin conexión

Seguir este orden y registrar la hora de Chile de cada acción. Los números de
la tabla identifican las acciones del ensayo. Las peticiones indicadas son las
escrituras esperadas cuando la conexión vuelva.

| Paso | Acción en el Redmi | Pendientes esperados | Escritura esperada al sincronizar |
| --- | --- | --- | --- |
| OFF-A01 | Pulsar Iniciar visita. | 1 | `PATCH /visitas/{visita_id}` con estado `en_curso`. |
| OFF-A02 | Agregar un cebadero tocando el mapa precargado. | 2 | `POST /croquis/{visita_id}/dispositivos`. |
| OFF-A03 | Tomar y guardar una foto de prueba del cebadero. | 3 | `POST /dispositivos-trampa/{trampa_1_id}/foto`. |
| OFF-A04 | Volver al detalle y guardar la nota `AND-OFF-20261124-A`. | 4 | `PATCH /visitas/{visita_id}` para las notas. |
| OFF-A05 | Volver al croquis y agregar una trampa de pegamento. | 5 | `POST /croquis/{visita_id}/dispositivos`. |
| OFF-A06 | Volver al detalle y pulsar Completar visita. | 6 | `PATCH /visitas/{visita_id}` con estado `completada`. |

Si un paso falla o el contador no coincide, registrar el mensaje, la hora y el
contador real antes de continuar. Si completar queda bloqueado por una foto
pendiente, registrar ese resultado y conservar el envío para investigar el fallo.
El mapa satelital puede depender de las imágenes que quedaron en caché al abrirlo.

Guardar una captura con **6 cambios por enviar**, la visita y la hora. Recuperar
la conexión y registrar la hora. La app intenta enviar automáticamente cada
20 segundos y al volver a primer plano. Si aún quedan pendientes, pulsar
**Enviar ahora** y registrar también esa hora.

Al finalizar, comprobar el contador en cero. Reabrir la visita y el croquis con
conexión. Se esperan una visita completada con la nota del ensayo, dos trampas
y una foto en el cebadero. Esperar al menos 40 segundos, volver a la app y
comprobar que no aparecen altas o envíos adicionales.

## Comprobación posterior de Javier

Guardar los logs del backend antes de recrear el contenedor. Este es el comando
desde la raíz del repositorio del servidor para conservar las últimas dos horas
de la sesión. Ajustar el período si la revisión ocurre más tarde.

```bash
mkdir -p ~/evidencias_android_20261124
docker compose logs --no-color --timestamps --since 2h backend > ~/evidencias_android_20261124/backend.log
git rev-parse HEAD > ~/evidencias_android_20261124/commit.txt
```

Registrar además el commit de la imagen del backend si difiere del checkout.
Conservar el original del log y extraer para el informe la ventana de esta
prueba y los UUID de sus registros sintéticos.

Javier debe comprobar los siguientes resultados.

- Las seis escrituras exitosas, sus horas UTC y códigos HTTP, en el orden del
  ensayo. Los `GET` de lectura que hace la sincronización se cuentan aparte.
- Dos altas de trampa, una subida de foto y tres actualizaciones de la visita.
  Si aparecen reintentos, registrar su cantidad y respuesta HTTP.
- En la base, exactamente las dos trampas nuevas esperadas en este croquis,
  la nota del ensayo y la visita completada. Corroborar el archivo de la foto
  y asociar los dos UUID de trampa con los pasos OFF-A02 y OFF-A05.
- Durante los 40 segundos posteriores, ausencia de nuevas escrituras del
  ensayo después de vaciarse la cola.

El acceso HTTP habitual registra método, ruta, código y hora. Puede no incluir
el cuerpo de los tres `PATCH`. Consignar esa limitación si impide asociar el
contenido exacto de una actualización con su petición. Si los logs se pierden,
la aplicación única y el orden siguen sin comprobarse en esta sesión.

## Panel en Chrome y WhatsApp

| Caso | Recorrido físico | Resultado |
| --- | --- | --- |
| WEB-FIS-01 / SRV-07 | Abrir el panel HTTPS en Chrome del Redmi. Entrar, navegar por Agenda, Clientes, WhatsApp y Equipo, y usar sus controles. Registrar versión de Chrome y capturas. | Por ejecutar. |
| WEB-FIS-02 / SRV-06 | Crear o editar un técnico sintético, comprobar confirmación y persistencia al recargar. Para SRV-06, registrar también desactivación y reactivación. | Por ejecutar. |
| SRV-12 | Abrir el QR o el botón de WhatsApp de la portada remota. Enviar el mensaje de unión que muestre y conversar con el agente. Registrar hora, respuesta y, con Javier, mensajes y avisos del servidor. | Por ejecutar. |
| SRV-11 | Restablecimiento de contraseña con entrega real por correo. | No aplica a este despliegue. Javier informó que SMTP no está configurado. |

## Pérdida de señal y conflicto con el panel

Hacer cada caso en una visita sintética distinta de la prueba principal.

| Caso | Preparación y acción | Qué registrar | Estado |
| --- | --- | --- | --- |
| OFF-A07 | Dejar cambios en cola, recuperar señal y cortarla durante el envío, por ejemplo mientras sube una foto de prueba. Recuperar la conexión de nuevo. | Qué petición estaba en curso, pendientes conservados, reintentos, estado final y ausencia o presencia de duplicados. Si todos los envíos terminan antes del corte, anotar que no se reprodujo la interrupción. | Pendiente de prueba física. |
| OFF-A08 | Precargar una visita abierta. Sin señal en el Redmi, guardar una nota. Completar esa visita desde el panel. Reconectar el teléfono y enviar. | Aviso de conflicto, descarte del cambio rechazado, estado completado del servidor y conservación de su nota previa. | Pendiente de prueba física. |

## Registro de la ejecución

| Dato | Resultado |
| --- | --- |
| Fecha y hora de inicio de Chile / UTC | Por registrar. |
| UUID de visita y croquis | Por registrar. |
| Foto y captura de los seis pendientes | Por registrar. |
| Hora de reconexión y de Enviar ahora | Por registrar. |
| Contador final y estado al reabrir | Por registrar. |
| UUID de cebadero y trampa de pegamento | Por registrar. |
| Logs exportados y consulta de Javier | Por registrar. |
| Revisión de plagas y subtítulos en el Redmi | Por registrar. |
| Incidencias | Por registrar al ejecutar. |

Las pruebas automatizadas se registran con su log y su fecha. Los resultados
físicos se completan a partir de lo observado por Juan. La comprobación de las
escrituras en el servidor queda sujeta a los registros que revise Javier.
