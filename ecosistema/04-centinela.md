# 04 · La centinela

La centinela es la vigilancia de la casa. **El asistente es el único
notificador**, y todo lo suyo se narra en un chat dedicado, nunca en el
chat principal. Versión pública saneada: queda la arquitectura; salen las
zonas de la casa, los horarios y las personas.

## Componentes

| Pieza | Detalle |
|---|---|
| Cámara | Una cámara IP motorizada con RTSP (Tapo C210). En su app: notificaciones OFF, seguimiento de movimiento OFF, detección de persona ON |
| Frigate | Contenedor Docker. Grabación en alta resolución (2K), detección local en tiempo real y retención de días en el propio nodo; la tarjeta de la cámara graba siempre como respaldo |
| Servicio | Un servicio propio y permanente en el nodo: patrulla, estado y cola de eventos viven ahí |
| Presencia | El teléfono del dueño en la red local (detectado por su dirección de hardware): tras unos minutos sin verlo, se considera fuera |
| Presets | Varios encuadres guardados (la puerta principal y las estancias). Al perder a la persona hay una **pausa breve en la puerta** antes de buscar por cercanía |
| Modo ancla | Para cierto tipo de visita recurrente, al perder a la persona la cámara se ancla en la puerta principal alternando con la sala, en vez de hacer el tour completo por los encuadres |
| Watchdog | El propio servicio se vigila: si su latido se detiene más allá de un umbral breve, se reinicia y deja registro en la cola |

## La regla (inquebrantable, del dueño)

> **«Estoy en casa, relaja. No estoy, maximiza.»**

- En casa: **cero notificaciones** (los latidos de estado se apagan).
- Fuera: aviso inmediato de salida, narración en vivo de cualquier visita
  e **informe de ausencia en cada regreso**. La única omitida es **la
  mascota**; cualquier otra persona abre visita con alerta máxima y
  seguimiento por encuadres; la visita cierra tras un rato sin personas.
- **De noche**: la centinela se arma aunque el dueño esté en casa.
- La identidad se juzga con el **mejor frame de rostro** de toda la
  visita. Un frame borroso donde no se distinguen los rasgos **nunca**
  basta para decir «no es el dueño».
- Antes de declarar una salida «no capturada» se revisa el **clip
  grabado** (regla fija).
- El paradero de la mascota solo se afirma con evidencia: nada de suponer
  dónde está si no se le ve.

## Los hooks que la vigilan (sin agente: cero tokens en silencio)

La capa de vigilancia frecuente no la hacen agentes que despiertan a
intervalos, sino *hooks*: scripts diminutos que corren solos y solo
despiertan al asistente cuando hay algo real que contar. Todos entregan
en el chat dedicado.

| Hook | Qué hace |
|---|---|
| `centinela-puerta` | Drena la cola de la centinela y despierta al asistente solo con registros nuevos: salida, persona en puerta, fin de visita, regreso, watchdog |
| `nodo-pin-vida` | Pinea el nodo por el puente SSH; ante un fallo re-pinea poco después y solo despierta al asistente con el cambio de estado confirmado (sin vida / recuperado / sigue sin vida tras horas) |
| `puente-salud` | Vigila la salud del puente de alertas; despierta solo ante un fallo duro nuevo o el mismo fallo persistiendo por horas |
| `ojito-mascota` | La ronda de la mascota: despierta solo si el dueño está **fuera**, no hay visita activa y pasó un buen rato de la última ronda. La ronda mira el rastro de «mascota» de Frigate y hace UN vistazo a la sala, devolviendo la cámara a la puerta |

Los crons de agente que antes hacían este trabajo quedaron
**deshabilitados como respaldo** cuando los hooks tomaron el relevo.

## Fantasmas conocidos (verificar el frame antes de declarar intruso)

Toda casa tiene sus falsos positivos recurrentes; estos están catalogados:

- Ciertas texturas de muros bajo luz infrarroja, leídas como «persona»
  con confianza media.
- Un póster junto a la puerta, cuya silueta engaña al detector.
- La mascota sentada erguida, clasificada «persona».
- Reflejos, rostros y contenido de la televisión encendida de noche.

El cierre temprano de una visita solo procede con falso positivo
**verificado** frame por frame; jamás se enmascaran zonas en el detector
(«sin huecos»: la detección queda intacta y el filtro es la verificación
visual).

## Lección operativa permanente

Las definiciones de hooks **jamás se editan a mano en disco**: el runtime
rechaza en silencio toda corrida de un hook cuya definición cambió fuera
de la vía oficial de actualización (así murió una vez la narración en
vivo durante una noche entera, y una entrada real se avisó tarde). Todo
cambio va por la vía oficial y se verifica con un marcador positivo; **el
silencio no es salud**.
