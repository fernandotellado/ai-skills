# Plantillas del informe

Escribe en lenguaje llano, para alguien que no programa. Explica los términos técnicos la primera vez que aparezcan. No pongas más secciones de las que tengas datos para llenar.

## Informe de un plugin

```
## [Nombre del plugin]

**Veredicto:** [Instalar / Instalar con precauciones / No instalar]
**En una frase:** [el motivo principal del veredicto]

### Lo que he comprobado

- Origen: [directorio oficial / web del autor / otro] ([enlace])
- Estado en el directorio: [sin avisos / cerrado (fecha, motivo) / no probado con las tres últimas versiones mayores]
- Última versión y fecha: [versión, fecha]
- Mantenimiento: [lo que dicen el registro de cambios, el soporte y el canal de seguridad]
- Vulnerabilidades publicadas: [ninguna publicada / resumen: cuántas, gravedad, si están corregidas y cuánto tardaron]
- Cambios de dueño: [no hay indicios / indicios encontrados]
- Servicios externos: [cuáles, qué datos envían, si necesitan clave de API]

Cada dato lleva su fuente: [enlace] o «dato aportado por el usuario». Consulta hecha el [fecha].

### Indicios que conviene vigilar

- [solo si los hay, marcados como indicios y no como hechos]

### Lo que no he comprobado

- El código del plugin. Esta revisión no lo lee.
- [cualquier dato al que no se haya podido acceder, y por qué]

### Qué te recomiendo hacer

1. [acción principal]
2. Probarlo primero en una copia de la web, no en la web publicada.
3. [precauciones concretas si el veredicto es «con precauciones», o alternativa si es «no instalar»]
```

## Repaso de varios plugins

Empieza por un resumen de dos o tres frases con lo más urgente. Después, la tabla ordenada por urgencia (cerrados y con vulnerabilidades sin corregir primero, los que están bien al final):

```
| Plugin | Estado | Señal principal | Acción |
|--------|--------|-----------------|--------|
| [nombre] | [activo / inactivo] | [cerrado por seguridad / vulnerabilidad sin corregir / sin mantenimiento aparente / duplica a X / sin incidencias] | [eliminar / sustituir / vigilar / mantener] |
```

Debajo de la tabla:

- Una línea por cada plugin marcado para eliminar o sustituir, con el motivo y, si la hay, una alternativa.
- La lista de lo que no se ha comprobado, empezando por el código.
- Cuándo conviene repetir el repaso.

## Frases que no se usan

- «Este plugin es seguro.» Di qué señales son buenas y qué no se ha comprobado.
- «Este plugin está infectado» o «es malicioso», salvo que una fuente oficial lo diga. En ese caso, cita la fuente.
- Cualquier dato sobre versiones, fechas o vulnerabilidades que no salga de una fuente consultada o de lo que ha pegado el usuario.
