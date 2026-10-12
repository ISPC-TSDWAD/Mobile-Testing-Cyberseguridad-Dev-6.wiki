# Arquitectura — EduTools Mobile

**Sprint:** 1 · **Equipo:** DEV6

---

## Mapa de navegacion

```
LoginActivity  (LAUNCHER — raiz)
      │  Intent + EXTRA_USUARIO
      ▼
MainActivity  (Home — padre de todos los modulos)
      │
      ├── RecursosActivity ──────┬── RecursoDetalleActivity   (recibe Recurso serializado)
      │                          └── RecursoFormActivity
      │
      ├── UsuariosActivity ────────── PerfilUsuarioActivity   (recibe UsuarioItem serializado)
      │
      ├── MultimediaActivity
      ├── ContactoActivity
      └── AcercaDeActivity
```

Cada Activity hija declara su padre con `android:parentActivityName` en el manifiesto. `BaseActivity` centraliza la Toolbar y habilita la flecha de retroceso, de modo que el comportamiento es identico en las diez pantallas.

---

## Traspaso de informacion entre Activities

| Origen | Destino | Dato | Mecanismo |
|:---|:---|:---|:---|
| `LoginActivity` | `MainActivity` | Nombre de usuario | `Intent.putExtra(EXTRA_USUARIO, String)` |
| `MainActivity` | Todas las hijas | Nombre de usuario | `Intent.putExtra(EXTRA_USUARIO, String)` |
| `RecursosActivity` | `RecursoDetalleActivity` | Objeto `Recurso` completo | `Intent.putExtra(EXTRA_RECURSO, Serializable)` |
| `UsuariosActivity` | `PerfilUsuarioActivity` | Objeto `UsuarioItem` completo | `Intent.putExtra(EXTRA_USUARIO_ITEM, Serializable)` |

No se usan variables estaticas ni singletons para trasladar estado entre pantallas: todo viaja dentro del `Intent`, que es el mecanismo que exige el enunciado.

---

## Estructura de carpetas

```
EduToolsMobile/
├── settings.gradle
├── build.gradle
├── gradle.properties
├── .gitignore
└── app/
    ├── build.gradle                 minSdk 21 · targetSdk 34 · Java 17
    ├── proguard-rules.pro
    └── src/main/
        ├── AndroidManifest.xml      10 Activities con su parentActivityName
        ├── java/ar/edu/ispc/edutools/
        │   ├── BaseActivity.java            Toolbar + navegacion Up
        │   ├── LoginActivity.java
        │   ├── MainActivity.java
        │   ├── RecursosActivity.java
        │   ├── RecursoDetalleActivity.java
        │   ├── RecursoFormActivity.java
        │   ├── UsuariosActivity.java
        │   ├── PerfilUsuarioActivity.java
        │   ├── MultimediaActivity.java
        │   ├── ContactoActivity.java
        │   ├── AcercaDeActivity.java
        │   ├── adapter/
        │   │   ├── RecursoAdapter.java
        │   │   └── UsuarioAdapter.java
        │   └── model/
        │       ├── Recurso.java             Serializable · espeja pedagogia.Recurso
        │       ├── UsuarioItem.java         Serializable · espeja users.Usuario
        │       └── DatosDemo.java           Origen de datos del Sprint 1
        └── res/
            ├── layout/     10 activity_*.xml + item_recurso + item_usuario + toolbar_edu
            ├── values/     strings.xml · colors.xml · themes.xml
            ├── drawable/   iconos vectoriales propios + imagen institucional
            ├── xml/        network_security_config.xml
            └── raw/        presentacion_edutools.mp4  ← agregar
```

---

## Mapeo contra la API Django

El modelo de datos del cliente movil espeja el del backend desarrollado en el Sprint 0, para que la integracion del Sprint 2 no requiera transformaciones.

| Clase movil | Modelo Django | Endpoint |
|:---|:---|:---|
| `Recurso` | `pedagogia.Recurso` | `GET/POST/PUT/DELETE /api/pedagogia/recursos/` |
| — (catalogo en `DatosDemo`) | `pedagogia.Categoria` | `GET /api/pedagogia/categorias/` |
| — (catalogo en `DatosDemo`) | `pedagogia.Asignatura` | `GET /api/pedagogia/asignaturas/` |
| `UsuarioItem` | `users.Usuario` | `GET/POST/PUT/DELETE /api/users/` · `POST /api/users/{id}/set-role/` |
| *(Sprint 2)* | `TokenObtainPair` | `POST /api/token/` · `POST /api/token/refresh/` |

