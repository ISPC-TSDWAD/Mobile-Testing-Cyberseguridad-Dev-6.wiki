# Ciberseguridad — Sprint 1 y Sprint 2

**Proyecto:** EduTools Mobile · **Equipo:** DEV6 · **Evidencia:** 2 (Sprint 1) y 3 (Sprint 2)

---

## 1. Documentacion de referencia

| Documento | Enlace |
|:---|:---|
| Plan de seguridad del Proyecto Integrador — Evidencia N.2 (datos y principios CIA, clasificacion de datos sensibles, mecanismos de proteccion) | [Documento colaborativo](https://docs.google.com/document/d/16HC2LHAWWaxBdfk89M1nlIFZkRZtYlht/edit) |
| PDF descargado del documento anterior | [Documentacion_Ciberseguridad_AppEduTools.pdf](https://github.com/ISPC-TSDWAD/Mobile-Testing-Cyberseguridad-Dev-6/blob/main/docs/Documentacion_Ciberseguridad_AppEduTools.pdf) |
| Curso *Introduccion a la Ciberseguridad* — Cisco Networking Academy, modulos 1 a 3 | <img width="469" height="497" alt="{36DD785A-5D82-4CD0-BD11-3D14FCC7E8A1}" src="https://github.com/user-attachments/assets/355c45ca-571d-442d-84d1-9fc8292bf2bc" />

 |

Esta pagina sintetiza el plan de seguridad y lo extiende con las politicas propias del **cliente movil**, que no estaban contempladas en la auditoria del backend.

---

## 2. Politicas de seguridad del cliente movil

Cada politica indica la vulnerabilidad o el ataque que previene, la frecuencia de revision y el responsable, segun lo solicitado por la catedra.

| ID | Politica | Vulnerabilidad / ataque que previene | Implementacion | Frecuencia | Responsable |
|:---:|:---|:---|:---|:---|:---|
| **PSM-01** | **Contrasenas robustas.** Mas de 8 caracteres, con al menos una letra, un numero y un caracter especial. | Ataques de fuerza bruta y de diccionario. | `Validador.mensajePassword` en el cliente (el Registro dice que le falta a la contrasena antes de enviar) y validadores de contrasena de Django en el servidor. | Revision por Sprint | Jonathan Guillen |
| **PSM-02** | **Almacenamiento cifrado de credenciales.** Los tokens JWT nunca se guardan en `SharedPreferences` en texto plano ni en la base de datos local. | Robo de tokens en un dispositivo comprometido o con acceso root; extraccion del backup de la aplicacion. | `EncryptedSharedPreferences` de AndroidX Security con clave maestra en el Keystore del sistema, y `android:allowBackup="false"` en el manifiesto. | Revision por Sprint | Gonzalo Velasco |
| **PSM-03** | **Cifrado en transito.** Toda comunicacion con la API viaja sobre HTTPS con TLS 1.2 o superior. | Intercepcion de credenciales y tokens en redes publicas (*man in the middle*); degradacion a HTTP. | `network_security_config.xml` con `cleartextTrafficPermitted="false"` en la configuracion base. Sin excepciones: se elimino la del host de desarrollo `10.0.2.2`. | Revision por release | Jonathan Guillen |
| **PSM-04** | **Control de sesiones.** Vida corta del token de acceso, renovacion por *refresh token* y cierre de sesion que invalida las credenciales locales y del servidor. | Reutilizacion de un token robado; sesiones que nunca expiran. | Diseno objetivo: access token de vida corta y refresh token rotatorio con lista de revocacion en el servidor. Implementado hasta el Sprint 2: el token vence y la sesion local se borra al salir; la renovacion con refresh y la revocacion en el servidor quedan para el Sprint 3 (ver 6.3). El cierre de sesion limpia el almacenamiento cifrado y limpia la pila de Activities con `FLAG_ACTIVITY_CLEAR_TASK`. | Auditoria mensual | Jonathan Guillen |
| **PSM-05** | **Gestion de permisos por rol.** La interfaz habilita unicamente las acciones que corresponden al rol del usuario: `admin`, `asesor` o `maquetador`. | Escalada horizontal y vertical de privilegios; acceso a objetos de otro usuario (OWASP A01, *Broken Object Level Authorization*). | Autorizacion efectiva en el servidor mediante el permiso `IsAdminOrOwner` y restriccion del `queryset`. El cliente oculta los controles, pero nunca es la unica barrera. | Auditoria por Sprint | Jonathan Guillen |
| **PSM-06** | **Principio de minimo permiso en el manifiesto.** La aplicacion declara solo los permisos que necesita. | Superficie de ataque ampliada; rechazo en la revision de la tienda. | Unicamente `INTERNET`. Ninguna Activity interna se declara `exported`, salvo el lanzador. | Revision por release | Jonathan Guillen |
| **PSM-07** | **Contenido remoto sin scripts.** El campo `contenido` de un recurso no puede traer scripts, y el dia que la app lo muestre sera sin ejecutarlos. | Inyeccion de scripts (XSS) desde contenido cargado por otro usuario. | El servidor rechaza con `400` el contenido con `<script>`, `<iframe>`, `javascript:` o atributos de evento. Del lado de la app, la vista previa (PR #48) usa `WebView` con `setJavaScriptEnabled(false)`. | Revision por Sprint | Jonathan Guillen |
| **PSM-08** | **Limitacion de peticiones.** El servidor limita la cantidad de intentos de autenticacion por origen. | Fuerza bruta distribuida sobre el endpoint de login; agotamiento de recursos. | `ScopedRateThrottle` de DRF sobre `api/token/`: 10 intentos por minuto y origen, configurable con la variable `THROTTLE_LOGIN`. Pasado el limite responde `429` y la app muestra "Demasiados intentos". | Auditoria por Sprint | Jonathan Guillen |
| **PSM-09** | **No exposicion de secretos en el repositorio.** Claves de firma, archivos `.env` y keystores quedan fuera del control de versiones. | Filtracion de credenciales de produccion a traves del historial de Git. | Reglas en `.gitignore` para `*.jks`, `*.keystore`, `keystore.properties` y `.env`. Verificacion del historial antes de cada release. | Verificacion por commit | Gonzalo Velasco |
| **PSM-10** | **Validacion de entrada en cliente y servidor.** Todo campo de formulario se valida en ambos extremos. | Inyeccion de datos malformados; corrupcion de la integridad de la base. | Validacion de tipo y longitud en los `TextInputLayout` y validacion autoritativa en los *serializers* de DRF. | Revision por Sprint | Roni Duncan Gonzales Martinez |
| **PSM-11** | **Ofuscacion del release.** El APK de produccion se compila con reduccion y ofuscacion de codigo. | Ingenieria inversa del cliente para descubrir endpoints y logica de negocio. | `minifyEnabled true` en el *build type* `release`, con reglas de `keep` para los modelos serializados. | Por release | Gonzalo Velasco |
| **PSM-12** | **Auditorias periodicas.** Revision programada del cumplimiento de las politicas anteriores. | Deriva de configuracion: politicas que se definen y luego se abandonan. | Revision al cierre de cada Sprint, con acta en esta pagina de la Wiki. Uso de Accessibility Scanner y de la inspeccion de red de Android Studio como apoyo. | Al cierre de cada Sprint | Gonzalo Velasco (Scrum Master) |
| **PSM-13** | **Proteccion de datos personales.** La app guarda solo lo imprescindible (usuario y tokens) y nunca la contrasena. Los datos que guarda van cifrados y fuera de los backups. | Exposicion de datos personales por un dispositivo perdido, un backup o un log. | `EncryptedTokenStorage`, `allowBackup="false"`, contrasenas hasheadas con PBKDF2 en el servidor y logs sin contrasenas ni tokens. | Revision por Sprint | Jonathan Guillen |
| **PSM-14** | **Registro de eventos de seguridad.** El servidor registra logins fallidos, accesos denegados y cambios de rol. | Ataques que pasan sin dejar rastro; imposibilidad de investigar un incidente. | `Backend/logs/security.log` con rotacion a 1 MB (seccion 5.4). | Auditoria por Sprint | Jonathan Guillen |

---

## 3. Diseno de la autenticacion

### 3.1 Mecanismo elegido: JWT

Se adopta **JSON Web Token** mediante la libreria *SimpleJWT* de Django REST Framework, ya incorporada al backend en el modulo Programador Web.

### 3.2 Fundamentacion de la eleccion

**El factor decisivo es que la misma API atiende a dos clientes distintos:** el cliente web en Angular y el cliente movil en Android. Un esquema de sesiones con cookies obligaria a que el servidor mantuviera estado por sesion y depende de un manejo de cookies que en Android no es natural. JWT resuelve ambos problemas: el token viaja en la cabecera `Authorization` y el servidor lo valida por firma, sin consultar una tabla de sesiones.

Razones concretas:

1. **Sin estado en el servidor.** El token se valida verificando su firma, no consultando la base de datos. El backend escala horizontalmente sin sesiones compartidas.
2. **Independiente del transporte de cookies.** El cliente Android controla explicitamente que envia en cada peticion, sin depender del almacen de cookies del sistema.
3. **Claims propios.** El token transporta el `user_id`, el `rol` y `is_staff` del usuario (claims firmados), de modo que el cliente adapta la interfaz sin una peticion adicional de perfil. La autorizacion real, de todos modos, se decide en el servidor.
4. **Ya integrado.** El cliente Angular y el backend funcionan con este esquema. Introducir un mecanismo distinto para el movil duplicaria la superficie de autenticacion y las pruebas.
5. **Estandar abierto.** RFC 7519, con implementaciones maduras en ambos extremos.

### 3.3 Alternativas evaluadas

| Alternativa | Por que se descarto |
|:---|:---|
| **Sesiones con cookies** | Exige estado en el servidor y un manejo de cookies incomodo en Android; complica el CORS entre dos clientes. |
| **OAuth 2.0 con proveedor externo** | La complejidad de infraestructura no se justifica para un sistema de usuarios internos de la institucion, y agrega dependencia de un tercero. |
| **API Key por usuario** | No expira, no transporta claims y su revocacion obliga a mantener una lista en el servidor, con lo cual se pierde la ventaja de no tener estado. |
| **Autenticacion basica HTTP** | Envia las credenciales en cada peticion, lo que multiplica la exposicion. |

### 3.4 Debilidad conocida y como se mitiga

Un JWT valido es utilizable por quien lo posea hasta que expira: no se puede revocar de inmediato sin reintroducir estado en el servidor. La mitigacion es un access token de vida corta mas un refresh token rotatorio con lista de revocacion, de manera que el estado se limita a los refresh tokens, que son muchos menos.

### 3.5 Flujo de autenticacion en el cliente movil

```
1. El usuario ingresa credenciales en LoginActivity
2. POST /api/token/  { username, password }
3. Respuesta: { access, refresh }
4. Se persisten en EncryptedSharedPreferences
5. Cada peticion posterior incluye:  Authorization: Bearer <access>
6. (Previsto para el Sprint 3; hoy la app no renueva el access sola) Ante un 401 por token expirado:
       POST /api/token/refresh/  { refresh }
       → nuevo access → se reintenta la peticion original una sola vez
7. Si el refresh tambien falla: se limpia el almacenamiento y se vuelve al acceso
8. Cierre de sesion: se limpia el almacenamiento local y la pila de Activities (la revocacion del refresh en el servidor queda para el Sprint 3)
```

### 3.6 Tratamiento de las contrasenas

Las contrasenas **se hashean, no se cifran**: no existe operacion inversa. Django aplica **PBKDF2 sobre SHA-256 con sal aleatoria por usuario** y multiples iteraciones, de modo que una filtracion de la base de datos no expone las contrasenas y el uso de sal impide precalcular tablas de busqueda.

---

## 4. Estado del Sprint 1

- [x] Politicas de seguridad definidas con la vulnerabilidad que mitiga cada una.
- [x] Autenticacion con JWT disenada y fundamentada.
- [x] Configuracion de seguridad de red implementada en el cliente movil.
- [x] Reglas de exclusion de secretos incorporadas al `.gitignore`.
- [ ] Curso Cisco *Introduccion a la Ciberseguridad*, modulos 1 a 3, aprobado — *2 % adicional sobre la nota de la Evidencia 2*.
- [ ] Enlace al documento de Ciberseguridad publicado con permiso de comentador.
- [ ] PDF del documento cargado en el repositorio y enlazado desde esta pagina.

> **Implementacion diferida al Sprint 2 (el estado real esta en 6.3):** desarrollo efectivo de la autenticacion y la autorizacion por perfiles, casos de prueba basados en politicas de seguridad (uno por integrante), boton de arrepentimiento, aceptacion de terminos y condiciones y cumplimiento de la normativa de proteccion de datos personales.

---

## 5. Sprint 2 — Correcciones en el backend

Backend: `ISPC-TSDWAD/ModPWeb--Dev6` (carpeta `Backend/`), rama `feature/jonathan-guillen`. Servidor de pruebas: `https://dev6.pythonanywhere.com`.
El detalle completo con las pruebas esta en el repositorio de la app: [`docs/seguridad/CORRECCIONES_BACKEND.md`](https://github.com/ISPC-TSDWAD/Mobile-Testing-Cyberseguridad-Dev-6/blob/develop/docs/seguridad/CORRECCIONES_BACKEND.md).
Todos los usuarios de las pruebas son de demostracion; no hay claves ni tokens reales.

### 5.1 Deploy con configuracion segura (Issue #32)

| Medida | Como quedo | Como verificarlo |
|---|---|---|
| `DEBUG = False` | Por defecto es `False`; solo se activa con la variable `DEBUG=True` | Un error 404 responde una pagina simple, sin el detalle de Django |
| `SECRET_KEY` fuera del codigo | Se lee de una variable de entorno (archivo `.env` en el servidor). Si falta, el servidor no arranca | `grep SECRET_KEY Backend/core/settings.py` no muestra ninguna clave escrita |
| `.env` en el `.gitignore` | Agregado (tambien `Backend/logs/`) | `git check-ignore .env` |
| `ALLOWED_HOSTS` y CORS | Solo el dominio de PythonAnywhere; CORS cerrado con lista de origenes | Un origen ajeno no recibe `Access-Control-Allow-Origin` |
| HTTPS obligatorio | `http://` redirige a `https://` y las cookies van marcadas como seguras | `curl -I http://dev6.pythonanywhere.com` devuelve 302 |
| Cuenta de prueba | El superusuario que figuraba en el README ya no existe; hay uno nuevo con clave propia y se saco la clave del README | El login con la cuenta vieja devuelve 401 |

Nota: en el plan gratuito de PythonAnywhere la base es SQLite (MySQL es de pago), por eso se agrego la opcion `DB_ENGINE=sqlite`.

### 5.2 Campos de privilegio de solo lectura (Issue #18)

Problema: `is_staff`, `rol` e `is_active` eran escribibles. Un usuario comun podia editar su propio perfil con un `PATCH` y ascenderse a admin (*mass assignment*).

Correccion en `users/serializers.py`:

```python
read_only_fields = ['is_staff', 'is_active', 'rol']
```

Prueba ANTES (usuario `asesor_poc`, rol `asesor`, con su propio token):

```
PATCH /api/users/1/
{"is_staff": true, "rol": "admin", "is_active": false, "first_name": "Mario"}

-> 200  {"id": 1, "username": "asesor_poc", ..., "is_staff": true, "is_active": false, "rol": "admin"}
```

Prueba DESPUES (mismo pedido, mismo usuario):

```
-> 200  {"id": 1, "username": "asesor_poc", "first_name": "Mario", ..., "is_staff": false, "is_active": true, "rol": "asesor"}
```

`first_name` se actualiza; los campos protegidos no cambian.

Como ahora nadie puede cambiar el rol desde el perfil, se agrego `POST /api/users/{id}/set-role/`, que solo puede usar un admin (`rol` valido: `admin`, `asesor` o `maquetador`). Un asesor que lo intenta recibe `403`.

**Evidencia en el servidor publicado (12/10/2026):** un asesor (`asesor_prueba`) intenta ascenderse a admin con `POST /api/users/{id}/set-role/` usando su propio token. El servidor responde `403 Forbidden` y el rol no cambia.

![403 al intentar cambiar el rol siendo asesor](img/403-asesor-set-role.png)

### 5.3 Claims reales en el JWT (Issue #19)

Antes `is_staff` y `rol` iban solo en el cuerpo de la respuesta del login; dentro del token solo estaba el `user_id`. Ahora se agregan en `get_token`:

```python
@classmethod
def get_token(cls, user):
    token = super().get_token(user)
    token['is_staff'] = user.is_staff
    token['rol'] = rol_efectivo(user)
    return token
```

Payload del `access` (se puede pegar en jwt.io para verlo):

```
ANTES:   {"token_type": "access", "user_id": 1}
DESPUES: {"token_type": "access", "user_id": 1, "is_staff": false, "rol": "asesor"}
```

**Evidencia en el servidor publicado (12/10/2026):** `access` real de un usuario admin de prueba, decodificado en jwt.io. El payload trae `is_staff: true` y `rol: "admin"` como claims del token. (jwt.io marca la firma como invalida porque no tiene la clave secreta del servidor; lo que se muestra es el contenido del payload.)

![Payload del access decodificado en jwt.io](img/jwt-payload-admin.png)

Los claims van firmados: si alguien cambia el `rol` a mano, la firma no coincide y el servidor responde `401`. Aun asi, el rol del token es solo informativo para la app (mostrar u ocultar botones); los permisos los decide siempre el servidor.

### 5.4 Registros de seguridad

Archivo `Backend/logs/security.log` (rotacion a 1 MB). Registra logins fallidos, accesos denegados (401/403) y cambios de rol, con fecha, usuario, IP, accion y resultado. Nunca guarda contrasenas ni tokens.

```
2026-10-12 12:52:31-0300 | WARNING | user=ase_demo | ip=127.0.0.1 | action=LOGIN_FAILED | resource=/api/token/ | result=fallido (401)
2026-10-12 12:52:32-0300 | WARNING | user=ase_demo | ip=127.0.0.1 | action=ACCESS_DENIED | resource=GET /api/users/ | result=denegado: permisos insuficientes
2026-10-12 12:52:33-0300 | WARNING | user=adm_demo | ip=127.0.0.1 | action=ROLE_CHANGE | resource=usuario:ase_demo | result=exitoso: asesor -> maquetador
```

### 5.5 Pruebas automaticas

`python manage.py test users pedagogia` → 27 tests, todos OK (21 son de seguridad: escalada de privilegios, claims del JWT y logs).

---

## 6. Sprint 2 — Cliente movil: contrasena robusta, token cifrado y sesion

Issues #26 (almacenamiento seguro del token) y #30 (politicas de seguridad con responsable y frecuencia). Los dos quedaron a cargo de Jonathan Guillen tras la salida de Daniela Salvo del proyecto (13/10); el trabajo esta en la rama `feature/jonathan-guillen`.

### 6.1 Contrasena robusta (PSM-01)

La regla vive en `Validador.mensajePassword` (`util/Validador.java`). Devuelve el mensaje de lo que falta, o `null` si la contrasena cumple:

| Requisito | Mensaje que ve el usuario en el Registro |
|:---|:---|
| Mas de 8 caracteres | "La contraseña tiene que tener más de 8 caracteres." |
| Al menos una letra | "Agregá al menos una letra." |
| Al menos un numero | "Agregá al menos un número." |
| Al menos un caracter especial (un espacio no cuenta) | "Agregá al menos un carácter especial (por ejemplo ! # $ %)." |

`RegistroActivity.validar()` lo muestra como error del campo, asi no se envia al servidor una contrasena debil. El servidor aplica ademas los validadores de Django (similitud con el usuario, largo minimo, contrasena comun y solo numerica). Prueba automatica: `ValidadorPasswordTest` (8 tests).

### 6.2 Token cifrado y sesion que sobrevive al cierre de la app (PSM-02 y PSM-04)

| Decision | Detalle |
|:---|:---|
| Donde se guarda | `EncryptedTokenStorage`: `EncryptedSharedPreferences` (archivo `edutools_sesion_segura`), con clave maestra AES-256-GCM en el Keystore de Android (`security-crypto 1.0.0`). Guarda `access`, `refresh` y el nombre de usuario. |
| Cambio en el codigo | Una sola linea de decision en `TokenStorageProvider.crear()`; el resto de la app sigue usando la interfaz `TokenStorage`, como se acordo en el Planning. |
| Android 5 (API 21 y 22) | `EncryptedSharedPreferences` necesita API 23. En esas versiones (o si el Keystore falla) se usa `MemoryTokenStorage`: la sesion no se guarda en disco. Se declara con `tools:overrideLibrary` en el manifiesto. |
| Backup | `android:allowBackup="false"`: el archivo cifrado no sale en las copias de seguridad. |
| Al abrir la app | `LoginActivity` pregunta `SessionManager.haySesionValida()`: hay token y `JwtUtil.estaVencido` (lee el claim `exp`) da falso. Si es valida, entra directo al Home; si vencio, borra la sesion y muestra el login. |
| Al cerrar sesion | `SessionManager.cerrarSesion()` borra `access`, `refresh` y el usuario del almacenamiento cifrado, y se limpia la pila de Activities. |

Pruebas automaticas: `SessionManagerTest` (5), `JwtUtilTest` con los casos de `exp` (10 en total) y `AuthRepositoryTest`, que verifica que el login guarda el usuario. El test de interfaz `LoginFlujoTest` cierra cualquier sesion guardada antes de correr.

Limites que quedan a la vista: el cierre de sesion borra los tokens del celular, pero todavia no revoca el *refresh token* en el servidor, y la app no renueva el `access` sola cuando vence (pide iniciar sesion de nuevo).

### 6.3 Estado real de cada politica al cierre del Sprint 2

| ID | Politica | Estado | Donde se ve |
|:---:|:---|:---|:---|
| PSM-01 | Contrasenas robustas | Hecha en la app y en la API (PR #68), verificada en el servidor desplegado el 14/10/2026 | `Validador.mensajePassword`, `RegistroActivity`, `ValidadorPasswordTest` |
| PSM-02 | Almacenamiento cifrado | Hecha (memoria en Android 5) | `EncryptedTokenStorage`, `TokenStorageProvider`, `allowBackup="false"` |
| PSM-03 | Cifrado en transito | Hecha | `network_security_config.xml` sin excepciones, `usesCleartextTraffic="false"` |
| PSM-04 | Control de sesiones | Parcial: sesion que vence y se borra al salir. Falta renovar con *refresh* y revocarlo en el servidor | `SessionManager`, `JwtUtil.estaVencido` |
| PSM-05 | Permisos por rol | Hecha en la app y en el backend (`403` en `set-role`, perfiles ajenos y catalogos), verificada en el servidor desplegado el 14/10/2026 | Seccion 5 de esta pagina (`403` en `set-role`), `JwtUtil` y botones segun el rol |
| PSM-06 | Minimo permiso en el manifiesto | Hecha | Solo `INTERNET`; solo el lanzador esta `exported` |
| PSM-07 | Contenido remoto sin scripts | Parcial: el servidor rechaza el contenido peligroso (verificado en el desplegado el 14/10/2026). La app todavia no muestra el HTML del recurso | `validate_contenido` en `pedagogia/serializers.py` |
| PSM-08 | Limitacion de peticiones | Hecha y verificada en el servidor desplegado el 14/10/2026: `429` tras el limite y acceso recuperado pasado el minuto | `ScopedRateThrottle` en `settings.py` y `throttle_scope` en `CustomTokenObtainPairView` |
| PSM-09 | Secretos fuera del repositorio | Hecha | `.gitignore` (`*.keystore`, `keystore.properties`, `.env`) |
| PSM-10 | Validacion de entrada | Hecha en el cliente (`Validador`, 19 tests) y en el servidor con los *serializers* de DRF | `ValidadorTest` |
| PSM-11 | Ofuscacion del release | Hecha en el release 0.2.0 (R8 y reduccion de recursos). Falta la comprobacion visual completa de recursos en el APK release | Actualizacion de cierre de esta pagina |
| PSM-12 | Auditorias periodicas | En curso: esta seccion es el acta del Sprint 2 | Esta pagina |
| PSM-13 | Proteccion de datos personales | Parcial: minimizacion y cifrado hechos. Faltan la aceptacion de terminos y condiciones y el boton de arrepentimiento, diferidos desde el Sprint 1 | `EncryptedTokenStorage`, `allowBackup="false"` |
| PSM-14 | Registro de eventos | Hecha; el log del servidor desplegado registra los eventos y no guarda contrasenas ni tokens (14/10/2026) | `security.log`, seccion 5.4 |

### 6.4 Casos de prueba de seguridad

| ID | Politica | Caso | Resultado esperado |
|:---:|:---:|:---|:---|
| CS-01 | PSM-01 | En Registro, escribir una contrasena sin numero ni caracter especial | El campo muestra el mensaje de lo que falta y no se envia |
| CS-02 | PSM-02 / PSM-04 | Iniciar sesion, cerrar la app desde recientes y volver a abrirla | Entra directo al Home con el mismo rol |
| CS-03 | PSM-02 / PSM-04 | Tocar "Cerrar sesion" y volver a abrir la app | Aparece el login: la sesion guardada se borro |
| CS-04 | PSM-05 | Entrar como asesor y abrir Usuarios | Mensaje de 403 y sin boton "+" |

La logica de CS-01 a CS-03 esta cubierta por las pruebas automaticas de las secciones 6.1 y 6.2; la ejecucion en celular se registra en [`docs/pruebas/PRUEBAS_MANUALES.md`](https://github.com/ISPC-TSDWAD/Mobile-Testing-Cyberseguridad-Dev-6/blob/develop/docs/pruebas/PRUEBAS_MANUALES.md) (casos 7 a 9). CS-04 es el caso 3 de ese mismo archivo.

### 6.5 Relacion entre requerimientos y politicas

| Requerimiento ([Requerimientos](Requerimientos)) | Politica | Como se cumple |
|:---|:---:|:---|
| **RF1** Acceso con usuario y contrasena, con la clave oculta | PSM-01 | El Registro exige una contrasena robusta; el Login oculta los caracteres |
| **RF12** Acceso validado contra el backend con JWT | PSM-04, PSM-05 | `AuthRepository` hace el login real; `JwtUtil` lee `rol` y `exp` del token |
| **RF13** CRUD de recursos contra la API | PSM-05, PSM-10 | En curso (Issue #22). El servidor decide los permisos; el cliente valida los campos |
| **RF14** Volver al acceso cuando el token vence | PSM-04 | Al abrir la app se descarta una sesion vencida; la renovacion con *refresh* queda pendiente |
| **RNF6** Solo HTTPS | PSM-03 | `network_security_config.xml` sin excepciones |
| **RNF7** No persistir la contrasena en el dispositivo | PSM-13 | Solo se guardan `access`, `refresh` y el usuario, cifrados |
| **RNF8** JWT con expiracion mas refresh token | PSM-04 | SimpleJWT en el servidor; el cliente guarda los dos tokens |

Tambien se corrigio el rol "docente": no existe en el modelo, solo `admin`, `asesor` y `maquetador`. El servidor lo rechaza con `400` (ver Endpoints-API) y la app no le da una etiqueta propia.

### 6.6 Responsables

Tras las salidas de Ale Corva (12/10) y Daniela Salvo (13/10), PSM-04 y PSM-05 pasan a Jonathan Guillen, que es quien las implemento y verifico en este Sprint; PSM-13 y PSM-14 tambien quedan a su cargo. PSM-11 (ofuscacion R8) quedo implementada en el release 0.2.0, a cargo de Gonzalo Velasco. Al implementarla hay que probar que la ofuscacion no rompa Retrofit ni Gson. La redistribucion de tareas esta en la pagina de Scrum.

---

## 7. Revision de seguridad del modulo de Pedagogia

Despues de cerrar las correcciones de `users` (#18 y #19) revisamos `pedagogia/` buscando
los mismos patrones. Aparecieron tres problemas del mismo tipo. El detalle con el antes y
el despues esta en el repositorio del backend:
[`docs/SEGURIDAD_PEDAGOGIA_SPRINT2.md`](https://github.com/ISPC-TSDWAD/ModPWeb--Dev6/blob/develop/docs/SEGURIDAD_PEDAGOGIA_SPRINT2.md).

| # | Problema | Riesgo | Correccion |
|:---:|:---|:---|:---|
| 1 | `es_plantilla_base` y `copia_de` eran escribibles en `RecursoSerializer` | Un asesor podia ascender su copia personal a plantilla institucional con un `PATCH`. Es el mismo *mass assignment* de #18 | Campos de solo lectura, mas `POST recursos/{id}/set-plantilla/` solo para admin y maquetador |
| 2 | Las categorias y asignaturas se podian crear y borrar con solo estar autenticado | Cualquier asesor podia borrar una categoria de toda la institucion | Permiso `LecturaTodosEscrituraEquipo`: leen todos, escriben admin y maquetador |
| 3 | Borrar una categoria en uso devolvia `500` | El cliente no se enteraba del motivo y quedaba un error sin explicar | Se atrapa `ProtectedError` y se responde `409` con el motivo |
| 4 | El HTML del campo `contenido` entraba sin validar | XSS almacenado: un recurso con `<script>` se ejecuta en el navegador de quien lo abra (PSM-07) | `validate_contenido` rechaza scripts, iframes, `javascript:` y atributos de evento |

Ademas se activo el limite de intentos de login (PSM-08).

Pruebas: `python manage.py test users pedagogia` -> **42 tests OK** (eran 27). Los 15 nuevos
estan en `pedagogia/tests_seguridad.py`.

**Limites que quedan asentados:** la validacion del contenido es una lista de rechazo, no
un sanitizador con lista blanca (queda `bleach` para el Sprint 3), y el contador del limite
de login vive en la cache del proceso, asi que con varios workers el limite seria por worker.

### 7.1 Tres fallas que quedaron fuera de #67

Una revision posterior encontro tres problemas mas. Se corrigen en el PR [#68 del backend](https://github.com/ISPC-TSDWAD/ModPWeb--Dev6/pull/68) (rama `fix/seguridad-usuarios-y-copias`), con 15 tests nuevos: `python manage.py test users pedagogia` -> **57 tests OK**.

| # | Problema | Correccion | Estado |
|:---:|:---|:---|:---|
| 5 | `IsAdminOrOwner` dejaba leer el perfil de cualquier usuario a cualquier autenticado | Un usuario comun solo accede a su propio perfil (`403` con otro) | Integrado en `main` (PR #68 y #69), desplegado y verificado el 14/10/2026 |
| 6 | El alta, la edicion y `change-password` no aplicaban la regla robusta (`change-password` aceptaba 6 caracteres) | La API exige mas de 8 caracteres con letra, numero y caracter especial (`users/password_rules.py`) | Integrado en `main` (PR #68 y #69), desplegado y verificado el 14/10/2026 |
| 7 | Al editar una plantilla, la copia del asesor perdia titulo, descripcion, URL, categoria y asignatura | La copia conserva lo que el asesor cambio y hereda el resto; la plantilla base no se toca | Integrado en `main` (PR #68 y #69), desplegado y verificado el 14/10/2026 |

Contrato con la app: `RecursoFormActivity` ya manda en el `PUT` titulo, descripcion, tipo, categoria, asignatura y URL, que son los campos que la copia conserva; el `contenido` no se envia y se hereda.

---

## 8. Publicado y desplegado

Un cambio **publicado** esta en una rama de GitHub. Uno **desplegado** esta corriendo en `https://dev6.pythonanywhere.com`. Los tests locales no prueban que el servidor tenga las correcciones; se confirma con una verificacion despues del *Reload*.

| Cambio | Enlace | Rama de GitHub | Desplegado en PythonAnywhere |
|:---|:---|:---|:---|
| App: modo oscuro y mensajes `429`/`409` | PR #46 | Integrado en `develop` y en `main` (PR #47) | No aplica (es la app) |
| Backend: permisos de Pedagogia, `validate_contenido`, `set-plantilla`, limite de login | PR #67 | Integrado en `develop` y en `main` (PR #69, hash de `main` `9d12b47`) | Desplegado el 14/10/2026 (`main` `9d12b47`); protecciones verificadas el 14/10/2026 |
| Backend: perfiles ajenos, contrasena robusta, copia de plantilla | PR #68 | Integrado en `develop` y en `main` (PR #69, hash de `main` `9d12b47`) | Desplegado el 14/10/2026 (`main` `9d12b47`); protecciones verificadas el 14/10/2026 |

**Desplegado:** rama `main`, hash `9d12b471cf69665ae335c7998a713be84e997db8`, actualizado con `git pull --ff-only` (sin cambios locales descartados; solo `Backend/staticfiles/` sin versionar) y *Reload* el 14/10/2026 a las 21:45 (hora de Argentina). `manage.py check` sin problemas y sin migraciones pendientes.

**Captura del servidor desplegado** (consola de PythonAnywhere; la hora del servidor es UTC, 00:59 del 15/10 equivale a las 21:59 del 14/10 en Argentina): rama `main`, hash `9d12b47`, sin diferencias con `origin/main`, solo `Backend/staticfiles/` sin versionar, y `security.log` con los eventos registrados y 0 coincidencias de claves o tokens.

![Rama, hash y logs en el servidor desplegado](img/despliegue-servidor-2026-10-14.png)

**Comprobado en el servidor desplegado (14/10/2026):**

| Comprobacion | Resultado |
|:---|:---|
| `GET /api/users/` y `GET /api/pedagogia/categorias/` sin token | `401` |
| Login con un usuario inexistente | `401` |
| `security.log` registra `ACCESS_DENIED` y `LOGIN_FAILED` de esas pruebas | Si |
| `security.log` sin contrasenas ni tokens (busqueda de `eyJ`, `password=`, `Bearer`) | 0 coincidencias |

**Verificado en el servidor desplegado (14/10/2026, `main` `9d12b47`): 29 casos OK, 0 con falla, 1 omitido.** Reporte sin tokens ni contrasenas: [Verificacion-Despliegue-2026-10-14](Verificacion-Despliegue-2026-10-14). Cubre: asesor sin escritura en catalogos, `es_plantilla_base`/`copia_de` y `set-plantilla` denegados al asesor, admin con `set-plantilla`, scripts rechazados al crear y al copiar, `409` en catalogos en uso, copia que conserva los cambios, perfiles ajenos `403`, contrasena debil `400` y limite de login (`429` tras 9 intentos fallidos y acceso recuperado pasado el minuto). Queda sin verificar en el servidor el rol maquetador (sin cuenta de prueba); lo cubren las pruebas automaticas.

**Casos de seguridad de la planilla consolidada** ([`Planilla_Test_Cases.csv`](https://github.com/ISPC-TSDWAD/Mobile-Testing-Cyberseguridad-Dev-6/blob/develop/docs/testing/Planilla_Test_Cases.csv)), uno por integrante:

| Caso | Que comprueba | Responsable | Evidencia |
|:---:|:---|:---|:---|
| SEC-01 | El token solo viaja con sesion y deja de enviarse al cerrar sesion | Gonzalo Velasco | `docs/pruebas/PRUEBAS_UNITARIAS.md` |
| SEC-02 | Un asesor no puede listar usuarios | Jonathan Guillen | `docs/pruebas/PRUEBAS_UNITARIAS.md` |
| SEC-03 | Un asesor no puede eliminar una plantilla base | Gerardo Romero | `tests/api/reporte_newman.json` |
| SEC-04 | Un token manipulado es rechazado | Roni Duncan | `tests/api/reporte_newman.json` |

**Pendiente, no implementado:** la renovacion automatica del token con el *refresh token* y la revocacion de la sesion en el servidor (PSM-04 sigue en "Parcial"). Quedan para el Sprint 3.


## Actualización de cierre del cliente y rol maquetador — 14/10/2026

Gonzalo Velasco verificó el rol maquetador contra el servidor: 13 comprobaciones aprobadas y limpieza sin errores. Este recorrido complementa el caso omitido del reporte de despliegue; no reemplaza sus otros resultados. [Reporte sanitizado](https://github.com/ISPC-TSDWAD/Mobile-Testing-Cyberseguridad-Dev-6/blob/main/tests/api/reporte_maquetador.json).

PSM-11: implementada la ofuscación R8 y reducción de recursos para release 0.2.0, responsable Gonzalo Velasco. APK release compilado y firmado, con reglas para modelos y Retrofit/Gson. Se comprobaron los tres temas y persistencia con el código minificado en dispositivo real. La comprobación visual completa de recursos del release queda pendiente: el recorrido se interrumpió al cambiar a Ajustes del sistema. No se declara una verificación completa de red en release. [Empaquetado](https://github.com/ISPC-TSDWAD/Mobile-Testing-Cyberseguridad-Dev-6/blob/main/docs/pruebas/EMPAQUETADO.md).

PSM-07: vista previa segura integrada por el PR #48, con JavaScript y accesos a archivos deshabilitados, validación de contenido y enlaces HTTPS con confirmación. El PR #55 agrega evidencia del flujo de navegador en dispositivo. PSM-04 mantiene pendientes renovación y revocación; no se declaran implementadas.
