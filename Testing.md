# Testing — Sprint 1

**Proyecto:** EduTools Mobile · **Equipo:** DEV6 · **Sprint:** 1 (Evidencia 2)
**Repositorio:** `ISPC-TSDWAD/Mobile-Testing-Cyberseguridad-Dev-6`
**API consumida:** `ISPC-TSDWAD/ModPWeb--Dev6` (Django REST Framework + MySQL)

---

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

## 5. Sprint 2: ejecucion de las pruebas

Estado al 13/10/2026. El detalle de cada capa esta en el repositorio de la app, dentro de `docs/pruebas/`.

| Capa | Herramienta | Resultado | Detalle |
|:---|:---|:---|:---|
| Unitarias | JUnit 4 | **78 tests, 0 fallas** (`testDebugUnitTest`) | [PRUEBAS_UNITARIAS.md](https://github.com/ISPC-TSDWAD/Mobile-Testing-Cyberseguridad-Dev-6/blob/develop/docs/pruebas/PRUEBAS_UNITARIAS.md) |
| Red | MockWebServer | Incluida en las 78: `AuthRepository` (5), `UsuarioApi` (5), `AuthInterceptor` (3), `ApiErrorMapper` (11) | Mismo archivo |
| Interfaz | Espresso con `AccessibilityChecks` | 4 tests en 3 flujos (acceso, contacto y registro), 0 errores de accesibilidad. Ejecuto Gonzalo Velasco el 12/10 en un Motorola moto g85 | [EVIDENCIA_ESPRESSO.md](https://github.com/ISPC-TSDWAD/Mobile-Testing-Cyberseguridad-Dev-6/blob/develop/docs/pruebas/EVIDENCIA_ESPRESSO.md) |
| Manuales en celular | Samsung SM-A546E contra `https://dev6.pythonanywhere.com` | 9 casos, todos OK: login admin y asesor, 401, datos moviles, cierre de sesion, contrasena debil, sesion cifrada que sobrevive al cierre de la app y borrado al cerrar sesion | [PRUEBAS_MANUALES.md](https://github.com/ISPC-TSDWAD/Mobile-Testing-Cyberseguridad-Dev-6/blob/develop/docs/pruebas/PRUEBAS_MANUALES.md) |
| Accesibilidad | Accessibility Scanner | Hallazgos corregidos y re-escaneo sin sugerencias (Issue #39) | [INFORME_ACCESIBILIDAD.md](https://github.com/ISPC-TSDWAD/Mobile-Testing-Cyberseguridad-Dev-6/blob/develop/docs/accesibilidad/INFORME_ACCESIBILIDAD.md) |
| Seguridad del backend | Django `manage.py test` | 27 tests, todos OK (21 de seguridad) | Wiki de Ciberseguridad, seccion 5 |
| API | Postman con Newman | Pendiente (Issue #27) | |

Los casos de seguridad basados en politicas (CS-01 a CS-04) estan en la seccion 6.4 de la Wiki de Ciberseguridad.

