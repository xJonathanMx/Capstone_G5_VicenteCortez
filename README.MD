# Capstone Grupo 5 — Ficha Digital (Peluquería Vicente Cortez)

**Ficha Digital** es una aplicación web *mobile-first* desarrollada para la gestión operativa, clínica y comercial de la **Peluquería Vicente Cortez**^^. Reúne el registro digital de atenciones, control de tiempos de servicio, historial clínico y de insumos por cliente, seguimiento automatizado post-atención y el cálculo informativo de metas e incentivos para el equipo de estilistas.

Este repositorio contiene los entregables académicos (levantamiento, modelado UML/MER, arquitectura y gestión ágil) junto con el enlace al código fuente del sistema.

El código fuente del sistema está en el repositorio [VicenteCortez_Plataforma](https://github.com/xJonathanMx/VicenteCortez_Plataforma).

### Estado del proyecto

El proyecto se encuentra en su etapa final de cierre y validación (pre-despliegue / versión `0.x.x`), desarrollado de forma iterativa e incremental bajo el marco de trabajo **Scrum** a lo largo de 4 Sprints de ejecución^^. Actualmente, los módulos principales están implementados e integrados con su documentación técnica y evidencias de pruebas, en preparación para la presentación y evaluación final del proyecto antes del inicio de la marcha blanca en el salón.

| **Módulo**                          | **Alcance presente en el código**                                                                                                                                             |
| ------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Acceso institucional y seguridad** | Autenticación por RUN y contraseña con hash, recuperación por correo, gestión de sesión y autorización estricta en servidor mediante roles y privilegios ( **RBAC** )^^. |
| **Usuarios y habilidades**           | Registro de personal (administración y peluqueros internos/externos), asignación de especialidades, habilitación de servicios por nivel y borrado lógico con motivo^^.           |
| **Clientes e historial clínico**    | Registro con validación de RUN, búsqueda rápida, asignación de estilista fijo y consulta cronológica de atenciones previas, diagnósticos e insumos aplicados^^.                |
| **Catálogo de servicios e insumos** | Administración de ramas de servicio, variantes de calidad, precios, tiempos estimados e insumos del salón con trazabilidad histórica inmutable^^.                                 |
| **Fichas de atención y ejecución** | Apertura de ficha multiservicio, control de inicio y término con temporizador, congelamiento de precios/comisiones vigentes y validación cruzada administrativa^^.                 |
| **Seguimiento y recordatorios**      | Motor periódico (`procesar_envios`) para despacho automático de encuestas de valoración post-atención y recordatorios de renovación de tratamientos por correo^^.             |
| **Beneficios, metas y reportería**  | Gestión de giftcards y promociones, seguimiento informativo de metas e incentivos mensuales por contrato y generación de reportes exportables a PDF y Excel^^.                     |

La experiencia principal está diseñada con enfoque **mobile-first** para su uso desde teléfonos celulares y tablets dentro del salón, siendo igualmente accesible desde computadores de escritorio. El sistema no procesa pagos electrónicos, no emite boletas ni controla stock físico de bodega: las comisiones e incentivos se presentan exclusivamente de forma informativa.

### Organización del repositorio

**Plaintext**

```
Capstone_G5_VicenteCortez/
├── Documentación 24-09/
│   ├── Caso de uso/
│   │   ├── Caso de Uso General Vicente Cortez...
│   │   └── Documentación caso de uso.docx
│   └── Modelo-Mer/
│       ├── VicenteCortezModelo.dmd
│       ├── VicenteCortezModeloLogico.png
│       └── VicenteCortezModeloRelacional.png
├── Fase1/
│   ├── Entrega-Grupal/
│   │   ├── 1.4_APT122_FormativaFase1.docx
│   │   ├── 1.5_GuiaEstudiante_Fase 1_Definicion...
│   │   └── Presentación EV1.pdf
│   └── Entrega-Individual/
│       └── [Autoevaluaciones y diarios por integrante]
├── Fase2/
│   ├── Evidencias-Grupales/
│   │   ├── 2.6_GuiaEstudiante_Fase 2_Informe...
│   │   └── PLANILLA DE EVALUACION AVANCE...
│   ├── Evidencias-Individuales/
│   │   └── [Diarios de aprendizaje por integrante]
│   └── Evidencias-Proyecto/
│       └── ModeloV3.2/
│           ├── ModeloV3.2/
│           ├── Logical.png
│           ├── ModeloV3.2.dmd
│           └── Relational.png
├── .gitignore
└── README.md
```


### Tecnologías y arquitectura

El sistema adopta una arquitectura de **Monolito Modular** organizada internamente bajo el patrón **MVT (Model – View – Template)** de Django, dividiendo el dominio en aplicaciones independientes que convergen en un núcleo central (`core`) para garantizar bajo acoplamiento e integridad transaccional^^:

| **Capa**                          | **Tecnologías principales**                                                                |
| --------------------------------------- | ------------------------------------------------------------------------------------------------- |
| **Interfaz y experiencia móvil** | HTML5, CSS3, JavaScript y**Bootstrap 5**( *mobile-first* , renderizado en servidor)       |
| **Backend y lógica de negocio**  | Python y**Django**(enrutamiento, middleware RBAC, vistas modulares y tareas batch)          |
| **Acceso a datos y persistencia** | **ORM de Django**conectado a**Supabase (PostgreSQL)**en la nube                             |
| **Notificaciones automatizadas**  | Servicio de correo electrónico ( **SMTP** ) gestionado mediante cola con reintentos        |
| **Despliegue e infraestructura**  | Contenedores **Docker** , servidor WSGI**Gunicorn**y alojamiento en **Render** |

### Equipo

Proyecto Capstone de Ingeniería en Informática — **Duoc UC** (Sección 004D).

Patrocinador / Cliente: **Peluquería Vicente Cortez**.

* **Jonathan Molina** — Product Owner / Desarrollo
* **Benjamín Monsalve** — Scrum Master / Desarrollo
* **Josefa Quirilao** — Desarrollo / Aseguramiento de Calidad (QA)

**Última actualización:** 7 de diciembre de 2026.
