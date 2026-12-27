# 05 · La bóveda (Vaultwarden)

Este documento registra **existencia y acceso, nada más**: ningún valor,
ninguna credencial y ningún detalle de su contenido vive en el
repositorio, por diseño. Versión pública saneada: sin direcciones ni
endpoints.

## Estado

| Dato | Valor |
|---|---|
| Software | Vaultwarden (autoalojado, en contenedor Docker) |
| Exposición | **Solo por la red privada**, servida por HTTPS. Sin acceso desde la red local abierta ni desde internet |
| Registro de cuentas | Cerrado |
| Contraseña maestra | Solo del dueño. Jamás por chat, jamás pasa por el asistente ni por nadie más: es un límite absoluto (ni con aprobación de nadie) |

## La sesión operativa

El dueño aprobó una **sesión operativa** que vive solo en la memoria
volátil del nodo, para que un ayudante pueda recuperar credenciales por
nombre exacto sin que el asistente vea jamás los valores. La sesión muere
si: el nodo se reinicia, cambia la contraseña maestra, o el dueño ordena
bloquear. Lección registrada: antes de desbloquear se sincroniza primero
(el orden inverso deja la sesión en un estado engañoso).

## El ayudante

Un pequeño ayudante local acompaña a la bóveda: dada una credencial por
**nombre exacto**, la recupera para el flujo que la necesita sin exponer
su valor al asistente (apoyo de inicio de sesión, verificación de sesión,
bloqueo/desbloqueo). Ningún script del ayudante contiene valores.

## Pendiente

- Separar una **colección operativa** dentro de la bóveda
  (endurecimiento para un día tranquilo, sin prisa).