### Hallazgos del relevamiento de la API a considerar en el Sprint 2

| Hallazgo | Impacto en el cliente movil |
|:---|:---|
| Los endpoints no estan paginados | Evaluar `PageNumberPagination` en DRF o paginacion del lado del cliente antes de que el catalogo crezca |
| El campo `contenido` devuelve HTML crudo | Renderizar en un `WebView` con JavaScript deshabilitado, para no exponer la aplicacion a inyeccion de scripts |
| El `PATCH` de recursos responde 201 con un `id` distinto (copy-on-write) | Refrescar el listado con el `id` nuevo en lugar de asumir que se conserva el original |
| Conviven dos formatos de error en las respuestas | Unificar el parseo de errores en una unica capa del cliente |
| `IsAdminOrOwner` restringe el listado de usuarios | Contemplar una respuesta de un unico elemento cuando el rol no es `admin` |
| *(Resuelto)* `is_staff`, `rol` e `is_active` ya no se pueden modificar por `PATCH` | La app no los envia; el rol solo cambia con `set-role` (admin) |

---

## Como la aplicacion consume la API

**Estado actual (Sprint 1):** la app no hace llamadas de red. Los datos salen de `DatosDemo`, que espeja los modelos del backend. **Sprint 2:** se sustituye ese origen por la API real sin tocar Activities ni adapters.

**Servidor de pruebas:** `https://dev6.pythonanywhere.com` (HTTPS obligatorio; la app lo exige con `network_security_config.xml`, con la unica excepcion de `10.0.2.2` y `localhost` para desarrollo en el emulador).

### Flujo de una sesion

```
LoginActivity ── POST /api/token/ {username, password} ──▶ API
              ◀── {access, refresh, is_staff, rol} ───────
      │  guarda access + refresh (lugar de almacenamiento: decision pendiente del Sprint 2)
      ▼
Cualquier pantalla ── GET/POST/PUT/DELETE ... ──▶ API
                      Authorization: Bearer <access>
      │
      ├── 401 (access vencido) ── POST /api/token/refresh/ {refresh} ──▶ nuevo access ── reintenta una vez
      ├── 401 tras renovar ─────▶ borra credenciales locales y vuelve a LoginActivity
      ├── 403 ─────────────────▶ mensaje "no tenes permiso para esta accion"
      └── 400 ─────────────────▶ muestra el error junto al campo que corresponde
```

- El `access` dura 1 dia y el `refresh` 7 dias.
- El JWT lleva firmados los claims `is_staff` y `rol` (`admin`, `asesor` o `maquetador`). La app los usa **solo para mostrar u ocultar opciones**; la autorizacion real la decide siempre el servidor.
- Los roles que existen son exactamente tres: `admin`, `asesor` y `maquetador`.
- Las contrasenas y los tokens nunca se escriben en logs ni se pasan por la URL.

### Endpoints que usa la app

| Metodo | Ruta | Token | Quien puede | Recibe | Devuelve |
|:---|:---|:---:|:---|:---|:---|
| POST | `/api/token/` | No | Cualquiera | `username`, `password` | `access`, `refresh`, `is_staff`, `rol` |
| POST | `/api/token/refresh/` | No | Cualquiera | `refresh` | `access` |
| GET | `/api/users/me/` | Si | Autenticado | — | Usuario propio |
| PATCH | `/api/users/me/` | Si | Autenticado | `first_name`, `last_name`, `email` | Usuario actualizado |
| POST | `/api/users/change-password/` | Si | Autenticado | `actual`, `nueva` | Mensaje de confirmacion |
| GET | `/api/users/` | Si | Solo `admin` | — | Lista de usuarios |
| POST | `/api/users/{id}/set-role/` | Si | Solo `admin` | `rol` | Usuario con el rol nuevo |
| GET | `/api/pedagogia/categorias/` | Si | Autenticado | — | Lista de categorias |
| GET | `/api/pedagogia/asignaturas/` | Si | Autenticado | — | Lista de asignaturas |
| GET/POST/PATCH/DELETE | `/api/pedagogia/recursos/` | Si | Segun rol | Datos del recurso | Recurso(s) |

