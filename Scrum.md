# Bitacora de Ceremonias Scrum

En esta seccion documentamos el seguimiento de nuestras reuniones agiles como equipo **DEV6** durante el desarrollo de **EduTools Mobile**. Las Dailies las hacemos por videollamada corta y, cuando alguien no llega, deja su parte escrita en el grupo y se vuelca aca.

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

**Demostracion:** [video de recorrido de navegabilidad](https://github.com/ISPC-TSDWAD/Mobile-Testing-Cyberseguridad-Dev-6/blob/main/docs/video/recorrido-navegabilidad.mp4) (1 min 23 s)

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
