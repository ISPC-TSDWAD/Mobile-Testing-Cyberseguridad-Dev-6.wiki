[Volver a Ciberseguridad](Ciberseguridad)

# Verificacion del despliegue - 14/10/2026 21:56

- Servidor: https://dev6.pythonanywhere.com
- Version desplegada: main 9d12b47
- Resultado: 29 OK, 0 con falla, 1 omitidos
- Datos temporales sin borrar: 0

Sin tokens ni contraseñas. Cuentas de prueba usadas: admin, asesor.

| Grupo | Caso | Esperado | Obtenido | Resultado |
|---|---|---|---|---|
| Admin | crear categoria | 201 | 201 | OK |
| Admin | crear asignatura | 201 | 201 | OK |
| Admin | crear recurso (queda como plantilla base) | 201 | 201 | OK |
| Asesor / catalogos | lee categorias | 200 | 200 | OK |
| Asesor / catalogos | lee asignaturas | 200 | 200 | OK |
| Asesor / catalogos | no crea categoria | 403 | 403 | OK |
| Asesor / catalogos | no modifica categoria | 403 | 403 | OK |
| Asesor / catalogos | no borra categoria | 403 | 403 | OK |
| Asesor / catalogos | no crea asignatura | 403 | 403 | OK |
| Asesor / plantillas | crea un recurso propio (no es plantilla) | 201 | 201 | OK |
| Asesor / plantillas | PATCH no cambia es_plantilla_base ni copia_de | (200,) | 200 | OK |
| Asesor / plantillas | no usa set-plantilla | 403 | 403 | OK |
| Admin y maquetador | admin marca una plantilla (set-plantilla) | 200 | 200 | OK |
| Admin y maquetador | maquetador | - | omitido | omitido |
| Contenido con scripts | se rechaza al crear un recurso | 400 | 400 | OK |
| Contenido con scripts | se rechaza un atributo de evento | 400 | 400 | OK |
| Contenido con scripts | se rechaza al copiar una plantilla | 400 | 400 | OK |
| Contenido con scripts | el rechazo no deja copias a medias | 200 | 200 | OK |
| Copia de plantilla | la copia conserva titulo, descripcion, url, categoria y contenido | 201 | 201 | OK |
| Copia de plantilla | la plantilla base no se modifica | 200 | 200 | OK |
| Catalogo en uso | borrar una categoria en uso devuelve 409 | 409 | 409 | OK |
| Catalogo en uso | borrar una asignatura en uso devuelve 409 | 409 | 409 | OK |
| Usuarios | asesor no lee el perfil de otro usuario | 403 | 403 | OK |
| Usuarios | asesor si lee el propio | 200 | 200 | OK |
| Usuarios | asesor no lista usuarios | 403 | 403 | OK |
| Usuarios | alta con contraseña debil se rechaza (el admin debe tener is_staff) | 400 | 400 | OK |
| Usuarios | change-password con 6 caracteres se rechaza | 400 | 400 | OK |
| Limite de login | tras 9 intentos fallidos responde 429 | 429 | 429 | OK |
| Limite de login | los primeros intentos son 401 (no 429) | 401 | 401 | OK |
| Limite de login | pasado el minuto el acceso se recupera | 200 | 200 | OK |

El caso del maquetador se omitio porque no habia cuenta de prueba con ese rol; sus permisos estan cubiertos por las pruebas automaticas del repositorio (`pedagogia/tests_seguridad.py`), no por esta corrida en el servidor.
