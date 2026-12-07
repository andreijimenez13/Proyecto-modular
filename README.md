# Zero Km (v1.0) — Documentación y Diseño de Software (IEEE 1016-2009)
Aplicación móvil Android *offline-first* (SQLite local + PostgreSQL 16/PostGIS en servidor) para seguridad vial, registro de rutas y alertas colaborativas de motociclistas en México.

## Inventario del repositorio
- `/docs`: Entregables documentales del proyecto modular (`P02` ERS, `P04` Arquitectura, `P05` Diccionario de Datos, `P06` UI/UX, `P07` Trazabilidad y `P08` DDS).
- `/uml`: Diagramas de componentes, clases y despliegue v1.0.
- `/sql`: Script físico de base de datos en 3FN (`schema_core_v1.0.sql`).
- `/figma-links`: Enlace al prototipo interactivo navegable (`UI-01` a `UI-10`).
- `.env.example`: Plantilla de variables de entorno para conexión a base de datos y APIs externas.

## Levantar PostgreSQL 16 + PostGIS en entorno local
```bash
# 1. Crear base de datos y activar PostGIS
psql -U postgres -c "CREATE DATABASE zerokm_db;"
psql -U postgres -d zerokm_db -c "CREATE EXTENSION IF NOT EXISTS postgis;"

# 2. Ejecutar el script físico del esquema
psql -U postgres -d zerokm_db -f sql/schema_core_v1.0.sql
