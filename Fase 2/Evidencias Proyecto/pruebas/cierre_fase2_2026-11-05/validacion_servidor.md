# Comprobación del panel y Android contra el servidor

**Plan preparado el 8 de noviembre de 2026. Seguimiento al 29/11.** Las URL
del servidor ya se conocen. Se incorporan a la tabla los resultados disponibles
del 13 y 14/11 y la comprobación pública de disponibilidad del 24/11. El nuevo
APK se identifica en la [preparación del 24/11](../android_servidor_2026-11-24/README.md).
Los resultados del 26 y 28/11 están en la [nueva sesión](../android_redmi_2026-11-26/README.md)
y en la [revisión de evidencias](../android_redmi_2026-11-26/Revision_evidencias_2026-11-29.md).

## Datos de la ejecución

| Dato | Último dato registrado |
| --- | --- |
| URL pública del panel | `https://killbichos-panel.duckdns.org` |
| URL pública de la API | `https://killbichos-api.duckdns.org` |
| Commit desplegado | Pendiente de confirmar por Javier. `/health` no informa el commit. |
| Versión y hash del APK usado el 13 y 14/11 | `1.0.0+6`; hash consignado en la sección de esa prueba. La nueva compilación se identifica en la sesión del 24/11. |
| APK usado en las nuevas pruebas | `1.0.0+7`, confirmado por Juan. SHA-256 `cf18c16974ff4f5f0041ffa15fbf02750980f93a35124c04e0ee05d89cd3e08e`; configuración de API y firma verificadas el 24/11. |
| Dispositivo | Redmi 15C |
| Navegadores | Chrome del Redmi y navegador de escritorio |
| Cuentas | Técnico de prueba `tecnico1@killbichos.cl`; para el panel, cuenta administrativa de prueba. |
| Ejecuciones | Juan en el Redmi, 13, 14 y 26/11; cuenta desactivada y Chrome del Redmi el 28/11. Consultas del servidor el 14 y 26/11. Primera revisión el 28/11 y ampliación a nueve videos y tres fotos el 29/11. |

El APK local `1.0.0+5` utilizaba `http://192.168.1.12:8000`. El APK `1.0.0+6`
ya apuntaba al servidor HTTPS. Antes de actualizar, revisar los pendientes del
teléfono. Registrar versión, firma y hash de cada APK usado en la nueva prueba.

## Seguimiento de los casos

