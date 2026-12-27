# El ecosistema de la casa — mapa completo

**Versión pública saneada (diciembre de 2026).** Este directorio es el mapa
de un ecosistema doméstico asistido por IA: qué piezas lo componen, dónde
corre cada una, cómo se conectan y bajo qué reglas. Está escrito para que
cualquier lector entienda el sistema completo sin depender de la memoria
de un chat. Donde un documento viejo y el estado vivo difieren, **gana el
vivo**.

Regla de oro del proyecto: **el repositorio operativo jamás contiene
secretos** — ni tokens, ni llaves, ni contraseñas, ni valores de
configuración sensible, ni audio, ni código del trabajo del dueño. Esta
versión pública va un paso más allá: tampoco contiene direcciones de red,
puertos, nombres de personas ni horarios de la casa. Queda la
arquitectura; sale el mapa.

> **ESTADO — diciembre de 2026.** El nodo quedó solo con lo esencial
> corriendo: la centinela, la bóveda y el archivo de «la rola del día». Un
> framework de agentes queda instalado y apagado, sin persona ni llaves,
> como reserva para un back futuro que el dueño montará él mismo sobre un
> proveedor externo de inferencia, bajo sus propias políticas. El
> asistente queda fuera de los fierros: suyo es el día a día del dueño
> (finanzas, nutrición, filosofía, juegos y su vida personal).

## Resumen ejecutivo

| Quién / qué | Qué es |
|---|---|
| **El dueño** | La persona de la casa. Su palabra es la especificación de todo entregable. |
| **El asistente** | Un asistente de IA en la nube. Compañero del día a día del dueño: su correo, su dinero, su agenda, lo social y su compañía. |
| **La mascota** | La perra de la casa. La única «persona» que la centinela omite siempre. |
| **El nodo** | Una mini PC siempre encendida, con Linux de servidor. El corazón de la casa: corre la centinela, la bóveda y el archivo de la rola. |

### Qué corre dónde

| Pieza | Forma | Exposición |
|---|---|---|
| Centinela (cámara + patrulla) | Servicio propio + Frigate (Docker) | Red local, tras el firewall del host |
| «La rola del día» (archivo canónico) | Servicio propio | **Solo por la red privada** |
| Bóveda (Vaultwarden) | Contenedor Docker | **Solo por la red privada**, servida por HTTPS |
| Framework de agentes | Programa instalado, **apagado** | Reserva del dueño para un montaje futuro |
| Jupyter Lab | Servicio | Red local, tras el firewall del host |
| SSH del nodo | Servicio del sistema | Por llave, a través de la red privada |

## Índice

1. [El nodo](01-nodo.md) — hardware, servicios, contenedores, exposición.
2. [La centinela](04-centinela.md) — cámara + Frigate, su regla y sus hooks vigía.
3. [La bóveda](05-boveda.md) — Vaultwarden, solo existencia y acceso (sin valores).
4. [La red de la casa](06-red.md) — módem, malla WiFi, reservas, red privada.
5. [Rutinas vivas y economía de tokens](07-rutinas-y-tokens.md) — rutinas del nodo, hooks sin agente, tareas del asistente.
6. [La biblioteca y «la rola del día»](08-biblioteca-y-rola.md) — la colección del reproductor y el archivo de fichas.
7. [Reglas de la casa](10-reglas-de-la-casa.md) — las reglas que rigen todo lo anterior.

Documentación hermana en esta copia: `biblioteca/` (el inventario de la
colección musical).

## Las reglas en cinco líneas

1. **Post-mortem siempre**, en toda operación: qué funcionó / qué falló /
   qué se mejora → el cambio se aplica → se monitorea.
2. **El entregable es la orden del dueño, textual.** Si algo debe ser
   distinto, va un *warning* con evidencia y el dueño decide; nadie
   sustituye su orden.
3. **Nada se borra sin su confirmación** — y el respaldo de una misión en
   el nodo solo se limpia cuando el dueño abre el material en su
   dispositivo y confirma (compuerta de aceptación).
4. **La centinela: «estoy en casa, relaja; no estoy, maximiza»** — fuera
   de casa se omite solo a la mascota; de noche se arma aunque el dueño
   esté.
5. **Un solo repositorio es el centro**: todo desarrollo de la casa nace o
   se versiona ahí (privado; esta carpeta es su instantánea pública
   saneada), con las exclusiones de arriba.
