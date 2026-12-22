# Plan de cambio físico

App móvil para planificar un cambio físico: registro inicial, plan de entrenamiento de fuerza por fases y grupos musculares, running opcional, comidas con raciones según el objetivo (déficit o superávit), intolerancias, favoritas, lista de la compra, seguimiento de peso y grasa, objetivos, constancia, asesor con IA e importación de actividades de Strava.

## Archivos

- `index.html`: la app completa (HTML, CSS y JavaScript en un solo archivo).

## Cómo funciona

La app está pensada para ejecutarse como artifact de Claude. Usa las capacidades del entorno (`window.claude.use(...)`):

- `db`: datos del usuario (perfil, plan, comidas, seguimiento…).
- `assets`: fotos de seguimiento.
- `sample`: asesor con IA.
- `mcp` (Strava): sincronización de actividades.
- `downloads`: menú para imprimir.

Abierta fuera de ese entorno, la interfaz carga pero no guarda datos ni puede usar esas funciones.

Las imágenes de recetas y ejercicios (`img/`) no están incluidas en este repositorio.
