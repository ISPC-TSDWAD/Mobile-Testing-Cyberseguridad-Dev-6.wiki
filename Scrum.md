# Bitacora de Ceremonias Scrum

En esta seccion documentamos el seguimiento de nuestras reuniones agiles como equipo **DEV6** durante el desarrollo de **EduTools Mobile**. Las Dailies las hacemos por videollamada corta y, cuando alguien no llega por horario laboral, deja su parte escrita en el grupo y se vuelca aca.

---

## Sprint 1: Fundamentos y Navegacion (Evidencia 2)

### Sprint Planning (Sprint 1)
**Fecha:** 01/09
**Duracion:** 1 hora 40 min.
**Participantes:** Gonzalo (Scrum Master), Jonathan, Ale, Daniela, Gerardo, Roni.
**Objetivo del Sprint:** Dejar armada la estructura de navegacion completa de la app Android, con las diez Activities alcanzables desde el Home y el traspaso de informacion funcionando, mas el Plan de Pruebas y la documentacion de Ciberseguridad. Sin integracion con la API todavia.

**Resumen de la reunion:**
- Arrancamos leyendo el enunciado del ABP y separando los entregables por materia, porque este Sprint toca cuatro: Aplicaciones Moviles, Testeador de Software, Ciberseguridad y Proyecto Integrador II.
- *Gonzalo* planteo reutilizar el backend Django y el modelo de datos del Sprint 0 en vez de rehacerlos. Nadie se opuso, pero *Jonathan* pidio dejar documentada la trazabilidad entre las HU web y las moviles para que el corrector no piense que es contenido copiado sin criterio. De ahi salio el prefijo `HUM`.
- Se estimo con Planning Poker sobre Fibonacci. Las unicas dos que generaron discusion fueron HUM-04 (traspaso de datos) y HUM-09 (accesibilidad), que arrancaron con votos de 3 y 8 y cerraron en 5 despues de que *Roni* explicara todo lo que entra en accesibilidad ademas del `contentDescription`.
- *Roni* pidio quedarse con QA en lugar de tomar pantallas, porque le interesa la materia de Testeador y queria armar el Plan de Pruebas en serio.
- *Daniela* se ofrecio para los design tokens y el ANEXO II de capturas, y aviso que iba a necesitar las pantallas terminadas antes del 12 para poder capturarlas.
- Cerramos con el reparto de las tareas `#TK01` a `#TK20` y el compromiso de 36 SP.

**Decisiones tecnicas que salieron de la Planning:**
- **Java y no Kotlin.** La catedra lo pide explicito en el enunciado, no hubo debate.
- **Activities y no Navigation Component.** *Ale* propuso Navigation Component porque es lo que se usa hoy, pero *Jonathan* argumento que el enunciado evalua la relacion padre-hijo entre pantallas y que con `parentActivityName` en el manifiesto eso queda declarado y visible para el corrector. Se acepto la propuesta de Jonathan.
- **`Serializable` y no `Parcelable`.** Sabemos que `Parcelable` rinde mejor, pero los objetos que pasamos son chicos y `Serializable` se lee mas claro en la defensa. Queda anotado como deuda tecnica por si el Sprint 2 mueve listas grandes.
- **`DatosDemo` como fuente unica de datos estaticos.** La idea es que los modelos espejen exactamente la respuesta de la API, asi el Sprint 2 solo cambia el origen y no toca los adapters.
- **`minSdk 21`.** Nos obliga a verificar APIs antes de usarlas, pero entra en el requerimiento de compatibilidad.

---

### Daily Standups (Sprint 1 - Semana 1)

