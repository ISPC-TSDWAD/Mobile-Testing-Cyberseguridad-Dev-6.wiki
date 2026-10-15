# Testing — EduTools Mobile

**Proyecto:** EduTools Mobile · **Equipo:** DEV6 · **Sprints:** 1 (Evidencia 2) y 2 (Evidencia 3)
**Repositorio:** `ISPC-TSDWAD/Mobile-Testing-Cyberseguridad-Dev-6`
**API consumida:** `ISPC-TSDWAD/ModPWeb--Dev6` (Django REST Framework + MySQL), desplegada en https://dev6.pythonanywhere.com

Esta página es el punto de entrada a la documentación de calidad. Primero va el **Sprint 2** (estado actual); el **Sprint 1** se conserva más abajo como historial.

---

# Sprint 2 — Evidencia 3

Equipo activo en el Sprint 2: Gonzalo Velasco, Jonathan Guillén, Gerardo Romero y Roni Duncan (Ale y Daniela dejaron el curso, ver [Scrum](Scrum)). Las cifras de esta página salen de los reportes y archivos enlazados; lo que no se ejecutó figura como **pendiente**.

## S2.1 Estrategia de automatización

Se automatiza lo repetitivo y determinista: validaciones, contratos de la API, manejo de errores HTTP y flujos críticos de formulario. Se prueba a mano lo que depende de una persona o de un dispositivo: escucha con TalkBack, usabilidad, fuente y pantalla máximas y compatibilidad con Android 5.

| Capa | Herramienta | Qué cubre | Cantidad |
|:---|:---|:---|:---|
| Unitaria local (JVM) | JUnit 4 | Validadores, JWT, sesión, mappers, callbacks, tema y vista previa de recursos | **113 tests** en total (incluye la capa de red) |
| Integración de red | MockWebServer + Retrofit | Parseo, errores HTTP, token y contrato de recursos y usuarios sin red real | 18 de los 113 (`AuthRepositoryTest`, `UsuarioApiTest`, `RecursoApiTest`) |
| API externa (caja negra) | Postman + Newman | CRUD de recursos y usuarios, login, roles y negativos 400/401/403/404 contra el servidor desplegado | 24 requests, 114 assertions |
| UI instrumentada | Espresso + Screen Objects + `AccessibilityChecks` | Login, Contacto y Registro (3 flujos críticos) y estructura de accesibilidad | 7 tests |
| Sistema (UI Automator) | — | No hay flujo automatizado, ver S2.6 | 0 |
| E2E con Appium | — | Deseable; no se implementó | 0 |
| Accesibilidad | Accessibility Test Framework, Accessibility Scanner, revisión manual | Pantallas principales | Ver S2.5 |

## S2.2 Documentación y trazabilidad

