# Barbería: reservas en línea, panel y caja

Sistema que hice para un barbero que trabaja solo. Este repositorio es una **vitrina**: explica el proyecto y lo muestra con capturas. El código es privado.

Los nombres, precios y datos de las capturas son inventados.

## El problema

Un barbero solo no puede atender y contestar mensajes a la vez.

## La solución

- El cliente reserva por su cuenta desde una página web, sin crear cuenta.
- La base de datos impide que dos personas tomen la misma hora.
- El dueño ve sus citas, cobra y cierra la caja desde el teléfono.

## Capturas de pantalla

| Página de reservas | Confirmación | Panel: hoy | Panel: caja |
|---|---|---|---|
| <img src="capturas/pagina.png" width="200" alt="Página de reservas"> | <img src="capturas/confirmacion.png" width="200" alt="Confirmación de la cita"> | <img src="capturas/panel-hoy.png" width="200" alt="Citas de hoy en el panel"> | <img src="capturas/panel-caja.png" width="200" alt="Caja del día"> |

## Cómo funciona

1. El cliente elige servicio, día y hora, y deja su nombre y teléfono.
2. El sistema frena robots, revisa los datos y guarda la cita.
3. El dueño la ve en su panel.
4. Al cobrar, registra el monto y el método de pago.
5. La caja se calcula sola con esos cobros.

## Con qué está hecho

| Herramienta | Para qué |
|---|---|
| HTML, CSS y JavaScript | Página de reservas y panel |
| Supabase (PostgreSQL) | Base de datos, inicio de sesión y reglas de seguridad |
| Cloudflare Turnstile y Pages | Protección contra robots y publicación |
| GitHub Actions | Respaldo diario cifrado |
| Enlaces de WhatsApp | Mensajes ya escritos; el envío lo hace una persona |

## Qué cuidé

- Del cliente solo se guarda nombre y teléfono.
- Al panel solo se entra con un usuario autorizado; las reglas están en la base de datos.
- El proyecto tiene pruebas automáticas.

## Cómo se hizo

Desarrollado con ayuda de asistentes de IA para programar y revisar; las decisiones del producto y las pruebas de uso fueron mías.