#### Daily 1 — 03/09
- **Jonathan:** Ayer arme el proyecto en Android Studio con el paquete `ar.edu.ispc.edutools` y `minSdk 21`. Hoy sigo con el `app/build.gradle` y las dependencias de Material, RecyclerView y CardView. Sin bloqueos.
- **Ale:** Todavia no arranque con codigo, estuve leyendo como funciona `parentActivityName`. Hoy empiezo con la `BaseActivity`. Bloqueo: necesito que Jonathan suba el proyecto base para no armar uno propio en paralelo.
- **Gonzalo:** Revise los serializers de Django del Sprint 0 para copiar los campos exactos. Hoy escribo `Recurso` y `UsuarioItem`. Sin bloqueos.
- **Daniela:** Saque los colores institucionales de la hoja de estilos de Canvas. Hoy los paso a `colors.xml` y verifico contraste.
- **Gerardo:** Nada todavia, tuve turno laboral. Hoy arranco a mirar como se usa `VideoView`.
- **Roni:** Estuve leyendo el material de Testeador para el formato del Plan de Pruebas. Hoy armo el indice y el alcance.

#### Daily 2 — 05/09
- **Jonathan:** Termine la configuracion de Gradle y el manifiesto con las diez Activities declaradas. Tambien deje el `network_security_config.xml` prohibiendo trafico en texto plano. Hoy hago review de lo que suba Ale.
- **Ale:** `BaseActivity` lista, con la Toolbar y el Up centralizados asi no repetimos codigo en cada pantalla. Hoy maqueto `LoginActivity`. Sin bloqueos.
- **Gonzalo:** Modelos terminados y `DatosDemo` cargado con seis recursos y seis usuarios de ejemplo. Hoy arranco con `RecursoAdapter` y el RecyclerView.
- **Daniela:** Los tokens estan en `colors.xml` y `themes.xml`. Encontre un problema: el color secundario institucional sobre fondo blanco da 3.8:1 y no llega a AA. Lo oscurezco dos tonos y lo consulto con Roni.
- **Gerardo:** Arranque los iconos vectoriales. Voy a hacerlos propios en vez de bajar los de Material, para no tener problema de licencia en la defensa.
- **Roni:** Plan de Pruebas con objetivo, alcance y criterios de entrada y salida. Hoy sigo con la clasificacion de defectos. Bloqueo: sin pantallas no puedo escribir los pasos de los casos, voy a dejarlos planteados y los completo cuando esten.

#### Daily 3 — 08/09
- **Jonathan:** Aprobe el PR de Ale. Aviso para todos: el `AndroidManifest.xml` lo toco solo yo, si necesitan declarar algo me lo piden, porque si lo editamos tres a la vez el merge va a ser un problema.
- **Ale:** Login y Home terminados, con las cinco tarjetas de navegacion y el cierre de sesion que limpia la pila. El nombre del usuario viaja del Login al Home por `Intent`. Hoy reviso que todas las pantallas vuelvan bien al padre.
- **Gonzalo:** Listado de recursos andando con RecyclerView. Hoy conecto el detalle y pruebo el traspaso con `Serializable`.
- **Daniela:** Contraste corregido, ahora da 4.9:1. Hoy arranco `UsuariosActivity` y el adapter.
- **Gerardo:** Iconos terminados, son ocho vectores. Hoy arranco la Activity de multimedia.
- **Roni:** Doce casos de prueba planificados en la planilla. Hoy los cruzo contra las HU para ver que no quede ningun requerimiento sin cubrir.

---

### Daily Standups (Sprint 1 - Semana 2)

#### Daily 4 — 10/09
- **Gonzalo:** Detalle de recurso andando, pasa titulo, tipo, categoria, asignatura, descripcion y autor. Hoy hago el formulario de alta con los tres Spinner.
- **Ale:** Recorri las diez pantallas con el boton de atras y con la flecha de la Toolbar, las dos hacen lo mismo. Encontre que Perfil de Usuario volvia al Home en vez de al listado, ya lo corregi en el manifiesto con Jonathan.
- **Daniela:** Listado de usuarios y perfil terminados. Puse el estado como texto ademas del color, porque Roni marco que solo con color no pasa accesibilidad.
- **Gerardo:** Multimedia con `VideoView` y `MediaController`. Problema: no tenemos el mp4 todavia. Deje la pantalla mostrando un aviso si el archivo no esta, asi no crashea.
- **Jonathan:** Hoy me pongo con la revision de las ramas y a preparar el merge a `develop`.
- **Roni:** Los casos quedan planificados, la ejecucion formal va en el Sprint 2 cuando haya funcionalidad integrada. Igual estuve haciendo recorridos exploratorios sobre lo que ya esta y salieron dos observaciones de accesibilidad, las cargo como Issues.

