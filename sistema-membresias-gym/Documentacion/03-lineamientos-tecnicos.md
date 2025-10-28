# 03 - Lineamientos Técnicos

## Stack sugerido
- Frontend: Next.js + TypeScript + TailwindCSS.
- Backend: Node.js (NestJS o Express modular) con TypeScript.
- Datos: PostgreSQL administrado con migraciones automatizadas.

## Buenas prácticas mínimas
- Tests automáticos para flujos críticos de pagos y renovaciones.
- Logs estructurados y métricas de negocio básicas.
- Gestión de secretos mediante almacén seguro (ej. Vault, AWS Secrets Manager).

## Entregables esperados
- Pipeline CI/CD con verificación de tests y lint.
- Scripts de infraestructura como código para provisioning básico.
- Checklist de seguridad previo a lanzamiento.
