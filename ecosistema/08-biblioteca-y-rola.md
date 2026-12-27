# 08 · La biblioteca y «la rola del día»

La biblioteca vive en la tarjeta de un reproductor Hi-Fi portátil y su
inventario en el repositorio del proyecto (`biblioteca/` en esta copia).

## La biblioteca musical

| Dato | Valor |
|---|---|
| Hogar | Tarjeta microSD **exFAT** del reproductor (HiBy R4), restaurada en su momento bit-idéntica desde un espejo: 1,723 archivos, 1,723 hashes iguales |
| Tamaño | **1,204 pistas / 116 álbumes / 30 artistas**, ~110 horas, ~249 GB |
| Regla de forma | **Una edición por álbum**; género fino, jamás «Rock» genérico |
| Inventario canónico | El inventario general de la colección (CSV + MD equivalentes), con copias en la nube. La bandera «espejo en la consola» consta como **por verificar** en todas las filas hasta cruzarla con la consola encendida |
| Staging | Una carpeta de trabajo en el nodo, con su protocolo de caza documentado |
| Cadena de escucha firmada | Presets de ecualización del reproductor ajustados al oído del dueño para sus dos pares de audífonos. No se restaura ninguna cadena sin su palabra |

### El wow en dos fases (la regla de calidad de la casa)

1. **Compuerta de audio, canción por canción, pase estricto**: formato
   declarado vs real, calidad genuina con espectrograma anti-upsample,
   integridad del archivo, duraciones y tracklist contra la edición
   oficial.
2. **Solo lo que pasa se libera al tuneo**: metadatos con **unicidad** de
   campos clave (un solo ARTIST/ALBUMARTIST/ALBUM/TITLE/GENRE por pista;
   los *feats* viven en el TITLE, nunca en ARTIST), género fino, letras,
   orden — y **portada verificada por HASH** contra la oficial de la
   edición exacta, jamás buscada por título.

Y la **compuerta de aceptación**: el respaldo de una misión en el nodo
**no se borra al cerrar la misión**, sino hasta que el dueño abre el
material en su dispositivo y confirma.

## «La rola del día» — el archivo canónico

| Dato | Valor |
|---|---|
| Forma | Un sitio web servido **solo por la red privada** |
| Contenido | Fichas de canciones con portada oficial guardada en local y **marca de escuchado con fecha** |

- Las primeras fichas fueron **rescatadas intactas, palabra por
  palabra**, del historial de versiones del espacio original donde
  nacieron. Una de ellas se reescribió por completo y quedó
  **honestamente marcada como reescrita**: su original no existe en
  ninguna fuente.
- **Regla permanente**: ninguna ficha nace sin archivarse **primero** en
  el nodo; la prosa rescatada jamás se reescribe.
- La producción de fichas nuevas está **pausada** por la congelación de
  recomendaciones (ver [10](10-reglas-de-la-casa.md)).
