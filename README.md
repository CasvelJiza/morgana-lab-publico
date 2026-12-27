# morgana-lab · instantánea pública

Esto es una **instantánea pública y saneada** de un proyecto personal de
automatización doméstica asistida por IA: una mini PC siempre encendida que
corre la vigilancia de la casa, una bóveda de credenciales autoalojada y el
archivo de una biblioteca musical cuidada a mano, todo orquestado por un
asistente de IA que vive en la nube y trata al equipo local como «los
fierros».

El repositorio original es privado y operativo. Esta copia existe para
compartir **la arquitectura y las ideas** — que es lo que puede servirle a
alguien más — sin compartir el mapa de una casa real.

## Qué contiene

- **`ecosistema/`** — el mapa del ecosistema, documento por documento: el
  nodo, la centinela (vigilancia con detección local y reglas de presencia),
  la bóveda, la red, las rutinas y la economía de tokens, la biblioteca y
  las reglas de la casa.
- **`biblioteca/`** — el inventario general de una colección musical en un
  reproductor Hi-Fi portátil: 1,204 pistas, 116 álbumes, 30 artistas, con
  formato y calidad por álbum. Es el resultado de un protocolo de calidad
  en dos fases (primero se audita el audio, canción por canción; solo lo
  que pasa se pule) que se describe en
  [`ecosistema/08-biblioteca-y-rola.md`](ecosistema/08-biblioteca-y-rola.md).

## Qué se quitó, y por qué

El saneado es deliberado y completo. De los documentos originales se
retiró o generalizó todo lo que apunta a una casa, una red o una persona
concretas:

- direcciones IP, nombres de host, dominios de red privada y puertos de
  los servicios;
- nombres de personas, cuentas y datos de identidad;
- zonas concretas de la casa, coordenadas de cámara y horarios ligados a
  rutinas personales;
- cifras financieras, montos, horarios de la vida diaria y mediciones
  operativas puntuales.

Lo que queda es lo que el proyecto tiene de transferible: las decisiones
de diseño, las reglas que las gobiernan y las lecciones que las parieron.

## Estado de la instantánea

Diciembre de 2026. El ecosistema sigue vivo y cambiando en su repositorio
privado; esta copia no se actualiza en automático — es una foto, no un
espejo.
