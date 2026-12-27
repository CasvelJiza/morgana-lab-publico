# 06 · La red de la casa

Versión pública saneada: queda la topología; salen todas las direcciones.

## Topología

- **El módem del proveedor de internet**: puerta de enlace y **servidor
  DHCP** de la casa. Su WiFi está **apagada**.
- **Una malla WiFi en modo punto de acceso** (Deco M5): la WiFi de la
  casa la da la malla; el direccionamiento lo sigue dando el módem.
- **Una red privada superpuesta** (VPN de malla entre los dispositivos
  del dueño): por ella se llega a todo lo sensible del nodo (ver
  [01](01-nodo.md)).
- El nodo tiene firewall de host activo.
- Las direcciones de los equipos clave están **reservadas en el DHCP**
  para que no cambien: la centinela depende de encontrar siempre al nodo,
  a la cámara y al teléfono del dueño en el mismo sitio.

## Servicios servidos por la red privada

- La **bóveda** se publica por HTTPS solo dentro de la red privada,
  contra su servicio local (ver [05](05-boveda.md)).
- En su momento, una interfaz web de modelos locales también se sirvió
  así; hoy está apagada.
- Nada del nodo se publica a internet: todo servicio sensible vive tras
  la malla o tras el firewall del host.

## Los otros dispositivos

- **Una consola portátil** (Steam Deck OLED): la «mesa pesada» — trabajo
  pesado ocasional y espejo de la biblioteca musical. Regla de la casa:
  limpia en RAM y almacenamiento, sin procesos zombis ni restos; cada
  misión reporta su huella final. Su vigía de batería está apagado
  mientras pasa temporadas apagada.
- **Una tableta**: escucha y puente (p. ej. para espejar la pantalla del
  reproductor de música; el toque de conexión lo da el dueño).
- **El reproductor Hi-Fi** (HiBy R4): el depósito final de la biblioteca
  musical (ver [08](08-biblioteca-y-rola.md)); no es un nodo de red.

## Sin decidir (registrado, no asumido)

- Actualizar o no el firmware de la malla WiFi.
- El enlace de red a una de las estancias.
- Compartir la ubicación en tiempo real del dueño para afinar la
  centinela (propuesta registrada; la respuesta por el lado de costos
  fueron los hooks con presencia, ver [04](04-centinela.md)).
