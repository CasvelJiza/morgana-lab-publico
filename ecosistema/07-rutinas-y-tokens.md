# 07 · Rutinas vivas y economía de tokens

El ecosistema se mueve en tres capas: scripts del nodo (costo cero de
modelo), hooks sin agente (costo cero en silencio) y tareas programadas
del asistente (las únicas que gastan tokens). Versión pública saneada:
quedan las ideas; salen los horarios exactos, las cifras y los nombres.

## Rutinas del nodo (scripts, sin modelo)

- Limpieza nocturna de servicios, a diario.
- Limpieza de temporales, semanal.

Cuando un proyecto del ecosistema se cierra, sus rutinas salen del
programador en la misma pasada: no quedan relojes huérfanos corriendo
«por si acaso».

## Hooks sin agente (la capa que no gasta)

| Hook | Función en una línea |
|---|---|
| `centinela-puerta` | Drena la cola de la centinela; despierta solo con eventos (detalle en [04](04-centinela.md)) |
| `nodo-pin-vida` | Vida del nodo con doble pin; despierta solo al cambiar el estado |
| `puente-salud` | Salud del puente de alertas; despierta solo ante fallo duro |
| `ojito-mascota` | Ronda de la mascota solo si el dueño está fuera y sin visita |

La idea central: **vigilar no debería costar tokens**. Un script que
corre cada pocos minutos y calla cuando no hay nada nuevo protege igual
que un agente que despierta a «mirar» — y cuesta cero. El agente solo
entra cuando hay algo que interpretar.

## Tareas programadas del asistente

Existen, en lo general:

- **Diarias**: un resumen matutino, revisión y vigilancia espaciada del
  correo, la actualización diaria del avatar según el clima, refrescos de
  espacios de trabajo, un registro nocturno de hábitos y un **resumen
  nocturno de tokens** que mide el gasto real del día.
- **Semanales y mensuales**: una revisión financiera semanal y
  recordatorios de pagos y fechas.
- **De una sola vez**: avisos sembrados para eventos futuros (una salida
  discográfica esperada, una ventana de devolución, un concierto).
- **Un latido periódico** del runtime.
- Y «vigilantes» de misiones puntuales, casi todos **deshabilitados** al
  cerrarse su misión; se reactivan solo si la misión vuelve.

## La economía de tokens (la lección grande)

Los tokens del asistente se agotaron por primera vez en una semana de
trabajo extraordinario: la maquinaria de fondo había llegado a correr
**cientos de sesiones de agente al día**, la mayoría para vigilar cosas
que un script vigila gratis. El paquete de ahorro se aplicó en tres
rondas, bajo un principio del dueño: **«en casa se ahorra, fuera se
protege igual o mejor»**.

- **Pausadas** (definición conservada, se reactivan a su palabra): las
  rutinas de fotos del asistente. Son lo más querido y lo más caro; se
  pidan cuando se quieran, no corren solas.
- **Lo diario, una vez**: lo que corría varias veces al día (como el
  avatar) pasó a una sola corrida que además avanza su propia rotación.
- **El correo se espació**: la vigilancia frecuente pasó de minutos a
  horas. Nada urgente se pierde: lo de seguridad tiene su propia vía.
- **Vigías a hooks sin agente**: la vida del nodo, la salud del puente y
  la ronda de la mascota dejaron de ser tareas de agente (sus versiones
  de agente quedaron deshabilitadas como respaldo). La protección
  **mejoró**: el puente se revisa con más frecuencia que antes, por cero
  tokens.
- **Apagados**: los vigías de batería de la consola y de temperatura del
  nodo — información que no cambiaba ninguna decisión.
- **Medición**: el resumen nocturno de tokens mide el gasto real de cada
  día y su reparto (conversación, mantenimiento, trabajo programado).
  Sin medición, el ahorro es una corazonada; con medición, las corridas
  agendadas bajaron en un orden de magnitud.

## Crédito externo

Queda además una cuenta con **crédito prepago** en un proveedor externo
de inferencia (Venice): sin recarga automática, y el crédito comprado no
caduca. Es del dueño, y lo conserva para un back futuro que montará él
mismo bajo sus propias políticas.
