# Bienvenido a la Wiki de EduTools Mobile

**EduTools Mobile** es el cliente Android de la plataforma EduTools, desarrollado por el **Equipo DEV6** para el Instituto Superior Politecnico Cordoba (ISPC). Lleva al telefono el gestor de recursos pedagogicos que armamos en el modulo Programador Web, consumiendo la misma API REST en Django para que la informacion quede sincronizada entre la web y el movil.

Este repositorio concentra la aplicacion movil y la gestion del Proyecto ABP (Kanban, Issues y Milestones), ademas de las evidencias de Testeador de Software y Ciberseguridad.

## [Documento Oficial ABP](https://docs.google.com/document/d/1SMHAiaxJL0P1SoWt0P7Og2W3ODTRK03S/edit?usp=sharing&ouid=114526127389707204836&rtpof=true&sd=true)
## [Poster Oficial ABP](https://drive.google.com/file/d/1-lay_i_HQYj0Z6Qb4wJfj0lYK-8SciDQ/view?usp=sharing)

---

## Accesos rapidos para la defensa

| Que | Donde |
|------|-------|
| Retrospectiva Sprint 2 (IdeaBoardz) | [Abrir el tablero](https://ideaboardz.com/for/Retrospectiva%20Sprint%202%20-%20DEV6%20EduTools/5836322) |
| Backend desplegado (HTTPS) | [dev6.pythonanywhere.com](https://dev6.pythonanywhere.com) · el login es `POST /api/token/` |
| Decodificar el JWT (claims `rol` e `is_staff`) | [jwt.io](https://jwt.io) |
| Rutas, roles y errores de la API | [Endpoints-API](Endpoints-API) · [ENDPOINTS.md](https://github.com/ISPC-TSDWAD/Mobile-Testing-Cyberseguridad-Dev-6/blob/develop/docs/api/ENDPOINTS.md) |
| Evidencia de seguridad (403, claims, HTTPS) | [Ciberseguridad](Ciberseguridad) |
| Ceremonias Scrum del Sprint 2 | [Scrum](Scrum) |
| Bitácora: notas, devoluciones y documentos de trabajo | [Bitacora](Bitacora) |
| Documentación del proyecto (IEEE 830) | [IEEE830](IEEE830) |
| Plan de pruebas y resultados | [Testing](Testing) · [Pruebas manuales](https://github.com/ISPC-TSDWAD/Mobile-Testing-Cyberseguridad-Dev-6/blob/develop/docs/pruebas/PRUEBAS_MANUALES.md) · [Pruebas unitarias](https://github.com/ISPC-TSDWAD/Mobile-Testing-Cyberseguridad-Dev-6/blob/develop/docs/pruebas/PRUEBAS_UNITARIAS.md) · [Espresso](https://github.com/ISPC-TSDWAD/Mobile-Testing-Cyberseguridad-Dev-6/blob/develop/docs/pruebas/EVIDENCIA_ESPRESSO.md) |
| Informe de accesibilidad | [INFORME_ACCESIBILIDAD.md](https://github.com/ISPC-TSDWAD/Mobile-Testing-Cyberseguridad-Dev-6/blob/develop/docs/accesibilidad/INFORME_ACCESIBILIDAD.md) |
| Guion del video de seguridad | [GUION_VIDEO_SEGURIDAD.md](https://github.com/ISPC-TSDWAD/Mobile-Testing-Cyberseguridad-Dev-6/blob/develop/docs/seguridad/GUION_VIDEO_SEGURIDAD.md) |
| Backend: despliegue y configuracion | [BACKEND.md](https://github.com/ISPC-TSDWAD/Mobile-Testing-Cyberseguridad-Dev-6/blob/develop/docs/backend/BACKEND.md) |
| Issues y Milestone "Sprint 2 - Evidencia 3" | [Issues](https://github.com/ISPC-TSDWAD/Mobile-Testing-Cyberseguridad-Dev-6/issues) · [Milestones](https://github.com/ISPC-TSDWAD/Mobile-Testing-Cyberseguridad-Dev-6/milestones) · [Pull Requests](https://github.com/ISPC-TSDWAD/Mobile-Testing-Cyberseguridad-Dev-6/pulls?q=is%3Apr) |
| Repositorios | [App movil](https://github.com/ISPC-TSDWAD/Mobile-Testing-Cyberseguridad-Dev-6) · [Backend](https://github.com/ISPC-TSDWAD/ModPWeb--Dev6) |

---

## Tabla de Contenidos

### 1. Gestion Agil del Proyecto
- [Historias de Usuario](Historias-de-Usuario) — Product Backlog movil, criterios de aceptacion y tareas tecnicas.
- [Ceremonias Scrum](Scrum) — Bitacora de reuniones: Sprint Planning, Dailies, Review y Retrospectiva.
- [Requerimientos del Sistema](Requerimientos) — Requerimientos funcionales y no funcionales del cliente movil.
- [Documentación del proyecto (IEEE 830)](IEEE830) — Especificación de requisitos, su correspondencia con IEEE 830 y los anexos de cada Sprint.
- [Bitácora](Bitacora) — Registro de reuniones, devoluciones docentes, documentos colaborativos y evidencias de verificación.

### 2. Project Charter (PMI)
- **Criterios de Exito:** Entregar la estructura de navegacion completa en Android con las diez Activities alcanzables, el Plan de Pruebas con sus casos planificados, la documentacion de ciberseguridad y commits propios de todos los integrantes en la rama de entrega.
- **Restricciones del Proyecto:** Calendario academico del ISPC sin prorroga. Stack obligatorio Java sobre Android nativo, sin frameworks hibridos. `minSdk 21` por requerimiento de la catedra.
- **Supuestos Iniciales:** El backend Django del Sprint 0 queda estable y no cambia su contrato durante este Sprint. Los usuarios finales ya conocen la version web de EduTools. El parque de dispositivos de la institucion incluye equipos con Android 5.0.

### 3. Documentacion Tecnica
- **Arquitectura de la aplicacion:** [Arquitectura](Arquitectura) — mapa de navegacion, traspaso de datos y mapeo contra la API.
- **Plan de Pruebas y casos:** [Testing](Testing)
- **Politicas de seguridad y JWT:** [Ciberseguridad](Ciberseguridad)
- **Endpoints de la API:** [Endpoints-API](Endpoints-API) — rutas, roles, cuerpos y errores del backend, con respuestas reales.
- **Documentacion formal del proyecto:** [EduTools_Documentacion_formal_Mobile_Ev2.md](https://github.com/ISPC-TSDWAD/Mobile-Testing-Cyberseguridad-Dev-6/blob/main/docs/EduTools_Documentacion_formal_Mobile_Ev2.md) — alcance, requisitos, historias, ANEXO I de trazabilidad con el cliente web y ANEXO II de capturas.
- **Modelo Relacional (Sprint 0):** [modelo_relacional.md](https://github.com/ISPC-TSDWAD/ModPWeb--Dev6/blob/main/docs/modelo_relacional.md)
- **DER - Notacion Chen (Sprint 0):** [der_chen.md](https://github.com/ISPC-TSDWAD/ModPWeb--Dev6/blob/main/docs/der_chen.md)
- **Configuracion de Entorno:** Instrucciones completas en el [README.md](https://github.com/ISPC-TSDWAD/Mobile-Testing-Cyberseguridad-Dev-6)

### 4. Stack Tecnologico

| Capa | Tecnologia |
|------|-----------|
| Cliente movil | Android nativo en **Java** (`minSdk 21` / `targetSdk 34`) |
| Interfaz | Material Components + RecyclerView + CardView + ConstraintLayout |
| Navegacion | Activities con jerarquia declarada por `parentActivityName` |
| Datos del Sprint 1 | Clase `DatosDemo` con datos estaticos que espejan la respuesta de la API |
| Backend (reutilizado) | Django REST Framework + SimpleJWT |
| Base de datos | MySQL |

### 5. Estructura del Proyecto

```
Mobile-Testing-Cyberseguridad-Dev-6/
├── app/
│   ├── build.gradle           # Dependencias de Material, RecyclerView y CardView
│   └── src/main/
│       ├── AndroidManifest.xml    # Las 10 Activities con su parentActivityName
│       ├── java/ar/edu/ispc/edutools/
│       │   ├── BaseActivity.java      # Toolbar y navegacion Up centralizadas
│       │   ├── LoginActivity.java     # Pantalla de acceso
│       │   ├── MainActivity.java      # Menu principal (5 modulos)
│       │   ├── Recursos*.java         # Listado, detalle y formulario
│       │   ├── Usuarios*.java         # Listado y perfil
│       │   ├── adapter/               # RecursoAdapter, UsuarioAdapter
│       │   └── model/                 # Recurso, UsuarioItem, DatosDemo
│       └── res/
│           ├── layout/            # 13 layouts: 10 Activities, toolbar_edu y 2 items de lista
│           ├── values/            # colors.xml, themes.xml, strings.xml
│           ├── drawable/          # Iconos vectoriales propios
│           └── xml/               # network_security_config.xml
└── docs/                      # Planilla de casos de prueba del Sprint 1
```

---

## Equipo DEV6 - Roles y Responsabilidades

Los roles rotan por modulo. En Programador Web el Scrum Master fue Jonathan; en este modulo lo toma Gonzalo. Ale Corva y Daniela Salvo dejaron el curso durante el Sprint 2; sus tareas pasaron a Gonzalo y Jonathan (ver [Scrum](Scrum)).

| Integrante | Rol Principal | Enfoque |
| :--- | :--- | :--- |
| **Gonzalo Velasco** | Scrum Master / Developer | Modulo de recursos, modelos serializables, gestion de la Wiki y consolidacion de ramas. |
| **Jonathan Guillen** | Lider Tecnico / Developer | Configuracion Gradle, manifiesto, politica de seguridad de red y code reviews. |
| **Ale Corva** | Developer | `BaseActivity`, jerarquia de navegacion, pantalla de acceso y menu principal. |
| **Daniela Salvo** | Technical Writer & Designer | Design tokens institucionales, modulo de usuarios y ANEXO II de capturas. |
| **Gerardo Romero** | Developer | Multimedia, contacto, pantalla institucional e iconografia vectorial. |
| **Roni Duncan Gonzales Martinez** | QA Tester | Plan de Pruebas, casos de prueba, accesibilidad y compatibilidad con API 21. |

---

## Repositorio
- Codigo fuente: [ISPC-TSDWAD/Mobile-Testing-Cyberseguridad-Dev-6](https://github.com/ISPC-TSDWAD/Mobile-Testing-Cyberseguridad-Dev-6)
- Repositorio web (backend y modelo de datos): [ISPC-TSDWAD/ModPWeb--Dev6](https://github.com/ISPC-TSDWAD/ModPWeb--Dev6)
- Rama de entrega: `main`
- Rama de integracion: `develop`
- Ramas de trabajo: `feature/<nombre-del-desarrollador>`
- Tablero de Gestion: *(pegar enlace del GitHub Project)*

> Trabajamos con dos repositorios bajo la misma Organizacion. La gestion del proyecto se concentra en este, que es donde se construye la aplicacion movil.

---
*Wiki mantenida por el equipo DEV6. Ultima actualizacion: Sprint 2 (Evidencia 3), 14/10/2026.*
