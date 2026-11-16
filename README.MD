# Ficha Digital – Peluquería Vicente Cortez (FD-VC)

Capstone 2026 · Ingeniería en Informática · Duoc UC · Sección 004D

Repositorio de **documentación y evidencias** del proyecto. El código está en
[VicenteCortez_Plataforma](https://github.com/xJonathanMx/VicenteCortez_Plataforma) y una copia de la versión
entregada en `FASE 2/EVIDENCIAS PROYECTO/EVIDENCIAS DE SISTEMA/APLICACION`.

## Descripción

Sistema web para que los peluqueros de la Peluquería Vicente Cortez registren desde el celular las fichas de atención
de sus clientes: servicios, productos, fórmulas y observaciones. Reemplaza las fichas en papel, conserva el historial
de cada cliente, envía por correo una valoración al día siguiente de la atención y calcula comisiones, metas e
incentivos. Clienta: Violeta, Peluquería Vicente Cortez.

## Equipo

| Integrante        | Rol Scrum            |
| ----------------- | -------------------- |
| Jonathan Molina   | Product Owner        |
| Benjamín Monsalve | Scrum Master         |
| Josefa Quirilao   | Equipo de Desarrollo |

Docentes: Mabel Herrera y Juan Pablo Mellado.

## Metodología

Scrum, del 13/08/2026 al 14/12/2026. Reunión de seguimiento con la clienta cada ~15 días (Sprint Review).

## Tecnologías y arquitectura

Django 5.2 (Python 3.14), plantillas de Django con Bootstrap 5.3, PostgreSQL 16 en Supabase, Gunicorn y Docker
Compose. Arquitectura cliente-servidor en capas, como monolito modular. Detalle en el DAS (C1) y en el Manual
Técnico (C3).

## Estructura

```text
FASE 2/
├── EVIDENCIAS INDIVIDUALES/     diarios de reflexión (uno por integrante)
├── EVIDENCIAS GRUPALES/         guías 2.4 y 2.6, formativa 2.3 y planilla de evaluación
└── EVIDENCIAS PROYECTO/
    ├── PRESENTACION PROYECTO/
    ├── EVIDENCIAS DE DOCUMENTACION/   artefactos Scrum (01, 02, 03, 10) y documentos C1 a C3
    └── EVIDENCIAS DE SISTEMA/
        ├── APLICACION/          código fuente, Dockerfile, docker-compose.yml, .env.example y README
        └── BASE DE DATOS/       script de creación, datos de prueba y modelo de datos
Fase1/                           entregas de la Fase 1
Documentación 24-09/             casos de uso y modelo entidad-relación iniciales
```

## Cómo ejecutar el sistema

Ver el README de `APLICACION` o el Manual Técnico (C3). En resumen, con Docker Desktop abierto:

```bash
cd "FASE 2/EVIDENCIAS PROYECTO/EVIDENCIAS DE SISTEMA/APLICACION"
copy .env.example .env
docker compose up -d --build
docker compose exec web python manage.py cargar_datos_iniciales --demo
```

Luego abrir http://localhost:8000 (administrador de prueba: 11.111.111-1, clave `Peluqueria2026`).
