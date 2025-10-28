# Biblioteca de Prompts de Proyectos

Este árbol organiza prompts y documentación auxiliar para generar proyectos completos desde cero. Cada proyecto vive en una carpeta dedicada con su documentación, prompts operativos y artefactos resultantes.

## Estructura general

- `templates/`: Plantillas reutilizables para documentación y prompts.
- `_shared/`: Estándares, glosarios y recursos comunes a todos los proyectos.
- `<proyecto>/`: Carpeta específica de un proyecto con documentación mínima y prompts base listos para adaptar.

Sigue las convenciones descritas en cada carpeta para mantener consistencia y acelerar la generación de nuevos proyectos.

## Ejemplo de uso

- Copia una carpeta base (ej. `sistema-membresias-gym`) y personaliza los archivos `Documentacion/00-03-*.md` con tu contexto real.
- Toma un prompt, por ejemplo `Prompts/contexto-inicial.md`, rellena el “Input mínimo” y pídeselo al modelo IA.
- Guarda la respuesta en la misma carpeta si aporta valor; expande con material de `_legacy/` cuando el proyecto crezca.

Prompt de ejemplo listo para pegar:

```markdown
# Prompt: Contexto Inicial

## Input mínimo
- Resumen del negocio y metas inmediatas: Gimnasio MFit quiere vender membresías premium online y reducir bajas por impago.
- Usuarios finales y pains principales: Socios (alta online sin fricción), staff (control de pagos y asistencia), marketing (reportes semanales).
- Sistemas existentes o restricciones relevantes: CRM on-prem con export CSV diaria, pasarela vigente MercadoPago, normativa local de protección de datos.

## Instrucciones para el modelo
1. Confirmar si el contexto permite avanzar o sugerir preguntas puntuales.
2. Resumir objetivos concretos para el primer release.
3. Identificar riesgos tempranos y dependencias clave.

## Formato esperado
- Sección `Preguntas abiertas`.
- Sección `Objetivos del Release 1`.
- Sección `Riesgos y dependencias`.
```
