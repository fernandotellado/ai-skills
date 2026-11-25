# Cómo interpretar cada señal

Cada señal por separado dice poco. Lo que permite decidir es la combinación. Un plugin que lleva meses sin actualizarse puede estar perfectamente si es pequeño y hace una sola cosa, y otro con versiones cada semana puede ser un problema si cada versión arregla lo que rompió la anterior.

## Avisos del directorio de WordPress.org

### Plugin cerrado

El directorio muestra un aviso rojo cuando un plugin se cierra. El texto en inglés es de este tipo:

> This plugin has been closed as of [fecha] and is not available for download.

Y a veces añade una de estas dos frases:

> This closure is temporary, pending a full review.

> This closure is permanent.

El motivo se muestra unos 60 días después del cierre, con una de estas etiquetas:

| Motivo | Qué significa | Qué hacer |
|--------|---------------|-----------|
| Security Issue | Se encontró un problema de seguridad | No instalar. Si ya está instalado, retirarlo y buscar alternativa |
| Guideline Violation | Incumple alguna norma del directorio, no necesariamente de seguridad | No instalar mientras siga cerrado. Si está instalado, no recibe actualizaciones, así que conviene sustituirlo |
| Licensing/Trademark Violation | Problema de licencia o de uso de marcas | Igual que el anterior |
| Author Request | El autor pidió cerrarlo | Está abandonado de forma voluntaria. Sustituir |
| Merged Into Core | Su función ya forma parte de WordPress | No hace falta. Retirarlo si WordPress ya lo cubre |

Si el cierre es reciente y todavía no aparece el motivo, trátalo como un posible problema de seguridad hasta saber más. Si el cierre es temporal y está pendiente de revisión, no instales el plugin hasta que se resuelva.

Un plugin cerrado no recibe actualizaciones desde el directorio, sea cual sea el motivo. Los detalles del cierre solo se comunican al autor y al equipo de seguridad de WordPress.org, así que no esperes encontrar la explicación en la ficha.

### No probado con las tres últimas versiones mayores

El aviso amarillo dice, en inglés:

> This plugin hasn't been tested with the latest 3 major releases of WordPress.

Aparece cuando el valor «Tested up to» del plugin se ha quedado atrás. Para quitarlo, el autor solo tiene que actualizar ese valor en el readme, sin publicar código nuevo. Por eso:

- Con el aviso, el plugin puede estar abandonado o puede que el autor se haya olvidado. Mira la fecha de la última actualización y el soporte para distinguirlo.
- Sin el aviso, no hay garantía de que alguien mantenga el código. Solo indica que el readme está al día.

## Datos de la ficha

- **Última actualización**: no hay un plazo fijo que convierta un plugin en abandonado. Lo que preocupa es la suma de mucho tiempo sin versiones, el aviso de las tres versiones mayores y un soporte sin respuesta. Un plugin pequeño que hace una sola cosa puede cambiar poco y seguir bien.
- **Instalaciones activas**: un plugin muy usado recibe más atención, tanto de quien busca fallos para corregirlos como de quien los busca para atacar. Pocas instalaciones no es malo en sí, pero significa que menos gente lo ha mirado.
- **Versión mínima de WordPress y de PHP**: unos requisitos antiguos no son un problema por sí solos. Sí lo es que el plugin no funcione con la versión de PHP del usuario.

## Mantenimiento

### Registro de cambios

Buenas señales:

- Las correcciones de seguridad aparecen como tales (por ejemplo, con la palabra «Security» o «Seguridad»).
- Se menciona a quien informó del fallo o el identificador CVE.
- Cada versión explica qué cambia.

Señales de opacidad:

- Todas las versiones dicen lo mismo, del tipo «correcciones menores» o «mejoras».
- Aparece una versión con un salto grande y sin explicación.

### Frecuencia de versiones

Es una señal añadida, nunca el criterio principal. Un desarrollador cuidadoso puede publicar a menudo y que cada versión pase horas de revisión antes de salir, pero ese proceso no se ve desde fuera. Lo que sí se ve son sus huellas, como las notas detalladas, las correcciones de seguridad identificadas y las correcciones rápidas cuando hay un fallo. Muchas versiones seguidas con notas vagas pesan menos que pocas versiones bien documentadas, y una cadena de versiones que arreglan la anterior es una señal de prisa.

### Soporte

La ficha muestra una línea del tipo «Issues resolved in last two months: 3 out of 5». Interprétala con el contexto:

- Pocas consultas resueltas sobre muchas abiertas, sin respuesta del autor, es mala señal.
- Ninguna consulta en dos meses no indica nada por sí sola.
- Que el autor conteste aunque no resuelva todo es mejor que el silencio.

### Canal para avisar de vulnerabilidades

