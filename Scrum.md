# Bitacora de Ceremonias Scrum

En esta seccion documentamos el seguimiento de nuestras reuniones agiles como equipo **DEV6** durante el desarrollo de **EduTools Mobile**. Las Dailies las hacemos por videollamada corta y, cuando alguien no llega, deja su parte escrita en el grupo y se vuelca aca.

---

## Sprint 2: Integracion con la API, seguridad y automatizacion de pruebas (Evidencia 3)

### Sprint Planning (Sprint 2)
**Fecha:** 06/10
**Duracion:** 1 hora 10 min.
**Participantes:** Gonzalo (Scrum Master), Jonathan, Ale, Daniela, Gerardo, Roni.
**Objetivo del Sprint:** Conectar la app al backend Django con autenticacion JWT, con CRUD real de Recursos y de Usuarios, guardar el token de forma segura y pasar de la prueba manual a la automatizada (unitaria, de red, de API y de interfaz), con auditoria de accesibilidad.

**Punto de partida.** Ya tenemos las tres devoluciones del Sprint 1: la de Proyecto Integrador II (#12, 22/09), el informe de avance (#14, 28/09) y la de Aplicaciones Moviles (#15, 02/10). Marcaron tres frentes:
- **Aplicaciones Moviles:** falta el boton de guardar en Registro.
- **Ciberseguridad:** el rol "docente" no existe, `is_staff` y `rol` no viajan como claims del JWT, y el serializer permitia escalar privilegios.
- **Testing:** falta el IEEE 829, los casos negativos y el formato valido de test case.

Planificamos el Sprint para cerrar las tres devoluciones ademas del incremento nuevo.

**Resumen de la reunion:**
- Separamos los entregables del ABP por materia y por capa de testing (unitaria, red, API, UI y accesibilidad).
- Armamos el backlog y lo repartimos por persona. Los Issues #16 a #32 quedaron formalizados en GitHub, en el Milestone "Sprint 2 - Evidencia 3".
- Estimamos con Planning Poker sobre la secuencia de Fibonacci.
- Acordamos el contrato de la base de red (`ApiClient`, `TokenStorage`, `SessionManager`, `ApiErrorMapper`) para que el resto pudiera trabajar en paralelo sin pisarse.
- Ale tomo las validaciones de formularios y el login real (#23, #24 y #25). Daniela, el token cifrado (#26). Gerardo, el CRUD de Recursos (#22). Roni, la coleccion Postman y la auditoria de accesibilidad (#27 y #28). Gonzalo, la base de red y los tests de interfaz. Jonathan, el backend, el CRUD de Usuarios y la Wiki de Ciberseguridad.

**Decisiones tecnicas del Sprint:**
- **Retrofit 2 + OkHttp** para el consumo de la API. Un interceptor agrega el token a cada pedido, asi ninguna pantalla lo maneja a mano.
- **Una sola interfaz `TokenStorage`.** El cifrado (`EncryptedSharedPreferences`) se enchufa cambiando una linea en `TokenStorageProvider`.
- **Solo HTTPS.** Se elimino la ultima excepcion de texto plano del `network_security_config.xml`.
- **Backend desplegado en PythonAnywhere** (https://dev6.pythonanywhere.com), apuntando a `main`.
- **Espresso con Screen Objects y `AccessibilityChecks` activo,** para que cada test de interfaz audite tambien la accesibilidad.

---

### Daily Standups (Sprint 2)

#### Daily 1 — 08/10
- **Gonzalo:** Actualice Gradle a 8.1 y subi el wrapper, asi todos compilamos con la misma version. Hoy arranco la base de red (`ApiClient` y `TokenStorage`).
- **Jonathan:** Relei las devoluciones de Ciberseguridad. Hoy empiezo por el backend: campos de privilegio de solo lectura y claims del JWT.
- **Ale:** Hoy sigo con las validaciones por campo de Acceso, Contacto y Registro.
- **Daniela:** Hoy investigo `EncryptedSharedPreferences` para el token cifrado.
- **Gerardo:** Hoy leo los endpoints de Recursos para armar el CRUD.
- **Roni:** Hoy armo la estructura de la coleccion Postman.

#### Daily 2 — 10/10
- **Gonzalo:** `ApiClient` con el interceptor de token andando contra MockWebServer. Hoy sigo con `SessionManager` y `ApiErrorMapper`.
- **Jonathan:** Settings del backend endurecidos para el deploy. Hoy sigo con los claims del JWT y los tests de seguridad.
- **Ale:** Validaciones de Contacto listas. Hoy sigo con Registro.
- **Daniela:** Probe `EncryptedSharedPreferences`. Falta enchufarlo cuando este la base de red de Gonzalo.
- **Gerardo:** CRUD de Recursos: ya tengo el modelo y el listado. Me falta el alta y la edicion.
- **Roni:** Casos de la coleccion Postman para login y usuarios. Hoy empiezo con el checklist de accesibilidad.

#### Daily 3 — 12/10
- **Gonzalo:** Base de red mergeada en `develop` (PR #36). Pantalla de Registro con boton Registrar y validaciones por campo en Acceso, Contacto y Registro (#23 y #24, cerrados). Tres flujos Espresso pasando en dispositivo real (PR #38).
- **Jonathan:** Login real con JWT y CRUD de Usuarios en la app (PR #37, 17 tests nuevos). En el backend, campos de privilegio de solo lectura, claims en el JWT y `set-role` solo para admin (PR #64, #65 y #66). Cerre #17, #18, #19, #32 y #39.
- **Daniela:** El cifrado del token (#26) sigue en curso. Lo enchufo en `TokenStorageProvider` ahora que la base de red esta en `develop`.
- **Gerardo:** Sigo con el CRUD de Recursos (#22): alta y edicion.
- **Roni:** Coleccion Postman (#27) con login y usuarios. Sigo con la auditoria de accesibilidad (#28).
- **Novedad:** Ale dejo el curso. Sus tareas (#23, #24 y #25) pasaron a Gonzalo y Jonathan.

#### Daily 4 — 13/10
- **Jonathan:** Tome el token cifrado (#26) y las politicas de la Wiki de Ciberseguridad (#30). Ya estan la regla de contrasena robusta con sus tests, el token en `EncryptedSharedPreferences` y la sesion que se restaura al abrir la app. Los unitarios pasan: 78 tests. Hoy sigo con la Wiki y la prueba en celular.
- **Novedad:** Daniela dejo el proyecto. Sus Issues #26 y #30 pasaron a Jonathan; quedo un comentario en cada uno para no perder el hilo.

---

### Sprint Review (Sprint 2)
> **Ejercicio de simulación de ceremonias.** La cátedra confirmó por mail que, ante la dificultad de coincidir en vivo todos los integrantes, se permite simular la dinámica de la Sprint Review y de la Sprint Retrospective para completar la documentación metodológica del Sprint 2, aclarándolo en el encabezado. Esta página se redactó el 15/10/2026 como ese ejercicio: **no hubo una reunión sincrónica con los cuatro integrantes**. El contenido refleja el estado real del proyecto (repositorios, CI, Issues y Pull Requests); los roles y los compromisos de mejora se asignaron para el ejercicio.

**Roles del ejercicio:** facilitador, Gonzalo (Scrum Master); presentan el incremento Jonathan (app, backend y seguridad), Gerardo (Recursos y multimedia), Roni (colección Postman y documentación de testing) y Gonzalo (pruebas instrumentadas, accesibilidad y release).

**Resumen de cierre del Sprint 2, al 15/10/2026**, tomado de los repositorios, el CI y los Issues. Es el estado de la entrega.

**Entregado y verificado**
- **App móvil:** login real con JWT y roles leídos del token, CRUD de Usuarios (solo admin; el asesor recibe 403), CRUD de Recursos contra la API, Registro con botón y contraseña robusta, token en `EncryptedSharedPreferences` y sesión que se restaura al abrir la app (Issues #22 a #26).
- **Tema y vista previa (PR #48):** selector Claro / Oscuro / Según el sistema, guardado y aplicado a todas las pantallas, y vista previa del contenido HTML y del enlace en el detalle del recurso, con WebView sin JavaScript ni acceso a archivos y enlaces solo HTTPS. Revisado y aprobado por Gonzalo.
- **Backend:** campos de privilegio de solo lectura, `is_staff` y `rol` como claims del JWT, `set-role` solo para admin, protección de perfiles ajenos y copia de plantillas con los cambios del asesor. Desplegado en PythonAnywhere desde `main` (`9d12b47`); la [verificación en el servidor](Verificacion-Despliegue-2026-10-14) dio 29 comprobaciones OK, 0 fallas y 1 omitida.
- **Ciberseguridad:** políticas con responsable y frecuencia de revisión, relación con los requerimientos, autorización por rol, logs y casos de prueba, en la [Wiki de Ciberseguridad](Ciberseguridad) (Issue #30).
- **Testing:** 113 tests JVM, 21 instrumentados (Espresso, `AccessibilityChecks` en 11 pantallas y UI Automator), Newman con 47 requests y 208 comprobaciones (4 fallas de latencia, 0 funcionales), 13 comprobaciones del rol maquetador, planilla de 41 casos, matriz de trazabilidad e informe de accesibilidad. Detalle en [Testing](Testing).
- **Release 0.2.0:** APK firmado, con R8 y reducción de recursos, publicado con su SHA-256 en [v0.2.0-sprint2](https://github.com/ISPC-TSDWAD/Mobile-Testing-Cyberseguridad-Dev-6/releases/tag/v0.2.0-sprint2). El cierre se integró en `main` por los PR #55, #56 y #57.
- **CI:** el workflow de GitHub Actions corre en verde sobre `develop` y `main`.
- **Milestone "Sprint 2 - Evidencia 3":** 26 Issues cerrados y 6 abiertos.

**Quedó pendiente (se arrastra o se asigna)**
- Video grupal de 3 minutos y video de la explicación de seguridad (Issue #31); el APK y la release ya están publicados.
- Escucha con TalkBack del flujo completo, Accessibility Scanner en las pantallas restantes y compatibilidad en API 21 (el emulador no llegó a iniciar en la PC usada).
- Casos TC-22 (sin catálogos) y TC-27 (listado vacío) en entorno controlado.
- Casos manuales 10 a 18 (tema y vista previa) en el celular, en claro y oscuro.
- Issue #28 (auditoría de accesibilidad, abierto por lo anterior) y bug de latencia #53 (login y alta de usuario sobre los 800 ms). Los Issues #27, #29 y #52 ya están cerrados.
- Renovación automática del access token y revocación de sesión (quedan para el Sprint 3: al vencer, se vuelve a iniciar sesión).
- Política PSM-11 (ofuscación del release): implementada con R8 en la release 0.2.0; su responsable figura en la wiki de [Ciberseguridad](Ciberseguridad).

**Cambios en el equipo:** Ale dejó el curso durante el Sprint 2 y Daniela poco después; sus Issues pasaron a Gonzalo y Jonathan (ver Daily 3 y Daily 4).

**Conclusiones del ejercicio**
- El incremento cumple la Definition of Done en lo técnico: aplicación conectada al backend por HTTPS, CRUD de Recursos y Usuarios, autenticación con JWT y roles, pruebas automatizadas, accesibilidad, release publicada y documentación en `main`.
- Los puntos abiertos del Definition of Done son el video grupal, la escucha con TalkBack del flujo completo, la compatibilidad con Android 5 (API 21) y la latencia del login (Issue #53). Se resuelven antes de la defensa y se siguen en los Issues #28, #31 y #53.
- Gerardo y Roni todavía tienen que reportar un hallazgo de accesibilidad propio como Issue.

---

### Sprint Retrospective (Sprint 2)
> **Ejercicio de simulación de ceremonias.** La cátedra confirmó por mail que, ante la dificultad de coincidir en vivo todos los integrantes, se permite simular la dinámica de la Sprint Review y de la Sprint Retrospective para completar la documentación metodológica del Sprint 2, aclarándolo en el encabezado. Esta página se redactó el 15/10/2026 como ese ejercicio: **no hubo una reunión sincrónica con los cuatro integrantes**. El contenido refleja el estado real del proyecto (repositorios, CI, Issues y Pull Requests); los roles y los compromisos de mejora se asignaron para el ejercicio.

El tablero [Retrospectiva Sprint 2 - DEV6 EduTools (IdeaBoardz)](https://ideaboardz.com/for/Retrospectiva%20Sprint%202%20-%20DEV6%20EduTools/5836322) reúne las tarjetas del ejercicio, armadas a partir de lo documentado durante el Sprint (Dailies, Issues y Pull Requests).

**Roles del ejercicio:** facilitador, Gonzalo (Scrum Master); escriba, Jonathan; participantes, Gerardo y Roni.

**Salió bien**
- Definir primero la base de red y su contrato (`ApiClient`, `TokenStorage`, `SessionManager`) permitió que login, usuarios y recursos avanzaran en paralelo.
- Cada cambio entró por Pull Request a `develop` con revisión de otra persona.
- Pasamos de la prueba manual a tests automatizados: unitarios, de red y Espresso en dispositivo real.
- El backend quedó desplegado por HTTPS y la app se conecta sin excepciones de texto plano.
- El Accessibility Scanner marcó fallas reales (toolbar, contraste, perfil) y las corregimos.

**Hay que mejorar**
- Varias tareas arrancaron tarde y se juntaron en los últimos días, igual que en el Sprint 1.
- La salida de Ale a mitad de Sprint obligó a redistribuir tareas sobre la marcha.
- Varios tenían el mail sin vincular a GitHub y sus commits no figuraban (#16).
- Los Issues se cargaron todos juntos el 12/10. El tablero tiene que ir al día durante el Sprint.

**Acciones para el próximo Sprint**
1. Crear y asignar los Issues el primer día del Sprint.
2. Verificar el mail de GitHub de cada uno antes de empezar a commitear.
3. Dailies cortas, tres veces por semana, con registro escrito en el grupo.
4. Integrar a `develop` cada tarea terminada, sin esperar al último día.

**Compromisos de mejora para el Sprint 3 (ejercicio)**

| Acción | Responsable | Desde cuándo |
|:---|:---|:---|
| Crear y asignar los Issues el primer día del Sprint | Gonzalo (Scrum Master) | Inicio del Sprint 3 |
| Verificar que el mail de GitHub esté vinculado antes de commitear | Cada integrante; revisión del Scrum Master | Antes del primer commit |
| Dailies cortas, tres veces por semana, con registro escrito en el grupo | Gonzalo, con registro de Jonathan | Primera semana |
| Integrar a `develop` cada tarea terminada, con Pull Request revisado por otra persona | Todos | Durante todo el Sprint |

---

### Definition of Done (Sprint 2)
Estado al 15/10/2026:

- [x] La app compila, genera el APK y se conecta al backend desplegado por HTTPS. *(APK 0.2.0 firmado publicado en la release `v0.2.0-sprint2`.)*
- [x] Login real con JWT y CRUD de Recursos y de Usuarios funcionando contra la API.
- [ ] Todos los tests automatizados pasan (unitarios, red, Espresso y Postman con Newman). *(Pasan 113 JVM y 21 instrumentados; Newman: 204 de 208 comprobaciones, con 4 fallas de tiempo en login y alta de usuario, Issue #53.)*
- [ ] Cada integrante es autor de al menos un test automatizado y de un hallazgo de accesibilidad. *(Falta verificar los aportes de Gerardo y de Roni.)*
- [ ] Todos los integrantes tienen commits propios en `main`. *(Falta verificarlo para quienes siguen en el equipo.)*
- [x] Wiki actualizada: Scrum, Testing y Ciberseguridad. *(Publicadas, junto con la Bitácora.)*
- [ ] Release publicada con el APK y video grupal enlazado. *(Release y APK publicados; falta el video grupal.)*

---

## Sprint 1: Fundamentos y Navegacion (Evidencia 2)

### Sprint Planning (Sprint 1)
**Fecha:** 01/09
**Duracion:** 1 hora 40 min.
**Participantes:** Gonzalo (Scrum Master), Jonathan, Ale, Daniela, Gerardo, Roni.
**Objetivo del Sprint:** Dejar armada la estructura de navegacion completa de la app Android, con las diez Activities alcanzables desde el Home y el traspaso de informacion funcionando, mas el Plan de Pruebas y la documentacion de Ciberseguridad. Sin integracion con la API todavia.

**Punto de partida.** EduTools Mobile es el cliente Android de la aplicacion web que ya construimos en el modulo Programador Web. El backend Django, el modelo de datos y la API REST vienen de ahi y no se discuten en este Sprint: el trabajo es llevar esa misma aplicacion al telefono.

**Resumen de la reunion:**
- Leimos el enunciado del ABP y separamos los entregables por materia, porque este Sprint toca cuatro: Aplicaciones Moviles, Testeador de Software, Ciberseguridad y Proyecto Integrador II.
- Derivamos las historias moviles de las del proyecto web, con el prefijo `HUM` para mantener la trazabilidad entre unas y otras.
- Estimamos con Planning Poker sobre la secuencia de Fibonacci.
- Repartimos las tareas `#TK01` a `#TK20` y cerramos el compromiso en 36 SP.

**Decisiones tecnicas del Sprint:**
- **Java.** Lo pide el enunciado de forma explicita.
- **Activities con `parentActivityName`, en lugar de Navigation Component.** El enunciado evalua la relacion padre-hijo entre pantallas, y declararla en el manifiesto la deja visible.
- **`Serializable` para el traspaso entre Activities.** Los objetos que movemos son chicos. Queda anotado como deuda tecnica el pase a `Parcelable` si el Sprint 2 mueve listas grandes.
- **`DatosDemo` como fuente de datos estaticos.** Los modelos espejan campo por campo los serializers de Django, asi el Sprint 2 solo cambia el origen de los datos y no toca los adapters.
- **`minSdk 21`,** por el requerimiento de compatibilidad de la catedra.

---

### Daily Standups (Sprint 1 - Semana 1)

#### Daily 1 — 03/09
- **Jonathan:** Proyecto creado en Android Studio con el paquete `ar.edu.ispc.edutools` y `minSdk 21`. Hoy sigo con `app/build.gradle` y las dependencias de Material, RecyclerView y CardView.
- **Ale:** Hoy arranco con `BaseActivity`. Necesito el proyecto base de Jonathan para no armar uno en paralelo.
- **Gonzalo:** Revise los serializers del backend para copiar los campos exactos. Hoy escribo `Recurso` y `UsuarioItem`.
- **Daniela:** Hoy paso los colores institucionales a `colors.xml` y verifico contraste.
- **Gerardo:** Hoy arranco con la Activity de multimedia.
- **Roni:** Hoy armo el indice y el alcance del Plan de Pruebas.

#### Daily 2 — 05/09
- **Jonathan:** Configuracion de Gradle terminada y manifiesto con las diez Activities declaradas. Tambien quedo el `network_security_config.xml` prohibiendo trafico en texto plano.
- **Ale:** `BaseActivity` lista, con la Toolbar y la navegacion Up centralizadas para no repetir codigo en cada pantalla. Hoy maqueto `LoginActivity`.
- **Gonzalo:** Modelos terminados y `DatosDemo` cargado con seis recursos y seis usuarios. Hoy arranco `RecursoAdapter` y el RecyclerView.
- **Daniela:** Tokens en `colors.xml` y `themes.xml`. El secundario sobre fondo blanco no llegaba a AA, lo oscureci y ahora pasa.
- **Gerardo:** Iconos vectoriales en curso, los hacemos propios para no depender de licencias de terceros.
- **Roni:** Plan de Pruebas con objetivo, alcance y criterios de entrada y salida. Sin pantallas terminadas dejo los pasos de los casos planteados y los completo despues.

#### Daily 3 — 08/09
- **Jonathan:** Review de la rama de Ale hecha. Acordamos que el `AndroidManifest.xml` lo toque una sola persona, para evitar conflictos de merge.
- **Ale:** Login y Home terminados, con las cinco tarjetas de navegacion y el cierre de sesion que limpia la pila. El nombre del usuario viaja del Login al Home por `Intent`.
- **Gonzalo:** Listado de recursos andando con RecyclerView. Hoy conecto el detalle y pruebo el traspaso con `Serializable`.
- **Daniela:** Contraste corregido. Hoy arranco `UsuariosActivity` y su adapter.
- **Gerardo:** Ocho vectores terminados entre iconos e imagen institucional.
- **Roni:** Doce casos planificados. Hoy los cruzo contra las HU para que no quede requerimiento sin cubrir.

---

### Daily Standups (Sprint 1 - Semana 2)

#### Daily 4 — 10/09
- **Gonzalo:** Detalle de recurso andando, recibe titulo, tipo, categoria, asignatura, descripcion y autor. Hoy hago el formulario de alta con los tres Spinner.
- **Ale:** Recorri las diez pantallas con el boton de atras y con la flecha de la Toolbar. Corregi en el manifiesto un padre mal declarado.
- **Daniela:** Listado de usuarios y perfil terminados. El estado va como texto ademas de color, porque solo con color no pasa accesibilidad.
- **Gerardo:** Multimedia con `VideoView` y `MediaController`. El mp4 todavia no esta, asi que la pantalla avisa si falta el archivo en lugar de romper.
- **Jonathan:** Hoy reviso las ramas y preparo el merge a `develop`.
- **Roni:** Los casos quedan planificados, la ejecucion formal va en el Sprint 2 cuando haya funcionalidad integrada. De los recorridos exploratorios salieron dos observaciones de accesibilidad, las cargo como Issues.

#### Daily 5 — 12/09
- **Gerardo:** Contacto y Quienes Somos terminadas. Cada campo del formulario abre el teclado que corresponde a su tipo de dato.
- **Roni:** Probada en emulador con API 21: instala y se recorre completo. El icono de la app no se ve bien en launchers viejos por ser un vector, habria que generar los `mipmap` con Image Asset.
- **Daniela:** Necesito las pantallas finales para capturar el ANEXO II.
- **Gonzalo:** Formulario de recurso terminado. Hoy me pongo con la Wiki y el video de navegabilidad.
- **Ale:** Cerrado de mi lado.
- **Jonathan:** Hoy verifico que compile todo junto despues del merge.

#### Daily 6 — 15/09 (dia de cierre)
- **Gonzalo:** Wiki publicada. Recordatorio de que la entrega cierra 23:59 y quedan ramas sin pushear.
- **Jonathan:** Integracion compilando. Para la Retro: las ramas `feature/` salen del commit inicial, asi que ninguna compila por separado. Recien con el merge a `develop` queda el proyecto armado.
- **Roni:** Los doce casos quedaron planificados y la planilla esta en `docs/`. Las columnas de resultado se completan en el Sprint 2.
- **Daniela, Gerardo, Ale:** Ramas pusheadas.

---

### Sprint Review (Sprint 1)
**Fecha:** 15/09
**Duracion:** 55 min.
**Participantes:** todo el equipo.

**Incremento presentado:**
- Las diez Activities navegables desde el Home, todas con retorno garantizado a su pantalla padre por flecha de Toolbar y por boton fisico.
- Traspaso de informacion verificado en dos recorridos completos: Login hacia Home con el nombre del usuario, y Recursos hacia Detalle con el objeto entero.
- Modulo de recursos con listado, ficha de detalle y formulario de alta con sus Spinner.
- Modulo de usuarios con listado y perfil, con el estado comunicado por texto y no solo por color.
- Guia multimedia con reproductor de video e imagen institucional, y pantallas de contacto e institucional.
- Interfaz con los design tokens institucionales, contraste verificado en AA y areas tactiles de 48 dp.
- Plan de Pruebas con sus doce casos planificados y el formato de reporte de bugs, listos para ejecutarse sobre la funcionalidad integrada del Sprint 2.
- Documentacion de Ciberseguridad con las politicas del cliente movil y la fundamentacion de JWT.

**Demostracion:** [video de recorrido de navegabilidad](https://drive.google.com/file/d/193K4IP9BwwjeN6Mn-tMd8QOG3UiY6Efv/view?usp=drive_link) (1 min 23 s)

**Pendientes que quedan asentados:**
- El `.mp4` de la guia multimedia no llego a entrar en el Sprint. La pantalla queda avisando que falta el archivo, sin romper.
- El icono de la aplicacion sigue siendo un vector. Hay que generar los `mipmap` con Image Asset para los launchers de Android 5 y 6.

---

### Sprint Retrospective (Sprint 1)
**Fecha:** 15/09
**Duracion:** 40 min.

**Lo que salio bien:**
- Centralizar la Toolbar y la navegacion Up en `BaseActivity` nos ahorro repetir el mismo codigo en nueve pantallas.
- El acuerdo de que el `AndroidManifest.xml` lo toque una sola persona nos evito los conflictos de merge que habiamos tenido en el modulo web con el `app.module.ts`.
- Copiar los campos de los serializers tal cual hizo que los modelos del movil calcen sin traducciones intermedias.
- Las observaciones de accesibilidad salieron durante el desarrollo y no al final, asi que se corrigieron en el momento.

**Lo que hay que mejorar:**
- Llegamos al ultimo dia con tres ramas sin pushear. Varios dejaron el commit para el final y eso puso en riesgo el requisito de que todos tengan confirmaciones propias.
- Las ramas `feature/` salen todas del commit inicial, asi que ninguna compila por separado. Para el corrector que clone una rama suelta eso se ve como un proyecto roto.
- Dependimos de que Daniela esperara las pantallas terminadas para capturar el ANEXO II, y eso la dejo bloqueada casi una semana.
- El `.mp4` de la guia multimedia quedo afuera por no haberlo pedido al inicio del Sprint.

**Plan de accion para el Sprint 2:**
1. Integrar a `develop` a medida que se termina cada tarea, y no todo junto el ultimo dia.
2. Crear las ramas `feature/` desde `develop` ya configurado, para que cada una compile sola.
3. Resolver antes de integrar los tres hallazgos del relevamiento de la API: la falta de paginacion en los listados, el doble formato de respuesta de error y el comportamiento del `PATCH` sobre recursos.
4. Reemplazar `DatosDemo` por el consumo real con JWT, arrancando por el Login.
5. Evaluar el pase de `Serializable` a `Parcelable` si los listados crecen.
6. Cerrar los dos pendientes de la Review en la primera semana: el `.mp4` y los `mipmap` del icono.

---

### Definition of Done acordada para el Sprint 1

La definimos en la Planning y la revisamos punto por punto en la Review.

- [x] El proyecto Android compila y genera la APK de depuracion sin errores.
- [x] Las diez Activities son alcanzables desde el Home y todas retornan a su padre.
- [x] El traspaso de informacion esta verificado en los dos recorridos previstos.
- [x] Todos los integrantes tienen commits propios desde su cuenta de GitHub.
- [x] La rama de entrega contiene el codigo y la documentacion solicitada.
- [x] La Wiki tiene publicadas las paginas de Home, Historias de Usuario, Requerimientos, Scrum, Testing y Ciberseguridad.
- [x] El Plan de Pruebas tiene sus doce casos planificados, con precondicion, pasos y resultado esperado.
- [ ] El ANEXO II de la documentacion formal contiene las capturas de las diez Activities.
- [x] El video de recorrido de navegabilidad esta grabado y enlazado.
- [ ] El tablero Kanban tiene los Issues `#US` y `#TK` distribuidos en sus columnas.

Los tres puntos sin cerrar quedaron asentados en la Review y se arrastran como primera tarea del Sprint 2.

---

## Sprint 0: Relevamiento (heredado del modulo Programador Web)

El Sprint 0 se corrio en el repositorio [ModPWeb--Dev6](https://github.com/ISPC-TSDWAD/ModPWeb--Dev6) y dejo el modelo relacional, el script SQL y la API Django validada. No lo repetimos aca: el cliente movil parte de ese resultado y espeja sus modelos.

---
*Bitacora mantenida por el equipo DEV6.*
