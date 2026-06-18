# Universe Database — PostgreSQL

Base de datos relacional que modela una jerarquía astronómica: galaxias, estrellas, planetas, lunas y misiones espaciales. Proyecto de diseño de bases de datos con PostgreSQL, enfocado en relaciones entre tablas, llaves foráneas y restricciones de integridad.

## Qué demuestra este proyecto

- Diseño de un esquema relacional con 5 tablas conectadas
- Jerarquía de relaciones uno-a-muchos: galaxia → estrella → planeta → luna
- Llaves primarias (`PRIMARY KEY`) y foráneas (`FOREIGN KEY`) que mantienen la integridad de los datos
- Restricciones `NOT NULL` y `UNIQUE` para garantizar calidad de datos
- Uso de tipos de datos apropiados: `numeric(6,2)` para precisión decimal, `boolean`, `integer`, `varchar`
- Secuencias con `AUTO INCREMENT` para identificadores únicos
- Convención de nombres auto-explicativa: las unidades van en el nombre de la columna (`diameter_ly`, `distance_from_earth_mly`)

## Estructura de la base de datos

| Tabla | Descripción | Se conecta con |
|-------|-------------|----------------|
| `galaxy` | Galaxias del universo | — |
| `star` | Estrellas | pertenece a una galaxia |
| `planet` | Planetas | pertenece a una estrella |
| `moon` | Lunas | pertenece a un planeta |
| `space_mission` | Misiones espaciales | tabla independiente |

Cada tabla hija se conecta con su tabla padre mediante una llave foránea (`star.galaxy_id`, `planet.star_id`, `moon.planet_id`), formando una cadena jerárquica que refleja cómo se organizan los cuerpos celestes en la realidad.

## Cómo correrlo

Este proyecto usa PostgreSQL. Para cargarlo:

```bash
psql -U postgres < universe.sql
```

O dentro de psql:

```sql
\i universe.sql
```

## Stack

- PostgreSQL

## Nota

Los datos son inventados con fines de práctica, no representan valores astronómicos reales.

---

Proyecto de aprendizaje en mi camino hacia Analytics Engineer.