El detalle completo de cada endpoint (entrada, salida, errores y ejemplos con `curl`) esta en [`docs/api/ENDPOINTS.md`](https://github.com/ISPC-TSDWAD/Mobile-Testing-Cyberseguridad-Dev-6/blob/feature/jonathan-guillen/docs/api/ENDPOINTS.md) del repositorio de la aplicacion.

---

## Dependencias

### Aplicacion Android (`app/build.gradle`)

| Dependencia | Version | Para que se usa |
|:---|:---|:---|
| `androidx.appcompat:appcompat` | 1.6.1 | Activities, Toolbar y compatibilidad hacia atras |
| `com.google.android.material:material` | 1.11.0 | Componentes visuales (`TextInputLayout`, botones, tema) |
| `androidx.constraintlayout:constraintlayout` | 2.1.4 | Layouts |
| `androidx.recyclerview:recyclerview` | 1.3.2 | Listas de recursos y usuarios |
| `androidx.cardview:cardview` | 1.0.0 | Tarjetas de las listas |

Plataforma: `compileSdk 34`, `targetSdk 34`, `minSdk 21`, Java 17. **Todavia no hay cliente HTTP ni libreria JSON** porque el Sprint 1 no usa red; elegir una (cliente nativo o una libreria) es una decision del Sprint 2 y se registrara en *Decisiones de diseno*.

### Backend (`Backend/requirements.txt`)

| Dependencia | Version | Para que se usa |
|:---|:---|:---|
| Django | 6.0.4 | Framework web (requiere Python 3.12 o superior) |
| djangorestframework | 3.17.1 | API REST |
| djangorestframework-simplejwt | 5.3.1 | Autenticacion con JWT |
| pyjwt | 2.8.0 | Firma y verificacion de los tokens |
| django-cors-headers | 4.9.0 | CORS con lista explicita de origenes |
| python-dotenv | 1.2.2 | Lee la configuracion secreta desde `.env` |
| mysqlclient | 2.2.8 | Conexion a MySQL (en el servidor de pruebas se usa SQLite) |

---

## Decisiones de diseno

| Decision | Fundamento |
|:---|:---|
| Java en lugar de Kotlin | Es el lenguaje trabajado en la asignatura Aplicaciones Moviles |
| Activities con `parentActivityName` en lugar de Navigation Component | Expone de forma explicita la jerarquia padre-hijo que la catedra evalua |
| `Serializable` en lugar de `Parcelable` | Legibilidad del codigo sobre rendimiento: los objetos trasladados son pequenos y la cantidad de transiciones es baja |
| `DatosDemo` estatico espejando la API | Permite que el Sprint 2 sustituya el origen de datos sin tocar Activities ni adapters |
| `minSdk 21` | Requerimiento no funcional definido por la catedra (Android 5.0 o superior) |
| Colores y tipografia como design tokens en `values/` | Coherencia con el cliente web y punto unico de cambio para auditar contraste |

---

## Accesibilidad aplicada

| Criterio | Implementacion |
|:---|:---|
| Alternativa textual (WCAG 1.1.1) | `contentDescription` en todo icono e imagen informativa; `importantForAccessibility="no"` en los `TextView` que se anuncian a nivel de fila |
| Uso del color (WCAG 1.4.1) | El estado de un usuario se comunica con texto, no solo con color |
| Contraste minimo (WCAG 1.4.3) | `edu_texto` sobre `edu_fondo` = 15.1:1 · blanco sobre `edu_primario` = 10.4:1 |
| Texto redimensionable (WCAG 1.4.4) | Todos los tamanos en `sp`, que respetan la escala de fuente del sistema |
| Tamano del objetivo (WCAG 2.5.5) | `minHeight` de 48 dp en botones y campos; 72 dp en las filas de las listas |
| Etiquetas (WCAG 3.3.2) | `TextInputLayout` con hint persistente; `labelFor` vinculando cada etiqueta a su `Spinner` |
| Orden de foco (WCAG 2.4.3) | Layouts lineales con orden de lectura coincidente con el orden visual |
