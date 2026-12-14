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
