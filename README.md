# Generador de horarios — Ingeniería + Kinesiología + Formación Académica

Incluye:

- 66 ramos de Ingeniería (plan común + Industrial).
- 26 ramos de Kinesiología (solo asignaturas cuyo código comienza con `KIN`).
- 127 paquetes/secciones de Kinesiología.
- 145 cursos de Formación Académica en la base de origen; el total visible se calcula desde los datos cargados.
- Cursos deportivos y no deportivos, con modalidades presenciales y B-learning.
- Selección automática del CFG que mejor encaja o elección de uno específico.
- Filtros por tipo y modalidad.
- Sin filtro de vacantes: esta herramienta es para planificar antes de la toma.
- Favoritos, profesores preferidos/a evitar, días libres y bloqueo de horarios.

## Archivos principales

- `index.html`: estructura y carga de scripts.
- `app.js`: interfaz y algoritmo de generación.
- `data.js`: datos base de Ingeniería.
- `kinesiology.js`: datos de Kinesiología (solo códigos KIN).
- `cfg.js`: integración de Formación Académica y configuración de carreras.
- `styles.css`: estilos.

## Subir a GitHub/Vercel

Sube los archivos modificados y el nuevo `kinesiology.js` al mismo nivel que `index.html`. Mantén el orden de carga de scripts en `index.html`: `data.js`, `kinesiology.js`, `cfg.js` y finalmente `app.js`.
