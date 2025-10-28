# 02 - Arquitectura Base

## Vista general
- Frontend web responsivo sobre framework moderno (por ejemplo, Next.js).
- API modular con autenticación basada en tokens.
- Servicios de dominio separados para socios, planes y pagos.
- Base de datos relacional con auditoría de transacciones.

## Integraciones
- Pasarela de pagos externa para cobros y renovaciones.
- Servicio de correo para notificaciones.
- Exportación de reportes contables.

## Decisiones iniciales
- Preferir arquitectura hexagonal para aislar dominio de infraestructura.
- Auditar eventos de pago y renovaciones para trazabilidad.
- Automatizar renovaciones y recordatorios mediante jobs programados.
