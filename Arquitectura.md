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
| `UsuarioItem` | `users.Usuario` | `GET/POST/PUT/DELETE /api/users/` |
| *(Sprint 2)* | `TokenObtainPair` | `POST /api/token/` · `POST /api/token/refresh/` |

### Hallazgos del relevamiento de la API a considerar en el Sprint 2

| Hallazgo | Impacto en el cliente movil |
|:---|:---|
| Los endpoints no estan paginados | Evaluar `PageNumberPagination` en DRF o paginacion del lado del cliente antes de que el catalogo crezca |
| El campo `contenido` devuelve HTML crudo | Renderizar en un `WebView` con JavaScript deshabilitado, para no exponer la aplicacion a inyeccion de scripts |
| El `PATCH` de recursos responde 201 con un `id` distinto (copy-on-write) | Refrescar el listado con el `id` nuevo en lugar de asumir que se conserva el original |
| Conviven dos formatos de error en las respuestas | Unificar el parseo de errores en una unica capa del cliente |
| `IsAdminOrOwner` restringe el listado de usuarios | Contemplar una respuesta de un unico elemento cuando el rol no es `admin` |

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