| ID | Acción | Resultado esperado | Resultado registrado al 29/11 |
| --- | --- | --- | --- |
| SRV-01 | Abrir portada y `/health` en las URL confirmadas. | Servicios accesibles y versión identificada. | Parcial. PC, 24/11 a las 21:15 de Chile: portada HTTP 200 y API HTTP 200 con `status=ok`. Commit desplegado por confirmar. |
| SRV-02 | Iniciar sesión en el panel, recargar, volver a portada y entrar de nuevo. | Acceso correcto y sesión conservada. | Pendiente de ejecutar el recorrido completo en el panel remoto. |
| SRV-03 | Filtrar agenda y crear una visita sintética con técnico y otra Sin asignar. | Día/hora de Chile, validaciones y persistencia correctos. | Parcial. La visita del 14/11 está corroborada. Faltan los dos escenarios de asignación y el registro de filtros, hora y recarga. |
| SRV-04 | Crear un cliente con dirección completa y comprobar recuperación de una ubicación pendiente. | Punto confirmado o aviso pendiente; reintento al corregir. | Pendiente de prueba documentada en el servidor. |
| SRV-05 | Consultar croquis y una foto desde el panel. | Mapa o aviso comprensible, lista de trampas y foto autorizada. | Consulta de croquis y fotos verificada el 14/11 en el panel remoto. T-01 y T-02 estaban retiradas y ambas fotos cargaron desde el servidor. |
| SRV-06 | Crear y editar un técnico sintético; desactivar y reactivar. | Acceso y datos acordes con las reglas de Equipo. | Parcial. Video del 28/11: desactivar y reactivar al técnico desde Equipo, rechazo del ingreso mientras está inactivo y nuevo ingreso al reactivarlo. Alta/edición remotas todavía sin evidencia. [RED-09](../android_redmi_2026-11-26/README.md). |
| SRV-07 | Abrir el panel en Chrome del Redmi y operar los mismos formularios. | Controles accesibles y resultado persistente. Guardar captura. | Parcial. Chrome del Redmi muestra Agenda y Equipo el 28/11. Desactivar/reactivar funciona y modifica el acceso en la app. No se acreditan Clientes, WhatsApp ni los formularios restantes. [Capturas](../android_redmi_2026-11-26/Revision_evidencias_2026-11-29.md). |
| SRV-08 | Instalar APK remoto e ingresar con un técnico de prueba. | Agenda del servidor para esa cuenta. | Ingreso tras reactivar comprobado en el video del 28/11. APK 1.0.0+7 confirmado por Juan y API HTTPS compilada verificada el 24/11. Fotos y video del 26/11 muestran visita QA a las 17:00, Agendada, detalle y estado final Completada. Se conserva la limitación de atribución del 13/11. |
| SRV-09 | Abrir croquis, agregar trampa y tomar foto en la app. | Registro y foto visibles al volver a consultar. | Verificado con los videos recuperados al 29/11: altas, catálogo de plagas, fotografía, aviso de guardado y reapertura con fotos. API del 26/11 acredita cuatro trampas y dos fotos, con nueva T-04. Consulta final de visita completada respaldada. [RED-08](../android_redmi_2026-11-26/README.md). Antecedente del 14/11 conservado debajo. |
| SRV-10 | Precargar agenda/croquis, cortar red, registrar cambio y reconectar. | Cola visible y sincronización de una sola operación por cambio. | Parcial para aplicación única/orden. Videos del 26/11: cuatro cambios offline y envío automático; Enviando cambios cerca de 00:24, franja ausente cerca de 00:31. API confirma estado, nota, T-04 y foto. Conflicto: preparación y estado final respaldados, aviso reportado por Juan y video 4 sin recuperar. Logs pendientes. [Registro](../android_redmi_2026-11-26/README.md). |
| SRV-11 | Recuperar contraseña de una cuenta de prueba con correo accesible. | Enlace al panel público y nueva clave confirmada, si SMTP está habilitado. | No aplica al despliegue evaluado. SMTP no configurado, según el estado informado por Javier el 24/11. La entrega real por correo queda fuera de esta ejecución. |
| SRV-12 | Abrir QR y revisar conversación y avisos aplicables de WhatsApp. | Webhook del servidor, conversación y estado de entrega registrados. | Pendiente de recorrido con el QR de la portada remota y de la comprobación de mensajes y avisos. |

La disponibilidad pública del 24/11 se comprobó desde el computador a las
21:15 de Chile, `2026-11-25T00:15:06Z`. El QR y la conversación que Juan
reportó en octubre son antecedentes de la integración con el Sandbox. El
recorrido SRV-12 de la portada remota requiere su propio resultado.

La revisión ampliada del 29/11 recuperó nueve videos y tres fotos del álbum de
catorce originales. Quedan dos videos sin recuperar. El
[manifiesto](../android_redmi_2026-11-26/manifest_evidencias.json) conserva hashes
y tratamientos de privacidad. La grabación de RED-09 prueba el comportamiento
de acceso en la interfaz, sin mostrar HTTP. Los videos de RED-05/06 muestran
cola y envío automático. Las consultas JSON del 26/11 acreditan el estado final,
sin certificar el orden ni la cantidad de peticiones o reintentos. Los resultados
del 13 y 14/11 se conservan con su alcance histórico.

## Validación en Redmi 15C del 13 y 14 de noviembre de 2026

Juan Francisco Bórquez usó un Redmi 15C y confirmó la cuenta de prueba
`tecnico1@killbichos.cl`. Se verificó que el APK de desarrollo `1.0.0+6`
se compiló con Google Maps y la API `https://killbichos-api.duckdns.org`.
El SHA-256 del APK entregado es
`5cb5af8e8effd88ccb60dc5be16e390f81aebdf10776b01d0301970fc50a6b8b`.