- [Plan de pruebas](https://github.com/ISPC-TSDWAD/Mobile-Testing-Cyberseguridad-Dev-6/blob/main/docs/testing/Plan_de_Pruebas.md)
- [Planilla de Test Cases](https://github.com/ISPC-TSDWAD/Mobile-Testing-Cyberseguridad-Dev-6/blob/main/docs/testing/Planilla_Test_Cases.csv): 28 casos con tipo de testing, capa, ¿automatizable? con justificación, herramienta, ID del test, responsable y frecuencia.
- [Matriz de trazabilidad](https://github.com/ISPC-TSDWAD/Mobile-Testing-Cyberseguridad-Dev-6/blob/main/docs/testing/Matriz_Trazabilidad.md): Historia de Usuario → caso → test (`Clase#método`) → resultado → bug.
- [Informe de accesibilidad](https://github.com/ISPC-TSDWAD/Mobile-Testing-Cyberseguridad-Dev-6/blob/main/docs/testing/Informe_Accesibilidad.md)
- [Resultados de API](https://github.com/ISPC-TSDWAD/Mobile-Testing-Cyberseguridad-Dev-6/blob/main/docs/testing/RESULTADOS_API.md) y [colección Postman v2.1](https://github.com/ISPC-TSDWAD/Mobile-Testing-Cyberseguridad-Dev-6/tree/main/tests/api)
- [Pruebas unitarias](https://github.com/ISPC-TSDWAD/Mobile-Testing-Cyberseguridad-Dev-6/blob/main/docs/pruebas/PRUEBAS_UNITARIAS.md), [evidencia Espresso](https://github.com/ISPC-TSDWAD/Mobile-Testing-Cyberseguridad-Dev-6/blob/main/docs/pruebas/EVIDENCIA_ESPRESSO.md) y [pruebas manuales en celular](https://github.com/ISPC-TSDWAD/Mobile-Testing-Cyberseguridad-Dev-6/blob/main/docs/pruebas/PRUEBAS_MANUALES.md)
- [Issues](https://github.com/ISPC-TSDWAD/Mobile-Testing-Cyberseguridad-Dev-6/issues) (etiquetas `automatización`, `accesibilidad` y `bug`) y [tablero del repositorio](https://github.com/ISPC-TSDWAD/Mobile-Testing-Cyberseguridad-Dev-6/projects)
- Seguridad: los casos basados en políticas están en la [Wiki de Ciberseguridad](Ciberseguridad) y la verificación en el servidor desplegado en [Verificación del despliegue](Verificacion-Despliegue-2026-10-14).

## S2.3 Cómo ejecutar las pruebas

Requisitos: JDK 17, Android SDK 34, Gradle Wrapper 8.1, celular o emulador Android 5.0+ para Espresso y Node.js para Newman. La ruta del SDK va en `local.properties`, que Git ignora; no se publican credenciales ni tokens.

```powershell
# Unitarias + red, cobertura, lint y compilación de los APK
.\gradlew.bat testDebugUnitTest jacocoTestReport lintDebug assembleDebug assembleDebugAndroidTest

# Espresso (con el dispositivo conectado, desbloqueado y con animaciones desactivadas)
.\gradlew.bat installDebug installDebugAndroidTest
adb shell am instrument -w -r ar.edu.ispc.edutools.test/androidx.test.runner.AndroidJUnitRunner

# API externa
node tests/api/ejecutar_newman.cjs
```

`gradlew connectedAndroidTest` no se usa: con el plugin de Android 8.1.4 falla antes de instalar la app (ver [evidencia Espresso](https://github.com/ISPC-TSDWAD/Mobile-Testing-Cyberseguridad-Dev-6/blob/main/docs/pruebas/EVIDENCIA_ESPRESSO.md)). Para Newman, el entorno privado se prepara según el [README de API](https://github.com/ISPC-TSDWAD/Mobile-Testing-Cyberseguridad-Dev-6/blob/main/tests/api/README.md).

## S2.4 Resultados

| Capa | Resultado | Fecha | Evidencia |
|:---|:---|:---|:---|
| JVM y red simulada | **113 tests, 0 fallas, 0 errores** | 14/10/2026 | [Detalle](https://github.com/ISPC-TSDWAD/Mobile-Testing-Cyberseguridad-Dev-6/blob/main/docs/pruebas/PRUEBAS_UNITARIAS.md) · reporte de Gradle y CI en verde |
| UI instrumentada | **7 tests, 0 fallas** en 23,5 s (Motorola moto g85, Android 16), `AccessibilityChecks` activo sin supresiones | 14/10/2026 | [Reporte HTML](https://github.com/ISPC-TSDWAD/Mobile-Testing-Cyberseguridad-Dev-6/blob/main/docs/pruebas/evidencias/espresso-14-10.html) |
| API externa | 24 requests, 114 assertions: **111 pasaron, 3 fallaron por tiempo (SLA de login < 800 ms)**; 0 fallas funcionales o de contrato | 13/10/2026 | [Reporte sanitizado](https://github.com/ISPC-TSDWAD/Mobile-Testing-Cyberseguridad-Dev-6/blob/main/tests/api/reporte_newman.json) |
| Cobertura JVM | 282 de 1049 líneas (26,9%), incluye Activities y adapters | 14/10/2026 | Reporte JaCoCo de Gradle; mide solo los tests JVM, no Espresso. No se recalculó con el tema y la vista previa |
| Lint | 0 errores, 45 advertencias | 13/10/2026 | Reporte de Gradle |
| Manuales en celular | 9 casos OK (Samsung SM-A546E contra el servidor): login admin y asesor, 401, datos móviles, cierre de sesión, contraseña débil, sesión cifrada | Sprint 2 | [Pruebas manuales](https://github.com/ISPC-TSDWAD/Mobile-Testing-Cyberseguridad-Dev-6/blob/main/docs/pruebas/PRUEBAS_MANUALES.md) |
| Manuales de tema y vista previa | Casos 10–18 **pendientes** de ejecutar en el celular, en tema claro y oscuro | — | Mismo archivo |

El historial de ejecuciones está en [GitHub Actions](https://github.com/ISPC-TSDWAD/Mobile-Testing-Cyberseguridad-Dev-6/actions): tests JVM, cobertura, lint y compilación en cada PR a `develop` y `main`, con los reportes y APK como artifacts durante 14 días. El workflow no ejecuta Espresso.

El Issue #53 registra una corrida ampliada de Newman con 4 fallas de tiempo y 0 funcionales. Su reporte todavía no está publicado en `main`; el reporte enlazado arriba es el vigente.

## S2.5 Accesibilidad

- Auditoría con Accessibility Scanner de Jonathan: 3 hallazgos corregidos y re-escaneo sin sugerencias (Issue #39).
- Revisión de Gonzalo del 14/10: 3 hallazgos corregidos (Issues #49 encabezados, #50 regiones de anuncio y #51 etiqueta cortada con fuente al 200%).
- Hallazgo abierto: [#52](https://github.com/ISPC-TSDWAD/Mobile-Testing-Cyberseguridad-Dev-6/issues/52) (listas de Recursos y Usuarios sin etiqueta durante la carga, detectado por `AccessibilityChecks`); la corrección está pendiente de integrar en `main`.
- Pendiente: escucha con TalkBack del flujo Login → Home → Recursos → Detalle, Scanner en las pantallas restantes, fuente y pantalla máximas en todas, orientación horizontal y compatibilidad en API 21/22. Los chequeos automáticos no reemplazan estas pruebas manuales.

Detalle en el [Informe de accesibilidad](https://github.com/ISPC-TSDWAD/Mobile-Testing-Cyberseguridad-Dev-6/blob/main/docs/testing/Informe_Accesibilidad.md) y en los [Issues con etiqueta accesibilidad](https://github.com/ISPC-TSDWAD/Mobile-Testing-Cyberseguridad-Dev-6/issues?q=label%3Aaccesibilidad).

## S2.6 Qué no se automatizó y por qué

- **UI Automator / sistema:** la app no pide permisos de cámara, ubicación ni notificaciones. Desde el detalle de un recurso (vista previa) abre enlaces HTTPS en el navegador, siempre con un diálogo de confirmación; ese flujo se verifica a mano (casos 15 y 17) y queda como candidato a automatizar.
- **Appium (E2E):** es deseable y no se hizo; el flujo smoke se cubrió a mano en el celular.
- **Escucha con TalkBack y usabilidad:** exploratorias y dependientes de una persona; no son deterministas.
- **Tema claro/oscuro y vista previa:** los tests JVM cubren las reglas (modo de tema, qué contenido se bloquea, qué enlaces se abren); no hay test instrumentado de las pantallas, y la comprobación visual está pendiente en el celular.

## S2.7 Bugs y hallazgos abiertos

| Issue | Tipo | Resumen | Estado |
|:---|:---|:---|:---|
| [#52](https://github.com/ISPC-TSDWAD/Mobile-Testing-Cyberseguridad-Dev-6/issues/52) | Accesibilidad | Listas sin etiqueta durante la carga | Abierto |
| [#53](https://github.com/ISPC-TSDWAD/Mobile-Testing-Cyberseguridad-Dev-6/issues/53) | Bug | Login y alta de usuario exceden el SLA de 800 ms | Abierto; falta separar la latencia de red de la del servidor |

---

# Sprint 1 — Evidencia 2 (historial)

Lo que sigue es la entrega original del Sprint 1, sin cambios: Plan de Pruebas, planilla de casos (entonces planificada) y reporte de bugs. Las pruebas del Sprint 2 reemplazan lo que allí figura como pendiente.

## 1. Plan de Pruebas

### 1.1 Objetivo

Verificar que la aplicacion movil EduTools cumpla los requerimientos funcionales definidos para el Sprint 1 —navegabilidad completa entre Activities, retorno de toda pantalla hija a su padre, traspaso de informacion entre Activities y presencia de las pantallas obligatorias— y dejar preparada la base de casos de prueba que se ejecutaran sobre la funcionalidad integrada del Sprint 2.

### 1.2 Alcance

**Incluido en el Sprint 1**

- Navegacion entre las diez Activities de la aplicacion.
- Retorno a la Activity padre mediante la flecha de la Toolbar y el boton fisico/gestual de retroceso.
- Traspaso de informacion entre Activities via `Intent` (nombre de usuario y objetos `Recurso` / `UsuarioItem` serializados).
- Presencia y maquetacion de la pantalla de contacto y de la Activity con recurso multimedia.
- Revision de accesibilidad y usabilidad de la interfaz: etiquetas para lectores de pantalla, areas tactiles minimas, contraste y escalado de texto.
- Compatibilidad con el requerimiento no funcional de Android 5.0 (API 21) o superior.

**Excluido del Sprint 1** (se planifica para el Sprint 2)

- Validacion de credenciales y flujo de autenticacion con JWT.
- Operaciones CRUD contra la API REST.
- Persistencia local y manejo de sesion expirada.
- Automatizacion con Appium.

### 1.3 Requerimientos funcionales bajo prueba

| ID | Requerimiento funcional | HU asociada |
|:---|:---|:---:|
| **RFM-01** | La aplicacion debe presentar una pantalla de acceso como punto de entrada, con campos de usuario y contrasena. | HUM-01 |
| **RFM-02** | Desde el Home el usuario debe poder acceder a los cinco modulos de la aplicacion: recursos, usuarios, multimedia, contacto y quienes somos. | HUM-02 |
| **RFM-03** | Toda Activity hija debe permitir volver a su Activity padre sin perder la jerarquia de navegacion. | HUM-03 |
| **RFM-04** | La aplicacion debe trasladar informacion entre Activities: el usuario autenticado hacia el Home y el recurso seleccionado hacia su pantalla de detalle. | HUM-04 |
| **RFM-05** | El listado de recursos debe mostrar los recursos disponibles con titulo, tipo y asignatura. | HUM-05 |
| **RFM-06** | El listado de usuarios debe mostrar nombre, rol y estado de cada usuario. | HUM-06 |
| **RFM-07** | La aplicacion debe incluir una Activity con recurso multimedia (video e imagen). | HUM-07 |
| **RFM-08** | La aplicacion debe incluir una pantalla de contacto con formulario de consulta. | HUM-08 |
| **RFM-09** | La interfaz debe respetar criterios de accesibilidad: etiquetas para lector de pantalla, area tactil minima de 48 dp y contraste AA. | HUM-09 |
| **RFM-10** | La aplicacion debe instalarse y ejecutarse en dispositivos con Android 5.0 (API 21) o superior. | HUM-10 |

### 1.4 Estrategia y tipos de prueba

| Tipo de prueba | Aplicacion en este Sprint |
|:---|:---|
| **Funcionales** | Verificacion de que cada accion de navegacion produce el resultado esperado. |
| **Interfaz de Usuario (UI Testing)** | Control de maquetacion, jerarquia visual y coherencia de la paleta institucional. |
| **Usabilidad** | Claridad de los rotulos, cantidad de toques necesarios para llegar a cada modulo y consistencia del retorno. |
| **Exploratorias** | Recorrido libre de la aplicacion en busca de rutas de navegacion sin salida o estados inesperados. |
| **Smoke Testing** | Verificacion de que la aplicacion instala, abre y permite recorrer el flujo principal sin cierres inesperados. |
| **Caja Negra** | Todos los casos del Sprint 1 se disenan sin conocimiento de la implementacion interna, unicamente sobre los criterios de aceptacion. |

### 1.5 Entorno de pruebas

| Componente | Configuracion |
|:---|:---|
| Dispositivo fisico | Android 11 · 6,5" · 1080 x 2400 px |
| Emulador | Android Studio · Pixel 4 · API 21 (Android 5.0) y API 34 (Android 14) |
| Compilacion | `debug` · `versionName 0.1.0-sprint1` |
| Herramientas | Android Studio (Logcat, Layout Inspector), Accessibility Scanner, TalkBack |
| Origen de datos | `DatosDemo` (estatico). La API queda fuera de alcance en este Sprint. |

### 1.6 Criterios de entrada y salida

**Entrada:** el proyecto compila sin errores, la APK de depuracion se instala y las diez Activities estan declaradas en el `AndroidManifest.xml`.

**Salida:** el 100 % de los casos de prueba de severidad alta se ejecutan con resultado *Aprobado*; los defectos de severidad media o baja quedan registrados como *Issues* con etiqueta `bug` y asignados al Sprint 2.

### 1.7 Clasificacion de defectos

| Severidad | Criterio |
|:---|:---|
| **Alta** | Impide la navegacion o provoca el cierre de la aplicacion. |
| **Media** | La pantalla es accesible pero presenta errores de maquetacion, rotulo o retorno inconsistente. |
| **Baja** | Detalles esteticos o de redaccion que no afectan el uso. |

### 1.8 Responsables

| Integrante | Rol en QA | Modulos asignados |
|:---|:---|:---|
| Jonathan Guillen | Testing de acceso y sesion | Login · Cierre de sesion |
| Ale Corva | Testing de navegacion principal | Home · Retorno a padre |
| Gonzalo Velasco | Testing del modulo de recursos | Listado · Detalle · Traspaso de datos |
| Daniela Salvo | Testing del modulo de usuarios | Listado de usuarios · Perfil |
| Gerardo Romero | Testing de multimedia y contacto | Multimedia · Contacto |
| Roni Duncan Gonzales Martinez | Testing de accesibilidad y compatibilidad | Accesibilidad · Android 5.0 |

---

## 2. Planilla de Casos de Prueba

> Dos casos de prueba por integrante, derivados de los criterios de aceptacion de las Historias de Usuario.
> Las columnas *Resultado obtenido* y *Estado* se completan durante la **ejecucion del Sprint 2**; en el Sprint 1 la planilla se entrega **planificada**, segun lo indicado en el enunciado.

| ID | Modulo | HU | Responsable | Precondicion | Pasos | Dato de prueba | Resultado esperado | Resultado obtenido | Estado | @Tags | Severidad |
|:---|:---|:---:|:---|:---|:---|:---|:---|:---|:---:|:---|:---:|
| **TC-01** | Login | HUM-01 | Jonathan Guillen | La aplicacion esta instalada y cerrada | 1. Abrir la aplicacion. 2. Observar la pantalla inicial. | — | Se muestra `LoginActivity` con los campos usuario y contrasena, el boton Ingresar y el boton Conocer el proyecto | *Pendiente Sprint 2* | No ejecutado | Funcional · Smoke Testing | Alta |
| **TC-02** | Login → Home | HUM-01 | Jonathan Guillen | El usuario esta en la pantalla de acceso | 1. Escribir un usuario. 2. Presionar Ingresar. 3. Presionar retroceso en el Home. | Usuario: `gvelasco` | Se abre `MainActivity` y, al presionar retroceso, la aplicacion se cierra sin volver al formulario de acceso | *Pendiente Sprint 2* | No ejecutado | Funcional · Exploratoria | Alta |
| **TC-03** | Home | HUM-02 | Ale Corva | El usuario esta en el Home | 1. Tocar sucesivamente cada una de las cinco tarjetas del menu. | — | Cada tarjeta abre su Activity correspondiente: Recursos, Usuarios, Multimedia, Contacto y Quienes somos | *Pendiente Sprint 2* | No ejecutado | Funcional · UI Testing | Alta |
| **TC-04** | Navegacion Up | HUM-03 | Ale Corva | El usuario esta en una Activity hija | 1. Abrir Recursos. 2. Presionar la flecha de la Toolbar. 3. Abrir Contacto. 4. Presionar el retroceso del sistema. | — | En ambos casos se regresa al Home conservando el saludo con el nombre de usuario | *Pendiente Sprint 2* | No ejecutado | Funcional · Usabilidad | Alta |
| **TC-05** | Recursos | HUM-05 | Gonzalo Velasco | El usuario esta en el Home | 1. Abrir Recursos. 2. Observar el encabezado y la lista. | 6 recursos en `DatosDemo` | El encabezado indica «6 recursos disponibles» y se listan seis filas con titulo, tipo y asignatura | *Pendiente Sprint 2* | No ejecutado | Funcional · UI Testing | Media |
| **TC-06** | Recursos → Detalle | HUM-04 | Gonzalo Velasco | El listado de recursos esta visible | 1. Tocar el recurso «Infografia de proceso en cinco pasos». 2. Comparar los datos del detalle con los de la fila. | Recurso id 3 | El detalle muestra el mismo titulo, tipo *Infografia*, categoria *Componentes visuales*, asignatura *Comunicacion Visual* y autor *Gerardo Romero*, confirmando el traspaso del objeto por `Intent` | *Pendiente Sprint 2* | No ejecutado | Funcional · Caja Negra | Alta |
| **TC-07** | Usuarios | HUM-06 | Daniela Salvo | El usuario esta en el Home | 1. Abrir Usuarios. 2. Observar la lista. | 6 usuarios en `DatosDemo` | Se listan seis usuarios con nombre, rol legible y estado en texto (*Activo* / *Inactivo*), no solo por color | *Pendiente Sprint 2* | No ejecutado | Funcional · Usabilidad | Media |
| **TC-08** | Usuarios → Perfil | HUM-04 | Daniela Salvo | El listado de usuarios esta visible | 1. Tocar el usuario «Gerardo Romero». 2. Verificar el perfil. 3. Presionar la flecha de retorno. | Usuario id 5 | El perfil muestra username `gromero`, rol *Maquetador* y estado *Inactivo*; la flecha devuelve al listado | *Pendiente Sprint 2* | No ejecutado | Funcional · Caja Negra | Media |
| **TC-09** | Multimedia | HUM-07 | Gerardo Romero | El usuario esta en el Home | 1. Abrir Guia multimedia. 2. Reproducir el video. 3. Desplazar hasta la imagen. | `presentacion_edutools.mp4` | El video se reproduce con los controles nativos y debajo se muestra la imagen de la paleta institucional | *Pendiente Sprint 2* | No ejecutado | Funcional · UI Testing | Media |
| **TC-10** | Contacto | HUM-08 | Gerardo Romero | El usuario esta en el Home | 1. Abrir Contacto. 2. Recorrer los cuatro campos. 3. Presionar Enviar consulta. | Nombre, correo, asunto y mensaje validos | Los cuatro campos aceptan texto con el teclado adecuado a su tipo y el boton Enviar consulta devuelve al Home | *Pendiente Sprint 2* | No ejecutado | Funcional · Usabilidad | Baja |
| **TC-11** | Accesibilidad | HUM-09 | Roni Duncan Gonzales Martinez | TalkBack activado en el dispositivo | 1. Recorrer el Home con TalkBack. 2. Recorrer una fila del listado de recursos. | — | Cada tarjeta se anuncia con su titulo y descripcion; la fila del recurso se anuncia en un solo foco con titulo, tipo y asignatura | *Pendiente Sprint 2* | No ejecutado | Usabilidad · Accesibilidad | Media |
| **TC-12** | Compatibilidad | HUM-10 | Roni Duncan Gonzales Martinez | Emulador con API 21 creado | 1. Instalar la APK de depuracion en el emulador Android 5.0. 2. Recorrer el flujo completo de navegacion. | API 21 | La aplicacion instala, abre y permite recorrer las diez Activities sin cierres inesperados | *Pendiente Sprint 2* | No ejecutado | Smoke Testing · Compatibilidad | Alta |

---

## 3. Reporte de Bugs

Los defectos detectados se cargan como *Issues* en el repositorio con la etiqueta `bug`, el formato de titulo `#BUG01 <descripcion breve>` y el siguiente cuerpo:

```
**Caso de prueba:** TC-XX
**Severidad:** Alta / Media / Baja
**Entorno:** dispositivo o emulador, version de Android, build
**Pasos para reproducir:**
1.
2.
**Resultado esperado:**
**Resultado obtenido:**
**Evidencia:** captura o fragmento de Logcat
```

En el Sprint 1 no se registran defectos porque la planilla se entrega en estado *planificado*. La columna correspondiente se completa durante la ejecucion del Sprint 2.

---

## 4. Evidencias

| Evidencia | Ubicacion |
|:---|:---|
| Video de recorrido de navegabilidad (1 min 23 s) | [Ver en Drive](https://drive.google.com/file/d/193K4IP9BwwjeN6Mn-tMd8QOG3UiY6Efv/view?usp=drive_link) — copia en el repositorio: [docs/video/](https://github.com/ISPC-TSDWAD/Mobile-Testing-Cyberseguridad-Dev-6/tree/main/docs/video) |
| Capturas de las Activities | [ANEXO II de la documentacion formal](https://github.com/ISPC-TSDWAD/Mobile-Testing-Cyberseguridad-Dev-6/blob/main/docs/EduTools_Documentacion_formal_Mobile_Ev2.md#anexo-ii--capturas-de-las-activities) |
| Planilla de casos de prueba en formato hoja de calculo | [docs/Test_Cases_Sprint1.csv](https://github.com/ISPC-TSDWAD/Mobile-Testing-Cyberseguridad-Dev-6/blob/main/docs/Test_Cases_Sprint1.csv) |
| Tablero Kanban con los casos y defectos | *(pegar enlace al Project del repositorio)* |

---


---

## Cierre consolidado — 14/10/2026

Esta sección actualiza los resultados anteriores; se conserva su historial.


Equipo activo: Gonzalo Velasco, Jonathan Guillén, Gerardo Romero y Roni Duncan. Cierre: 14/10/2026.

## Estrategia y ejecución

113 tests JVM: 92 de lógica/modelos y 21 de red con MockWebServer. 21 instrumentados: cuatro flujos de validación, estructura y ATF en once pantallas, más el flujo de navegador con UI Automator. 47 requests Newman y 13 comprobaciones de maquetador. Los chequeos automáticos se complementan con Scanner y TalkBack; los límites manuales se mantienen explícitos.

```powershell
.\gradlew.bat testDebugUnitTest jacocoTestReport lintDebug assembleDebug assembleDebugAndroidTest assembleRelease
node tests/api/ejecutar_newman.cjs
python tests/api/verificar_maquetador.py
```

JDK 17, SDK 34, Gradle Wrapper 8.1 y Node.js/Newman 6. Configurar local.properties y el entorno privado de API según su README; no publicar secretos. Para el test protegido de formulario y sistema se suministra testAccessToken solo durante la ejecución, sin exportarlo en reportes. El CI compila release sin firma si no hay archivo privado; el APK de descarga se firma localmente.

La app ahora abre enlaces en otra app: AUT-SYS-01 es obligatorio y se verifica con UI Automator y NavegadorScreen. Appium queda como deseable.

## Resultados y enlaces

- [Plan de pruebas](https://github.com/ISPC-TSDWAD/Mobile-Testing-Cyberseguridad-Dev-6/blob/main/docs/testing/Plan_de_Pruebas.md).
- [41 casos clasificados y datos de prueba](https://github.com/ISPC-TSDWAD/Mobile-Testing-Cyberseguridad-Dev-6/blob/main/docs/testing/Planilla_Test_Cases.csv).
- [Matriz completa por método y request](https://github.com/ISPC-TSDWAD/Mobile-Testing-Cyberseguridad-Dev-6/blob/main/docs/testing/Matriz_Trazabilidad.md).
- [Cierre y límites](https://github.com/ISPC-TSDWAD/Mobile-Testing-Cyberseguridad-Dev-6/blob/main/docs/testing/CIERRE_SPRINT2.md).
- [Informe de accesibilidad](https://github.com/ISPC-TSDWAD/Mobile-Testing-Cyberseguridad-Dev-6/blob/main/docs/testing/Informe_Accesibilidad.md).
- [21 instrumentados, 0 fallas](https://github.com/ISPC-TSDWAD/Mobile-Testing-Cyberseguridad-Dev-6/blob/main/docs/pruebas/evidencias/espresso-cierre-sprint2.html).
- [Newman: 4 fallas SLA, 0 funcionales](https://github.com/ISPC-TSDWAD/Mobile-Testing-Cyberseguridad-Dev-6/blob/main/tests/api/reporte_newman.json).
- [Maquetador: 13/13](https://github.com/ISPC-TSDWAD/Mobile-Testing-Cyberseguridad-Dev-6/blob/main/tests/api/reporte_maquetador.json).

- [Historial CI y artifacts](https://github.com/ISPC-TSDWAD/Mobile-Testing-Cyberseguridad-Dev-6/actions).
- [Kanban real](https://github.com/orgs/ISPC-TSDWAD/projects/7).
- [Issues de accesibilidad](https://github.com/ISPC-TSDWAD/Mobile-Testing-Cyberseguridad-Dev-6/issues?q=label%3Aaccesibilidad).

## Pendientes identificados

Scanner completo, flujo crítico completo con TalkBack, fuente/pantalla máximas y rotación, API 21, casos TC-22/27 en entorno controlado y aportes individuales de accesibilidad que falten. SLA #53 sigue abierto. No se atribuyen a un integrante las evidencias de otra persona.
