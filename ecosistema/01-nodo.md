# 01 · El nodo

Verificado en vivo contra el equipo (servicios, contenedores, sockets y
rutinas programadas). Versión pública saneada: sin direcciones de red ni
puertos.

## Ficha

| Dato | Valor |
|---|---|
| Equipo | Mini PC de escritorio (factor de forma reducido) |
| CPU | Intel Core i7 de 10.ª generación, 8 núcleos / 16 hilos |
| RAM | 8 GiB (+ swap amplia, casi sin uso) |
| Disco | NVMe de ~226 GiB |
| SO | Debian GNU/Linux 13 |
| Contenedores | Docker |
| Red | Red local + red privada superpuesta (VPN de malla) |
| Acceso | SSH por llave, a través de la red privada |

## Servicios (systemd)

| Servicio | Función |
|---|---|
| La centinela | La patrulla de la cámara (ver [04](04-centinela.md)) |
| «La rola del día» | El archivo de fichas musicales (ver [08](08-biblioteca-y-rola.md)) |
| Jupyter Lab | Cuadernos, para trabajo ocasional |
| Docker | Frigate y Vaultwarden |
| La red privada | La malla que conecta los dispositivos del dueño |
| Rutinas (cron) | Las tareas programadas del nodo (ver [07](07-rutinas-y-tokens.md)) |
| SSH | Acceso por llave |
| Actualizaciones | Automáticas, solo de seguridad |
| Framework de agentes | **Detenido y deshabilitado**: queda el programa sin persona ni llaves, como reserva del dueño |

## Contenedores Docker

| Contenedor | Imagen | Notas |
|---|---|---|
| `frigate` | Frigate (proyecto abierto) | Detección y grabación de la centinela; su interfaz y sus flujos de video viven en la red local; su API queda interna |
| `vaultwarden` | Vaultwarden (proyecto abierto) | La bóveda; el acceso canónico es por HTTPS dentro de la red privada (ver [05](05-boveda.md)) |

## Exposición

- **Solo red privada**: el archivo de «la rola del día» se enlaza
  únicamente a la interfaz de la malla.
- **HTTPS dentro de la red privada**: la bóveda se sirve con un proxy
  inverso con certificado, sin tocar la red local abierta ni internet.
- **Solo loopback**: nada permanente. El framework de agentes, si el dueño
  lo levanta algún día, escucha en un puerto efímero de loopback que
  cambia en cada arranque y jamás se documenta como fijo.
- **Red local, con el firewall del host como compuerta**: SSH, la bóveda
  vía Docker, la interfaz de Frigate y Jupyter. La regla práctica de la
  casa: lo sensible se consume por la red privada, no por la LAN abierta.

## Mantenimiento propio del nodo

- Limpieza programada de temporales, una vez por semana, de madrugada.
- Limpieza nocturna de servicios, a diario.
- La temperatura solo se avisa si empieza a afectar al equipo; el vigía
  de temperatura por agente está apagado por economía de tokens (ver
  [07](07-rutinas-y-tokens.md)).
- El inventario se verifica en vivo periódicamente; donde un documento
  viejo y el estado vivo difieren, gana el vivo y la diferencia queda
  anotada.
