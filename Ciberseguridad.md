# Ciberseguridad — Sprint 1

**Proyecto:** EduTools Mobile · **Equipo:** DEV6 · **Evidencia:** 2

---

## 1. Documentacion de referencia

| Documento | Enlace |
|:---|:---|
| Plan de seguridad del Proyecto Integrador — Evidencia N.2 (datos y principios CIA, clasificacion de datos sensibles, mecanismos de proteccion) | [Documento colaborativo](https://docs.google.com/document/d/16HC2LHAWWaxBdfk89M1nlIFZkRZtYlht/edit) |
| PDF descargado del documento anterior | [Documentacion_Ciberseguridad_AppEduTools.pdf](https://github.com/ISPC-TSDWAD/Mobile-Testing-Cyberseguridad-Dev-6/blob/main/docs/Documentacion_Ciberseguridad_AppEduTools.pdf) |
| Curso *Introduccion a la Ciberseguridad* — Cisco Networking Academy, modulos 1 a 3 | (<img width="469" height="497" alt="{36DD785A-5D82-4CD0-BD11-3D14FCC7E8A1}" src="https://github.com/user-attachments/assets/355c45ca-571d-442d-84d1-9fc8292bf2bc" />)

 |

Esta pagina sintetiza el plan de seguridad y lo extiende con las politicas propias del **cliente movil**, que no estaban contempladas en la auditoria del backend.

---

## 2. Politicas de seguridad del cliente movil

Cada politica indica la vulnerabilidad o el ataque que previene, la frecuencia de revision y el responsable, segun lo solicitado por la catedra.

| ID | Politica | Vulnerabilidad / ataque que previene | Implementacion | Frecuencia | Responsable |
|:---:|:---|:---|:---|:---|:---|
| **PSM-01** | **Contrasenas robustas.** Minimo 8 caracteres, con mayusculas, minusculas, digitos y al menos un caracter especial. | Ataques de fuerza bruta y de diccionario. | Validadores de contrasena de Django en el servidor, mas validacion en el cliente antes del envio para no gastar peticiones. | Revision por Sprint | Jonathan Guillen |
| **PSM-02** | **Almacenamiento cifrado de credenciales.** Los tokens JWT nunca se guardan en `SharedPreferences` en texto plano ni en la base de datos local. | Robo de tokens en un dispositivo comprometido o con acceso root; extraccion del backup de la aplicacion. | `EncryptedSharedPreferences` de AndroidX Security con clave maestra en el Keystore del sistema, y `android:allowBackup="false"` en el manifiesto. | Revision por Sprint | Gonzalo Velasco |
| **PSM-03** | **Cifrado en transito.** Toda comunicacion con la API viaja sobre HTTPS con TLS 1.2 o superior. | Intercepcion de credenciales y tokens en redes publicas (*man in the middle*); degradacion a HTTP. | `network_security_config.xml` con `cleartextTrafficPermitted="false"` en la configuracion base. La unica excepcion documentada es el host de desarrollo `10.0.2.2`, que debe eliminarse antes del release. | Revision por release | Jonathan Guillen |
| **PSM-04** | **Control de sesiones.** Vida corta del token de acceso, renovacion por *refresh token* y cierre de sesion que invalida las credenciales locales y del servidor. | Reutilizacion de un token robado; sesiones que nunca expiran. | Access token de vida corta y refresh token rotatorio con lista de revocacion en el servidor. El cierre de sesion limpia el almacenamiento cifrado y limpia la pila de Activities con `FLAG_ACTIVITY_CLEAR_TASK`. | Auditoria mensual | Ale Corva |
| **PSM-05** | **Gestion de permisos por rol.** La interfaz habilita unicamente las acciones que corresponden al rol del usuario: `admin`, `asesor` o `maquetador`. | Escalada horizontal y vertical de privilegios; acceso a objetos de otro usuario (OWASP A01, *Broken Object Level Authorization*). | Autorizacion efectiva en el servidor mediante el permiso `IsAdminOrOwner` y restriccion del `queryset`. El cliente oculta los controles, pero nunca es la unica barrera. | Auditoria por Sprint | Daniela Salvo |
| **PSM-06** | **Principio de minimo permiso en el manifiesto.** La aplicacion declara solo los permisos que necesita. | Superficie de ataque ampliada; rechazo en la revision de la tienda. | Unicamente `INTERNET`. Ninguna Activity interna se declara `exported`, salvo el lanzador. | Revision por release | Jonathan Guillen |
| **PSM-07** | **Renderizado seguro de contenido remoto.** El HTML que devuelve el campo `contenido` de la API se muestra sin ejecutar scripts. | Inyeccion de scripts (XSS) desde contenido cargado por otro usuario. | `WebView` con `setJavaScriptEnabled(false)` y sin acceso a archivos locales. | Revision por Sprint | Gonzalo Velasco |
| **PSM-08** | **Limitacion de peticiones.** El servidor limita la cantidad de intentos de autenticacion por origen. | Fuerza bruta distribuida sobre el endpoint de login; agotamiento de recursos. | `ScopedRateThrottle` de DRF sobre los endpoints de token. | Auditoria mensual | Gerardo Romero |
| **PSM-09** | **No exposicion de secretos en el repositorio.** Claves de firma, archivos `.env` y keystores quedan fuera del control de versiones. | Filtracion de credenciales de produccion a traves del historial de Git. | Reglas en `.gitignore` para `*.jks`, `*.keystore`, `keystore.properties` y `.env`. Verificacion del historial antes de cada release. | Verificacion por commit | Gonzalo Velasco |
| **PSM-10** | **Validacion de entrada en cliente y servidor.** Todo campo de formulario se valida en ambos extremos. | Inyeccion de datos malformados; corrupcion de la integridad de la base. | Validacion de tipo y longitud en los `TextInputLayout` y validacion autoritativa en los *serializers* de DRF. | Revision por Sprint | Roni Duncan Gonzales Martinez |
| **PSM-11** | **Ofuscacion del release.** El APK de produccion se compila con reduccion y ofuscacion de codigo. | Ingenieria inversa del cliente para descubrir endpoints y logica de negocio. | `minifyEnabled true` en el *build type* `release`, con reglas de `keep` para los modelos serializados. | Por release | Ale Corva |
| **PSM-12** | **Auditorias periodicas.** Revision programada del cumplimiento de las politicas anteriores. | Deriva de configuracion: politicas que se definen y luego se abandonan. | Revision al cierre de cada Sprint, con acta en esta pagina de la Wiki. Uso de Accessibility Scanner y de la inspeccion de red de Android Studio como apoyo. | Al cierre de cada Sprint | Gonzalo Velasco (Scrum Master) |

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
6. Ante un 401 por token expirado:
       POST /api/token/refresh/  { refresh }
       → nuevo access → se reintenta la peticion original una sola vez
7. Si el refresh tambien falla: se limpia el almacenamiento y se vuelve al acceso
8. Cierre de sesion: se revoca el refresh en el servidor y se limpia el
   almacenamiento local y la pila de Activities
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

> **Implementacion diferida al Sprint 2:** desarrollo efectivo de la autenticacion y la autorizacion por perfiles, casos de prueba basados en politicas de seguridad (uno por integrante), boton de arrepentimiento, aceptacion de terminos y condiciones y cumplimiento de la normativa de proteccion de datos personales.
