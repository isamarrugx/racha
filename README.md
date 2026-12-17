# Racha

Entrenador de mecanografía personal, estilo Monkeytype, para llegar a 100 wpm.

- Tests por tiempo (15, 30, 60, 120 s) y por palabras, en español, inglés o mezcla.
- Mayúsculas, puntuación (¿ ¡ incluidos), números, tildes y fragmentos de código (Python, JavaScript, Java, C, SQL).
- Modo adaptativo: repite las teclas, combinaciones y palabras en las que más fallas.
- Teclado en pantalla que marca la siguiente tecla y el dedo (US · Mac, Español, Latinoamericano).
- Plan diario de 20 minutos con ruta semanal: la meta solo sube si cumples precisión, cierres y sesiones.
- Clases con progreso separado: Español, Inglés, Números, Mayúsculas y signos, y clases propias que mezclan lo que quieras.
- Análisis detallado de cada error al terminar cada test.
- Misiones, logros, XP y racha de días.

Es un solo archivo `index.html`, sin dependencias ni build. Los datos se guardan en el navegador
(`localStorage`); en Progreso → "Respaldo de tus datos" se pueden copiar y restaurar.

## Despliegue

En Vercel: importar el repositorio y desplegar con la configuración por defecto (Framework Preset: Other).