#### Daily 5 — 12/09
- **Gerardo:** Contacto y Quienes Somos terminadas. Los cuatro campos del formulario abren el teclado que corresponde a cada tipo de dato.
- **Roni:** Probe la app en un emulador con API 21. Instala y se recorre completo. Una sola cosa: el icono de la app no se ve bien en algunos launchers viejos porque es un vector, habria que generar los `mipmap` con Image Asset.
- **Daniela:** Necesito las pantallas finales hoy para capturar el ANEXO II. Gerardo ya me paso las suyas.
- **Gonzalo:** Formulario de recurso terminado. Hoy me pongo con la Wiki y el video de navegabilidad.
- **Ale:** Todo cerrado de mi lado. Me ofrezco para ayudar con lo que falte.
- **Jonathan:** Hoy reviso que compile todo junto despues del merge.

#### Daily 6 — 15/09 (dia de cierre)
- **Gonzalo:** Wiki publicada y video grabado. Aviso: la entrega cierra 23:59, el que no pusheo su rama que lo haga ahora.
- **Jonathan:** Rama integrada y compilando. Un tema para la Retro: `feature/ale-corva` sale del commit inicial, asi que sola no compila porque no tiene el `build.gradle`. Recien con el merge a `develop` queda el proyecto armado.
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

**Demostracion:** video de recorrido de navegabilidad — *(pegar enlace)*

**Pendientes que quedan asentados:**
- El `.mp4` de la guia multimedia no llego a entrar en el Sprint. La pantalla queda avisando que falta el archivo, sin romper.
- El icono de la aplicacion sigue siendo un vector. Hay que generar los `mipmap` con Image Asset para los launchers de Android 5 y 6.

---

### Sprint Retrospective (Sprint 1)
**Fecha:** 15/09
**Duracion:** 40 min.

**Lo que salio bien:**
- Centralizar la Toolbar y la navegacion Up en `BaseActivity` nos ahorro repetir el mismo codigo en nueve pantallas. Fue la mejor decision tecnica del Sprint.
- El acuerdo de que el `AndroidManifest.xml` lo toque una sola persona nos evito los conflictos de merge que habiamos sufrido en el modulo web con el `app.module.ts`.
- Haber copiado los campos de los serializers de Django tal cual hizo que los modelos del movil calcen sin traducciones raras.
- Roni levanto los problemas de accesibilidad mientras se desarrollaba y no al final, asi que se corrigieron en el momento.

**Lo que hay que mejorar:**
- Llegamos al ultimo dia con tres ramas sin pushear. Varios dejaron el commit para el final y eso puso en riesgo el requisito de que todos tengan confirmaciones propias.
- Las ramas `feature/` salen todas del commit inicial, asi que ninguna compila por separado. Para el corrector que clone una rama suelta eso se ve como un proyecto roto.
- Dependimos de que Daniela esperara las pantallas terminadas para capturar el ANEXO II, y eso la dejo bloqueada casi una semana.
- El video quedo afuera por no haberlo pedido al inicio.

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
- [ ] El ANEXO II del IEEE 830 contiene las capturas de las diez Activities.
- [ ] El video de recorrido de navegabilidad esta grabado y enlazado.
- [ ] El tablero Kanban tiene los Issues `#US` y `#TK` distribuidos en sus columnas.

Los tres puntos sin cerrar quedaron asentados en la Review y se arrastran como primera tarea del Sprint 2.

---

## Sprint 0: Relevamiento (heredado del modulo Programador Web)

El Sprint 0 se corrio en el repositorio [ModPWeb--Dev6](https://github.com/ISPC-TSDWAD/ModPWeb--Dev6) y dejo el modelo relacional, el script SQL y la API Django validada. No lo repetimos aca: este Sprint parte de ese resultado y lo unico que hicimos fue verificar que el contrato de los endpoints siguiera vigente antes de espejar los modelos en el cliente movil.

---
*Bitacora mantenida por el equipo DEV6.*
