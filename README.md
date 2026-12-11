# Directorio "¿A quién consulto?" — Estilo Oficina

Página única (`index.html`, sin dependencias ni build) para que el equipo sepa a quién consultar cada tema.

## Cómo editar el contenido

Todo está en el bloque **DATOS** al inicio del `<script>` de `index.html`:

- `AREAS`: áreas y el orden en que aparecen.
- `PEOPLE`: responsables. Pon en `wa` el número de WhatsApp con código de país, solo dígitos (ej. `51987654321`) y aparece el botón para escribirles.
- `CONSULTAS`: cada tarjeta. `kw` son sinónimos para el buscador (no se muestran).
- `SHARE_URL`: enlace oficial que copia el botón "Enlace".

Procesos y Glosario siguen en HTML normal.

> No publiques aquí DNI, listas completas de personal ni datos personales: este repositorio puede ser visible para otros.
