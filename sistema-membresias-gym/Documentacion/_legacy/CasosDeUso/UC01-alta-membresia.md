# UC01 - Alta de Membresía

## Objetivo
Permitir que un nuevo socio se registre y adquiera una membresía.

## Actores
- Socio (primario)
- Staff de recepción (secundario)
- Pasarela de pago

## Precondiciones
- El socio dispone de un correo válido.
- La lista de planes vigentes está actualizada.

## Flujo Principal
1. El socio completa el formulario de alta con datos personales.
2. El sistema valida la información y muestra planes disponibles.
3. El socio selecciona un plan y método de pago.
4. El sistema procesa el pago mediante la pasarela configurada.
5. El sistema confirma la membresía y genera el comprobante.

## Flujos Alternativos
- A1: Pago rechazado → informar al socio y permitir reintento.
- A2: Plan no disponible → solicitar seleccionar otro plan.

## Reglas de Negocio
- Cada socio debe tener un identificador único.
- Pagos recurrentes se renuevan automáticamente salvo cancelación explícita.
