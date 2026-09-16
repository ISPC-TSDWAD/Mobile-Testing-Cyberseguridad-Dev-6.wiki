# Historias de Usuario — EduTools Mobile

**Equipo:** DEV6 · **Sprint:** 1 (Evidencia 2)

Las historias de usuario de la aplicacion movil se derivan de los requerimientos relevados en el Sprint 0 del modulo Programador Web y de los requerimientos funcionales propios del cliente movil. Mantienen la trazabilidad con las historias del proyecto web (`HU-01` a `HU-08` del repositorio `ModPWeb--Dev6`) y se identifican con el prefijo **HUM** para distinguirlas.

> **Nomenclatura para GitHub.** Cada historia se carga como *Issue* con el titulo `#US01 Como <rol> quiero <accion> para <beneficio>` y los criterios de aceptacion en el cuerpo. Cada tarea se carga como *Issue* con el titulo `#TK01 <accion tecnica>` y se vincula a su historia.

---

## Product Backlog movil

| ID | Historia de Usuario | Trazabilidad web | SP | MoSCoW | Sprint |
|:---:|:---|:---:|:---:|:---:|:---:|
| **HUM-01** | Como usuario, quiero contar con una pantalla de acceso en la aplicacion movil, para iniciar sesion desde mi telefono con las mismas credenciales que uso en la web. | HU-01 | 3 | Must Have | 1 |
| **HUM-02** | Como asesor pedagogico, quiero un menu principal con los modulos de la aplicacion, para llegar a cualquier seccion en un solo toque. | — | 3 | Must Have | 1 |
| **HUM-03** | Como usuario, quiero poder volver siempre a la pantalla anterior, para no quedar atrapado en una seccion de la aplicacion. | — | 2 | Must Have | 1 |
| **HUM-04** | Como asesor pedagogico, quiero que al tocar un elemento de una lista se abra su detalle con los mismos datos, para consultar la ficha completa sin volver a buscarlo. | HU-02 | 5 | Must Have | 1 |
| **HUM-05** | Como asesor pedagogico, quiero ver el catalogo de recursos pedagogicos en mi telefono, para consultar las plantillas institucionales fuera del escritorio. | HU-02 | 5 | Must Have | 1 |
| **HUM-06** | Como administrador, quiero ver el listado de usuarios con su rol y estado, para controlar los accesos desde el movil. | HU-07 | 5 | Must Have | 1 |
| **HUM-07** | Como asesor pedagogico, quiero ver una guia multimedia con video e imagenes de los estandares institucionales, para entender como se aplica cada componente. | — | 3 | Must Have | 1 |
| **HUM-08** | Como usuario, quiero una pantalla de contacto, para escribirle a la mesa de ayuda cuando algo no funciona. | — | 3 | Must Have | 1 |
| **HUM-09** | Como usuario con baja vision, quiero que la aplicacion sea utilizable con lector de pantalla y texto ampliado, para poder trabajar en igualdad de condiciones. | RNF2 | 5 | Must Have | 1 |
| **HUM-10** | Como usuario con un telefono antiguo, quiero que la aplicacion funcione en Android 5.0, para no quedar excluido por el equipo que tengo. | RNF nuevo | 2 | Must Have | 1 |
| **HUM-11** | Como usuario, quiero que mi ingreso a la aplicacion movil se valide de forma segura en el servidor, para proteger mis datos. | HU-06 | 8 | Must Have | 2 |
| **HUM-12** | Como asesor pedagogico, quiero crear, editar y eliminar recursos desde la aplicacion movil, para trabajar sin depender de la computadora. | HU-08 | 8 | Must Have | 2 |

**Total Sprint 1:** 36 SP · **Total Sprint 2:** 16 SP

---

## Criterios de aceptacion

### HUM-01 — Pantalla de acceso

- La aplicacion abre en `LoginActivity`, con campos de usuario y contrasena y un boton Ingresar.
- El campo de contrasena oculta los caracteres y ofrece un control para mostrarlos.
- Al presionar Ingresar, la aplicacion abre el Home y lleva consigo el nombre ingresado.
- Al presionar retroceso desde el Home, la aplicacion se cierra y no regresa al formulario de acceso.
- *(Sprint 2)* Con los campos vacios, la accion se bloquea y los campos requeridos se resaltan.

### HUM-02 — Menu principal

- El Home saluda al usuario con el nombre recibido de la pantalla de acceso.
- Se muestran cinco accesos: Recursos pedagogicos, Usuarios, Guia multimedia, Contacto y Quienes somos.
- Cada acceso abre su Activity en un solo toque.
- El Home ofrece un control para cerrar sesion que devuelve al acceso y limpia la pila de navegacion.

### HUM-03 — Retorno a la Activity padre

- Toda Activity distinta del acceso y del Home muestra una flecha de retroceso en la Toolbar.
- La flecha y el retroceso del sistema producen el mismo resultado.
- Las pantallas de detalle regresan a su listado, y los listados regresan al Home.
- La jerarquia queda declarada con `android:parentActivityName` en el manifiesto, de modo que se reconstruye correctamente aun entrando desde fuera de la aplicacion.

### HUM-04 — Traspaso de informacion entre Activities

- Al tocar un recurso del listado, el detalle muestra el mismo titulo, tipo, categoria, asignatura, descripcion y autor que la fila seleccionada.
- Al tocar un usuario del listado, el perfil muestra el mismo nombre, username, correo, rol y estado.
- El traslado se realiza con `Intent.putExtra()` sobre objetos que implementan `Serializable`; no se usan variables estaticas ni singletons.
- El titulo de la Toolbar del detalle refleja el elemento seleccionado.

