# Kill Bichos IA

## Proyecto

Kill Bichos IA es una plataforma web y móvil para apoyar el contacto con clientes, el agendamiento de visitas y la generación asistida de croquis para una empresa de control de plagas.

> **Nota:** las secciones de este archivo que llevan fecha (por ejemplo, las actualizaciones de Android de octubre) son un registro histórico de cada corte y no reflejan el estado actual. El estado vigente al cierre del proyecto, con las cifras de pruebas, la prueba del modo offline contra el servidor y los pendientes, está en el informe 2.6 de `Evidencias Grupales/`. El 2.4 es la foto del 12 de octubre de 2026 y no se modifica. El mapa de carpetas está en el `README.md` de la raíz.

## Estructura de Fase 2

- `Evidencias Proyecto/backend`: API FastAPI, autenticación, panel web, visitas y croquis.
- `Evidencias Proyecto/frontend`: panel administrativo React/Vite.
- `Evidencias Proyecto/app-movil`: aplicación Flutter para operadores.
- `Evidencias Proyecto/database`: PostgreSQL/PostGIS, esquema, datos de prueba y migraciones. Docker Compose está en la raíz del repositorio.
- `Evidencias Proyecto/Evidencias de documentacion`: entregables de gestión, diseño, pruebas, manual y cierre.
- `Evidencias Grupales`: guías del estudiante de la fase (2.4 Desarrollo del Proyecto APT y 2.6 Informe Final).
- `Evidencias Individuales`: diarios de reflexión (2.1) y aportes por integrante al informe final (2.6).

## Aportes individuales y evidencias

- [Informe de Juan Bórquez: panel, pruebas, documentación y Android](Evidencias%20Individuales/Borquez_Juan_Informe_Evidencias_Fase2.md).
- [Aporte de Juan Bórquez al informe 2.6 sobre el panel, Android y las pruebas](Evidencias%20Individuales/Informe_final_Panel_Android_Pruebas_Borquez_Juan.md).
- [Aporte de Pedro Vergiu al informe 2.6 sobre WhatsApp e IA](Evidencias%20Individuales/Informe_final_WhatsApp_IA_Vergiu_Pedro.md).
- [Evidencias Android del 21/10/2026](Evidencias%20Proyecto/pruebas/android_2026-10-21/README.md): siete capturas originales, hashes y alcance de la comprobación.
- [Android con Maps real, 22/10/2026](Evidencias%20Proyecto/pruebas/android_2026-10-22/README.md): APK debug actualizado, mapa y marcadores comprobados, 18 pruebas Flutter y 12 comprobaciones HTTP separadas, con logs y límites.

Estos índices complementan los formatos Word. Distinguen las ejecuciones
históricas de los pendientes y no constituyen aceptación del cliente ni una
certificación de todos los componentes del sistema.

## Inicio rápido

### Entorno completo con Docker

Desde la raíz del repositorio, preparar el `.env` sin sobrescribir uno existente
y completar las variables de desarrollo:

```powershell
if (-not (Test-Path -LiteralPath .env)) { Copy-Item -LiteralPath .env.example -Destination .env }
docker compose up -d --build
```

El Compose está en la raíz, no en `database`. Levanta la base en 5432, la API
en 8000 y el panel compilado en <http://localhost:8080>. Flutter se ejecuta fuera
de Docker. `docker compose down` conserva los datos; no usar `down -v` sobre la
base de trabajo sin autorización y respaldo.

El comando supone una instalación sin otra base ocupando 5432. Si ya existe
una base de un compose antiguo, identificar su contenedor, red y volumen antes
de continuar: conservar los datos y no levantar otro `db` encima.

### Backend fuera de Docker

Como alternativa, iniciar solo `docker compose up -d db` desde la raíz y después
trabajar en la carpeta backend. Preparar `backend/.env` desde su plantilla, sin
sobrescribir uno existente, con `DATABASE_URL` apuntando a la base local. Evitar
iniciar otro backend en 8000 si el servicio de Docker ya está activo.