| Caso | Fecha | Resultado y evidencia |
| --- | --- | --- |
| SRV-08 | 13/11 | Juan declaró que pudo iniciar sesión en el Redmi. En el servidor se registró actividad de inicio de sesión y de agenda ese día. No se pudo asociar esa actividad a un dispositivo concreto. |
| SRV-09 | 13/11 | Juan confirmó que cargaron el mapa y el pin rojo del cliente. El croquis volvió a mostrar ambos en la prueba del 14/11. |
| SRV-09 | 14/11 | Juan creó una visita de prueba y registró un cebadero (T-01) y una trampa de pegamento (T-02). A la 01:07, el Redmi mostraba ambas confirmadas y con foto. [Captura del Redmi](redmi_2026-11-14/01_trampas_confirmadas_con_fotos.jpeg). |
| SRV-09 | 14/11 | A la 01:13, el Redmi mostraba ambas trampas retiradas y con sus fotos. Se abrió el croquis de esa visita en el panel desplegado y se corroboró que ambas seguían registradas como retiradas. Las dos fotos cargaron desde el servidor. [Captura del Redmi](redmi_2026-11-14/02_trampas_retiradas_con_fotos.jpeg). |
| SRV-10 | 14/11 | Juan declaró que agregó una trampa sin conexión y después se reconectó. La captura de la 01:06 muestra «Sin conexión · 2 cambios por enviar». A la 01:07, ambas trampas aparecían confirmadas con foto y la franja de pendientes ya no se mostraba. El estado final se corroboró en el panel y en el servidor. La ejecución única de los cambios de la cola quedó sin verificar. |

Las horas son las que muestra el teléfono, en hora de Chile. El detalle del
recorrido y las referencias a las capturas del mapa se conservan en la
[bitácora del Redmi](recorrido_redmi.md#prueba-con-el-servidor-del-14-de-noviembre-de-2026).

### Registros corroborados por Javier el 14 de noviembre

Javier consultó la base de datos y los archivos de la visita de prueba
`b77a660d-7eb1-4025-ba53-d21277f8087f`. Las horas de Chile corresponden a UTC−03:00.

| Trampa | UUID | Alta en la base · Chile (UTC) | Foto guardada · Chile (UTC) | Estado final |
| --- | --- | --- | --- | --- |
| T-01 | `79691a36-6846-4cf9-a888-3764f9b1a1be` | 01:05:23 (04:05:23) | 01:05:40 (04:05:40) | Retirada |
| T-02 | `2c4b83b3-2b02-4f09-a656-8a88cc87b4d0` | 01:06:47 (04:06:47) | 01:06:49 (04:06:49) | Retirada |

Según Javier, los logs de peticiones de la prueba se perdieron tras reiniciar el
backend a la 01:24 de Chile (04:24 UTC). Los registros conservados acreditan el alta
de ambas trampas, los archivos de sus fotos y su estado final. Los códigos HTTP,
los reintentos, las horas de los `PATCH` y la identificación de los dos cambios
enviados desde la cola offline quedaron sin verificar.

## Comparación con el entorno local

Registrar diferencias de CORS, URL de API, HTTPS, referentes de Maps, permisos
de fotos, horarios, cuentas, datos y entrega de mensajes. Abrir la portada desde
el teléfono debe permitir que sus peticiones de API lleguen al servidor.

| Caso | Versión local de referencia | Resultado local | Resultado remoto | Diferencia y acción |
| --- | --- | --- | --- | --- |
| Por registrar | PR #38 integrada; evidencias del 05/11 | Consultar el caso y su entorno en la bitácora | Por ejecutar | Por registrar |

## Registro de incidencias

Por cada fallo, guardar fecha y hora de Chile, ID del caso, dispositivo/navegador,
versión, pasos, mensaje o código HTTP, efecto sobre los datos y repetición del
problema. Adjuntar captura con datos de prueba cuando corresponda. Los resultados
remotos se incorporan como una ejecución nueva y conservan el registro local.