Que el plugin o su autor digan dónde informar de un fallo de seguridad es una buena señal de madurez. Puede estar en la descripción del plugin, en un archivo `security.txt` en la web del autor o en su participación en un programa de divulgación (Patchstack, Wordfence o HackerOne, por ejemplo). Su ausencia no descalifica, pero suma en el lado de las precauciones.

## Historial de vulnerabilidades

Lo que hay que mirar en las bases de datos (Wordfence Intelligence, Patchstack, WPScan):

1. **Sin corregir en la versión actual**: es lo más grave. Patchstack lo indica cuando no hay corrección oficial.
2. **Explotación conocida**: si consta que el fallo se ha aprovechado en ataques reales.
3. **Tiempo de corrección**: compara la fecha de publicación del fallo con la de la versión que lo corrigió. Lo mejor es que la corrección salga antes de que se publique el fallo, porque indica que el autor colabora con quien lo encontró y que los usuarios tuvieron la versión corregida antes de que el fallo fuera público. Días después de la publicación es aceptable. Meses, no.
4. **Gravedad y acceso necesario**: un fallo que solo puede aprovechar un administrador pesa mucho menos que uno que se aprovecha sin iniciar sesión.
5. **Repetición**: si el mismo tipo de fallo aparece una y otra vez, el problema es de fondo.

Un plugin popular con varios fallos corregidos deprisa puede ser más de fiar que uno pequeño sin historial que nadie ha revisado. Que no consten vulnerabilidades solo significa que no se han publicado.

## Cambios de dueño

Indicios:

- Autor o colaboradores distintos de los que había.
- Otra empresa en la ficha o en la web del plugin.
- Cambio brusco de nombre, de estilo del registro de cambios o de modelo de negocio.
- Publicidad, avisos insistentes o funciones de pago que aparecen de golpe.
- Servicios externos nuevos que antes no estaban.

Un cambio de dueño no es malo en sí. Muchos plugins mejoran al pasar a un equipo con más medios. Pero es el momento en el que más conviene vigilar, porque el nuevo dueño decide qué llega en las actualizaciones a todas las webs que tienen el plugin instalado.

## Servicios externos

Los plugins del directorio tienen que explicar en su descripción qué servicios de terceros usan, cuándo y para qué. Comprueba:

- A qué servicios se conecta y si es imprescindible para que funcione.
- Si envía datos de visitantes o clientes, y cuáles.
- Si necesita una clave de API o una cuenta en otro servicio.

Un plugin que se conecta a servicios externos sin decirlo en su descripción es una mala señal.

## Plugins de pago

Si el plugin no está en el directorio, busca la información en la web oficial del autor:

- Registro de cambios público y detallado.
- Página de avisos de seguridad o historial de correcciones.
- Cómo se reciben las actualizaciones (licencia, sistema propio del autor).
- Si el autor publica los fallos con identificador CVE o colabora con algún programa de divulgación.

Un plugin de pago con un registro de cambios opaco o sin forma clara de recibir actualizaciones va como mínimo a «instalar con precauciones».

## Criterios del veredicto

### No instalar (o retirar si ya está instalado)

Basta con que se cumpla uno:

- Origen pirata, «nulled» o desconocido.
- Cerrado en el directorio por un problema de seguridad, cerrado sin motivo visible todavía, o cerrado temporalmente pendiente de revisión.
- Vulnerabilidad publicada y sin corregir en la versión actual.
- Abandono claro (mucho tiempo sin versiones, aviso de las tres versiones mayores y soporte sin respuesta) en un plugin que ofrece funciones públicas, como formularios, subida de archivos, registro de usuarios o pagos.
- Su función ya la cubre WordPress u otro plugin instalado.

### Instalar con precauciones

Cuando no hay motivos para descartarlo, pero sí alguno de estos:

- Mantenimiento con huecos: versiones muy espaciadas, soporte irregular o sin canal para avisar de vulnerabilidades.
- Historial con correcciones lentas o con el mismo tipo de fallo repetido, aunque esté corregido.
- Cambio de dueño reciente.
- Plugin de pago con registro de cambios opaco.
- Conexión a servicios externos con datos personales o claves de API.
- Una sola persona mantiene un plugin con una función delicada (pagos, accesos, seguridad).

Precauciones que puedes proponer, según el caso:

- Probarlo primero en una copia de la web.
- Activar sus actualizaciones automáticas o vigilar los avisos de vulnerabilidades que le afecten.
- Tener una copia de seguridad reciente antes de instalarlo.
- Volver a revisarlo en unos meses.
- Buscar una alternativa mejor mantenida si la función es delicada.

### Instalar

Cuando se cumple todo lo siguiente:

- Origen oficial.
- Sin avisos en el directorio.
- Mantenimiento activo con notas que explican los cambios.
- Correcciones rápidas cuando ha habido fallos.
- Soporte que responde.

Incluso con este veredicto, recuerda que probarlo antes en una copia y tener copia de seguridad sigue siendo lo recomendable.