```bash
cd "Fase 2/Evidencias Proyecto/backend"
python -m venv .venv
# Windows
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
python -m uvicorn app.main:app --reload --host 127.0.0.1 --port 8000
```

API: <http://127.0.0.1:8000/docs>

### Panel web en desarrollo

```bash
cd "Fase 2/Evidencias Proyecto/frontend"
npm ci
npm run dev
```

Panel: <http://localhost:5173>. Vite lee el `.env` raíz. Configurar
`VITE_GOOGLE_MAPS_API_KEY` con la clave web restringida para consultar el mapa;
no reutilizar la del iPhone ni agregar `VITE_` a secretos del backend.

## Credenciales de demostración

| Rol | Usuario | Clave |
| --- | --- | --- |
| Administrador | `admin@killbichos.cl` | `demo1234` |
| Operador | `tecnico1@killbichos.cl` | `demo1234` |

Estas credenciales son únicamente para el ambiente local de demostración.

## Documentación de Fase 2

La carpeta `Evidencias Proyecto/Evidencias de documentacion` contiene:

1. Documento de inicio y alcance del MVP.
2. Sprint Backlog y tablero de trabajo.
3. Definition of Done.
4. Fichas de sprint.
5. Retrospectivas.
6. Documento de diseño.
7. Plan de pruebas y evidencias.
8. Manual técnico.
9. Matriz de trazabilidad.
10. Informe de innovación y cierre.
11. Acta de validación: firmada el 17 de noviembre de 2026. En el repositorio queda la copia pública, sin firma manuscrita.

Product Vision y Product Backlog se mantienen como artefactos de planificación del equipo y deben revisarse junto con estos documentos cuando cambie el alcance.

## Estado al cierre (26 de noviembre de 2026, actualizado el 30 de noviembre)

Solo datos verificados. Las secciones con fecha anterior de este archivo son registro histórico.

