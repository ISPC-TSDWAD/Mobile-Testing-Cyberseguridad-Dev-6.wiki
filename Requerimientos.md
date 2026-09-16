# Requerimientos del Sistema

Requerimientos del cliente movil **EduTools Mobile**. Los que vienen del relevamiento del Sprint 0 mantienen su trazabilidad con la documentacion formal del proyecto web; los que nacen de la condicion de aplicacion movil se marcan como propios. La correspondencia completa entre unos y otros esta en el ANEXO I de la [documentacion formal del cliente movil](https://github.com/ISPC-TSDWAD/Mobile-Testing-Cyberseguridad-Dev-6/blob/main/docs/EduTools_Documentacion_formal_Mobile_Ev2.md).

## Requerimientos Funcionales (RF)

| ID | Requerimiento | Sprint | Estado |
|:---:|---|:---:|:---:|
| **RF1** | La aplicacion debe abrir en una pantalla de acceso con campos de usuario y contrasena, ocultando los caracteres de la clave y ofreciendo un control para mostrarlos. | Sprint 1 | Done |
| **RF2** | La aplicacion debe presentar un menu principal con los cinco modulos (Recursos, Usuarios, Multimedia, Contacto y Quienes Somos), alcanzables en un solo toque. | Sprint 1 | Done |
| **RF3** | Toda Activity distinta del acceso y del menu principal debe permitir el retorno a su pantalla padre, tanto por la flecha de la Toolbar como por el boton de retroceso del sistema. | Sprint 1 | Done |
| **RF4** | La aplicacion debe trasladar informacion entre Activities mediante `Intent`, sin recurrir a variables estaticas ni singletons. | Sprint 1 | Done |
| **RF5** | La aplicacion debe listar el catalogo de recursos pedagogicos mostrando titulo, tipo y asignatura, con el total de registros en el encabezado. | Sprint 1 | Done |
| **RF6** | Al seleccionar un recurso del listado, la aplicacion debe abrir su ficha de detalle con los mismos datos de la fila elegida. | Sprint 1 | Done |
| **RF7** | La aplicacion debe ofrecer un formulario de alta de recursos con seleccion de tipo, categoria y asignatura. | Sprint 1 | Done |
| **RF8** | La aplicacion debe listar los usuarios con su nombre, rol y estado, y abrir el perfil individual al seleccionarlos. | Sprint 1 | Done |
| **RF9** | La aplicacion debe presentar una guia multimedia con reproductor de video con controles nativos e imagen institucional descripta. | Sprint 1 | Done |
| **RF10** | La aplicacion debe ofrecer una pantalla de contacto con nombre, correo, asunto y mensaje, abriendo en cada campo el teclado que corresponde a su tipo de dato. | Sprint 1 | Done |
| **RF11** | La aplicacion debe mostrar la identidad y el proposito del equipo en la pantalla institucional. | Sprint 1 | Done |
| **RF12** | El acceso debe validarse contra el backend obteniendo un token JWT, en reemplazo del ingreso simulado del Sprint 1. | Sprint 2 | To Do |
| **RF13** | La aplicacion debe crear, editar y eliminar recursos contra la API REST, con persistencia en MySQL. | Sprint 2 | To Do |
| **RF14** | La aplicacion debe redirigir al acceso cuando el backend responda 401 por token expirado. | Sprint 2 | To Do |

---

## Requerimientos No Funcionales (RNF)

| ID | Requerimiento | Tipo |
|:---:|---|:---:|
| **RNF1** | La aplicacion instala y ejecuta el flujo completo de navegacion en Android 5.0 (`minSdk 21`), sin usar APIs posteriores sin verificacion previa. | Compatibilidad |
| **RNF2** | Los pares de texto y fondo alcanzan una relacion de contraste minima de 4.5:1, los controles interactivos miden al menos 48 dp de alto y los tamanos de texto se declaran en `sp` para respetar la escala del sistema. | Accesibilidad |
| **RNF3** | Toda imagen o icono informativo tiene `contentDescription`, los decorativos se marcan como no relevantes y cada fila de lista se anuncia en un solo foco con toda su informacion. | Accesibilidad |
| **RNF4** | La jerarquia de pantallas queda declarada con `android:parentActivityName`, de modo que la pila se reconstruye correctamente aun entrando desde fuera de la aplicacion. | Arquitectura |
| **RNF5** | Los objetos que viajan entre Activities implementan `Serializable` y espejan campo por campo los serializers de Django, para que el Sprint 2 solo cambie el origen de los datos. | Arquitectura |
| **RNF6** | La aplicacion prohibe el trafico en texto plano mediante `network_security_config.xml`, obligando a HTTPS en toda comunicacion con el backend. | Seguridad |
| **RNF7** | La aplicacion no persiste la contrasena del usuario en el dispositivo. Las contrasenas se almacenan hasheadas en el backend con PBKDF2. | Seguridad |
| **RNF8** | La autenticacion se resuelve con tokens JWT de expiracion configurable mas refresh token, reutilizando SimpleJWT del backend. | Seguridad |
| **RNF9** | La iconografia y las imagenes institucionales son vectores propios del equipo, sin dependencias de licencia de terceros. | Legal |

---

## Mapa de Activities

| Activity | Pantalla padre | Datos que recibe |
|---|---|---|
| `LoginActivity` | — (entrada de la app) | — |
| `MainActivity` | — (limpia la pila al ingresar) | Nombre del usuario |
| `RecursosActivity` | `MainActivity` | — |
| `RecursoDetalleActivity` | `RecursosActivity` | Objeto `Recurso` |
| `RecursoFormActivity` | `RecursosActivity` | — |
| `UsuariosActivity` | `MainActivity` | — |
| `PerfilUsuarioActivity` | `UsuariosActivity` | Objeto `UsuarioItem` |
| `MultimediaActivity` | `MainActivity` | — |
| `ContactoActivity` | `MainActivity` | — |
| `AcercaDeActivity` | `MainActivity` | — |

---

## Endpoints de la API a consumir en el Sprint 2

Contrato heredado del backend Django del Sprint 0. En el Sprint 1 la clase `DatosDemo` devuelve estas mismas estructuras con datos estaticos.

| Metodo | Endpoint | Descripcion | Autenticacion |
|:---:|---|---|:---:|
| POST | `/api/token/` | Obtener tokens JWT (login) | No |
| POST | `/api/token/refresh/` | Refrescar token de acceso | No |
| GET | `/api/users/` | Listar usuarios | JWT |
| GET | `/api/pedagogia/categorias/` | Listar categorias para el Spinner | JWT |
| GET | `/api/pedagogia/asignaturas/` | Listar asignaturas para el Spinner | JWT |
| GET | `/api/pedagogia/recursos/` | Listar recursos pedagogicos | JWT |
| POST | `/api/pedagogia/recursos/` | Crear recurso desde el formulario | JWT |
| PATCH | `/api/pedagogia/recursos/{id}/` | Actualizar recurso | JWT |
| DELETE | `/api/pedagogia/recursos/{id}/` | Eliminar recurso | JWT |

> **Hallazgos del relevamiento a resolver antes de integrar.** Los listados no devuelven paginacion, con lo cual el RecyclerView va a recibir la coleccion entera. Los errores llegan en dos formatos distintos segun el origen. El permiso `IsAdminOrOwner` sobre `/api/users/` puede devolver un unico registro en vez de la lista completa. El detalle esta en [Arquitectura](Arquitectura).