### HUM-05 — Catalogo de recursos

- El listado muestra cada recurso con titulo, tipo legible y asignatura.
- Un encabezado indica la cantidad total de recursos disponibles.
- La pantalla ofrece un boton de accion flotante que abre el formulario de nuevo recurso.
- *(Sprint 2)* Los datos provienen de `GET /api/pedagogia/recursos/`.

### HUM-06 — Listado de usuarios

- Cada fila muestra nombre completo, rol legible y estado.
- El estado se comunica con texto, no unicamente con color.
- Un encabezado indica la cantidad total de usuarios registrados.
- *(Sprint 2)* Los datos provienen de `GET /api/users/`, contemplando que el permiso `IsAdminOrOwner` puede devolver un unico registro.

### HUM-07 — Guia multimedia

- La Activity presenta un reproductor de video con controles nativos de reproduccion, pausa y barra de progreso.
- Debajo del video se muestra una imagen institucional con su descripcion textual.
- Si el archivo de video no esta incorporado al proyecto, la pantalla informa la situacion en lugar de fallar.

### HUM-08 — Pantalla de contacto

- El formulario incluye nombre, correo electronico, asunto y mensaje.
- Cada campo abre el teclado adecuado a su tipo de dato.
- La pantalla muestra el correo de la mesa de ayuda.
- *(Sprint 2)* El envio valida los campos requeridos y el formato del correo.

### HUM-09 — Accesibilidad

- Toda imagen o icono informativo tiene `contentDescription`; los decorativos se marcan como no relevantes.
- Los controles interactivos miden al menos 48 dp de alto.
- Los pares de texto y fondo alcanzan una relacion de contraste minima de 4.5:1.
- Los tamanos de texto se declaran en `sp`, de modo que respetan la escala de fuente del sistema.
- Las filas de las listas se anuncian en un solo foco con toda su informacion.
- Cada `Spinner` tiene una etiqueta vinculada con `labelFor`.

### HUM-10 — Compatibilidad

- El `minSdk` del proyecto es 21 (Android 5.0 Lollipop).
- La aplicacion instala y recorre el flujo completo de navegacion en un emulador con API 21.
- No se usan API introducidas en versiones posteriores sin verificacion previa.

---

## Tareas tecnicas (Issues `#TK`)

| ID | Tarea | HU | Responsable sugerido |
|:---:|:---|:---:|:---|
| **#TK01** | Crear el proyecto Android con `minSdk 21`, paquete `ar.edu.ispc.edutools` y dependencias de Material, RecyclerView y CardView | HUM-10 | Jonathan Guillen |
| **#TK02** | Definir los design tokens institucionales en `colors.xml` y `themes.xml` verificando contraste AA | HUM-09 | Daniela Salvo |
| **#TK03** | Implementar `BaseActivity` con Toolbar y navegacion Up centralizadas | HUM-03 | Ale Corva |
| **#TK04** | Declarar las diez Activities en el manifiesto con su `parentActivityName` | HUM-03 | Ale Corva |
| **#TK05** | Maquetar `LoginActivity` con los campos de acceso y el aviso de alcance del Sprint | HUM-01 | Ale Corva |
| **#TK06** | Maquetar `MainActivity` con las cinco tarjetas de navegacion y el cierre de sesion | HUM-02 | Ale Corva |
| **#TK07** | Crear los modelos `Recurso` y `UsuarioItem` serializables, espejando los modelos de Django | HUM-04 | Gonzalo Velasco |
| **#TK08** | Implementar `RecursoAdapter` y el listado de recursos con RecyclerView | HUM-05 | Gonzalo Velasco |
| **#TK09** | Implementar el traspaso del recurso seleccionado al detalle mediante `Intent` | HUM-04 | Gonzalo Velasco |
| **#TK10** | Maquetar el formulario de alta y edicion de recursos con sus tres Spinner | HUM-05 | Gonzalo Velasco |
| **#TK11** | Implementar `UsuarioAdapter`, el listado de usuarios y la pantalla de perfil | HUM-06 | Daniela Salvo |
| **#TK12** | Crear la Activity multimedia con `VideoView`, `MediaController` e imagen institucional | HUM-07 | Gerardo Romero |
| **#TK13** | Maquetar la pantalla de contacto con los cuatro campos del formulario | HUM-08 | Gerardo Romero |
| **#TK14** | Maquetar la pantalla Quienes somos con la identidad y el equipo | HUM-02 | Gerardo Romero |
| **#TK15** | Agregar `contentDescription`, areas tactiles de 48 dp y etiquetas `labelFor` en todas las pantallas | HUM-09 | Roni Duncan Gonzales Martinez |
| **#TK16** | Configurar `network_security_config.xml` prohibiendo trafico en texto plano | HUM-11 | Jonathan Guillen |
| **#TK17** | Grabar el video de recorrido de navegabilidad de hasta cinco minutos | HUM-02 | Gonzalo Velasco |
| **#TK18** | Documentar las capturas de las Activities en el ANEXO II de la documentacion formal | HUM-02 | Daniela Salvo |
| **#TK19** | Redactar el Plan de Pruebas y planificar los doce casos de prueba | HUM-09 | Roni Duncan Gonzales Martinez |
| **#TK20** | Publicar las paginas de la Wiki: Home, Historias de Usuario, Requerimientos, Scrum, Testing, Ciberseguridad y Arquitectura | — | Gonzalo Velasco |
