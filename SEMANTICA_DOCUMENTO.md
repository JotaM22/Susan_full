# Informe de tesis de posgrado

El proyecto utiliza XeLaTeX. El archivo principal es `main.tex`. La presentación institucional reside en `estilos.sty`, las tablas en `tablas.sty` y la secuencia de páginas en `estructura.sty`.

## Estructura del informe

| Comando | Función |
|---|---|
| `\caratulaInforme` | Compone la cubierta con el escudo, el grado y el título entre dos líneas. Inicia la numeración romana en la hoja siguiente. |
| `\preliminar` | Abre una página con título independiente del espaciado del cuerpo. |
| `paginaPersonal` | Alinea la dedicatoria y el agradecimiento a la derecha. |
| `\preliminarIndexado` | Registra el título del resumen o del abstract en el índice general. |
| `\indicesInforme` | Lee los archivos toc, lot y lof. Reserva un mínimo de cuatro páginas para el índice general y una para cada lista. |
| `\inicioInforme` | Reinicia la numeración arábiga. |
| `\portadillaCapitulo` | Incrementa el contador del capítulo y cuenta su portadilla sin imprimir el folio. |

La composición de los índices se actualiza en pasadas sucesivas de XeLaTeX. La portadilla del primer capítulo ocupa la página 1. El texto del capítulo comienza en la página 2.

## Cuerpo del informe

Después de cada portadilla, usar `\tituloCapitulo` con el mismo nombre. La jerarquía continúa con \seccionInforme, \subseccionInforme y \analisisInforme. El capítulo y el segundo nivel pasan a mayúsculas en el texto y en el índice. Los contadores dependen del nivel superior.

Los encabezados dejan 6 pt antes del texto o del título siguiente. Usar listaTrasTitulo sin espacio manual. Para cerrar el informe, usar \tituloReferencias y una llamada a \referencia por obra citada.

En los párrafos, vincular cada afirmación con su fundamento y con el caso concreto. Revisar la continuidad entre oraciones, la cobertura de cada fuente y la correspondencia entre las citas y las referencias.