- **Pruebas automáticas:** panel 193/193, app 205/205 y backend 288/288, para un total de 686. El backend se ejecutó completo en un clon limpio de `main` el 24 de noviembre de 2026, con dos bases PostGIS aisladas, en 59,9 s y sin pruebas omitidas ([evidencia](Evidencias%20Proyecto/pruebas/clon_limpio_2026-11-24/README.md)).
- **Script `pruebas/ejecutar_pruebas.py`:** 32/32 aprobados. El último resultado guardado es del 21 de octubre de 2026, 23:04 ([resultado](Evidencias%20Proyecto/pruebas/resultados_2026-10-21_2304.md)), con carga de 50 solicitudes y 10 usuarios simultáneos, p95 menor a 2 s y 0 errores. No se volvió a ejecutar después de esa fecha.
- **Aislamiento entre empresas:** 30/30. El 20 de octubre dio 22/30 y se corrigió en el PR #14.
- **Pull requests al 30 de noviembre (hasta el #70):** 63 integrados (Javier 35, Juan 17, Pedro 11); 41 con revisión aprobada de otro integrante y 22 sin revisión registrada. Cerrados sin integrar: #3, #49, #56, #57, #58, #59 y #68. Al 24 de noviembre eran 61 integrados y 39 con revisión.
- **Commits (al 24 de noviembre):** 176, 97 y 40 según la página de contributors de GitHub; sin contar merges en `main`, 127, 91 y 39.
- **Modo offline en iPhone (16 de noviembre de 2026):** 6 cambios sincronizados en 7 s, con un solo dispositivo y sin prueba de conflicto.
- **Modo offline en Android (Redmi, 26 de noviembre de 2026):** cuatro cambios sin conexión enviados automáticamente. En los registros del servidor consta que cada uno se aplicó una sola vez y en orden, y que un cambio hecho sin conexión sobre una visita cerrada desde el panel no llegó al servidor. El aviso de conflicto y el cierre de sesión manual los reporta Juan, sin video recuperado. Detalle en `Evidencias Proyecto/pruebas/android_redmi_2026-11-26/` y en el Registro de cierre.
- **Acta de validación:** firmada el 17 de noviembre de 2026.
- **Ruta del script de pruebas:** desde el 26 de noviembre de 2026 el script está en `Fase 2/Evidencias Proyecto/pruebas/ejecutar_pruebas.py` (antes `pruebas/ejecutar_pruebas.py` en la raíz). Los documentos 07 y 2.4, que son fotos anteriores a esa fecha, citan la ruta antigua; el comando es el mismo con la ruta nueva.
- **Limitaciones conocidas:** [Registro de cierre del 26 de noviembre de 2026](Evidencias%20Proyecto/Evidencias%20de%20documentacion/Registro_cierre_2026-11-26.md).

## Resultados y alcance al 20 de octubre de 2026

- [Script del 06/10/2026](Evidencias%20Proyecto/pruebas/resultados_2026-10-06_1614.md): 32 casos aprobados, con seguridad y rendimiento local.
- [Regresión del panel del 09/10/2026](Evidencias%20Proyecto/pruebas/Panel_regresion_2026-10-09.md): 51 pruebas aprobadas y verificaciones en navegador con PostGIS real.
- [Regresión tras PR #14](Evidencias%20Proyecto/pruebas/Verificacion_PR14_2026-10-20.md): **205 aprobadas**, 107 backend y 98 frontend, sin fallas ni omisiones. Incluye los 30 casos de aislamiento entre empresas, no se suman nuevamente.
- [Maps real](Evidencias%20Proyecto/pruebas/Croquis_maps_real_2026-10-20.md): mapa satelital, selección y foto privada verificados manualmente en localhost:5173 con datos sintéticos; no se suma al total automatizado.
- Las ejecuciones de 32, 51 y 169 son históricas y tienen comportamientos compartidos; no se suman como requisitos distintos a las 205 actuales.
- La generación automática de croquis, la geocodificación y la sincronización offline no están implementadas en `main`.
- El webhook y agente de WhatsApp están integrados, pero la conversación real de Sandbox no tiene resultado registrado en las evidencias revisadas.
- La aceptación de la empresa requiere una sesión y el acta firmada; no se deduce de las pruebas técnicas.

Docker lee el `.env` de raíz. `backend/.env` se usa al ejecutar uvicorn fuera de
Docker desde esa carpeta. Las claves reales de Twilio, OpenAI y mapas no se
incluyen en documentos ni en Git.

Los 11 Word se actualizaron con estas evidencias, conservando el historial de
errores y sin anticipar la aceptación del cliente. Su contenido y estructura
se comprobaron; la revisión visual sigue pendiente porque el renderizador
empaquetado no dispone de LibreOffice. El acta conserva sus resultados como
No evaluado por el cliente y sus campos de sesión y firma sin completar.

## Actualización Android del 23/10/2026

El [registro de terreno Android](Evidencias%20Proyecto/pruebas/android_campo_2026-10-23/README.md)
documenta GPS simulado, mapa real, cámara/galería, recuperación y reintento de
foto, edición de trampas, notas y cierre en emulador. Incluye 50 pruebas Flutter
aprobadas y 16 comprobaciones HTTP separadas en base desechable, sin modificar
la base de trabajo ni invocar OpenAI/Twilio. Son resultados locales, no una
entrega release ni una equivalencia certificada con iPhone. La IA ya está
integrada en el código de `main` tomado para esta versión, aunque no se llamó
en estas pruebas; la afirmación de ausencia del corte del 20/10 es histórica.
Continúa pendiente la sincronización offline completa.

La [revisión posterior de PR #21](Evidencias%20Proyecto/pruebas/android_revision_PR21_2026-10-23/README.md)
eleva la suite a **75 pruebas Flutter** y corrige la conservación de fotos al
vencer sesión, URLs inválidas y cierre con fotos pendientes. Añade respaldo de
ubicación optativo y separa formato/estilo en otro commit. Los 16 controles HTTP
y las capturas anteriores no se repitieron en esa revisión; no se suman a las 75.

## Seguridad y datos

El sistema utiliza JWT, roles diferenciados, CORS restringido y aislamiento por empresa. No se deben subir secretos, tokens, contraseñas reales ni datos personales del cliente al repositorio.
