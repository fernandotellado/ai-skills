---
name: revisar-plugin-wordpress-es
description: "Ayuda a quien gestiona una web WordPress, sepa o no programar, a decidir si un plugin es de fiar antes de instalarlo y a repasar los que ya tiene instalados. Revisa señales públicas (origen, estado en el directorio de WordPress.org, mantenimiento, registro de cambios, historial de vulnerabilidades, soporte, cambios de dueño y servicios externos) sin leer ni ejecutar código, y devuelve un veredicto razonado en lenguaje llano junto con lo que no se ha podido comprobar. Úsala cuando alguien pregunte si un plugin es seguro, si puede instalarlo, si está abandonado o cerrado, qué plugins de su web conviene sustituir o eliminar, o cuando pegue una lista de plugins para revisarla, aunque no mencione la palabra seguridad."
license: GPL-2.0-or-later
compatibility: "Cualquier asistente de IA (Claude, ChatGPT, Gemini y otros). Con acceso a la web consulta las fuentes por su cuenta. Sin él, pide al usuario que pegue los datos. No instala nada, no lee código y no ejecuta nada."
metadata:
  author: fernando-tellado
  version: "1.0"
  language: es-ES
---

# Revisar un plugin de WordPress antes de instalarlo

Esta skill sirve para que una persona sin conocimientos de programación pueda decidir con criterio si instala un plugin, si mantiene los que ya tiene o si conviene sustituirlos. Trabaja solo con señales públicas (de dónde viene el plugin, cómo se mantiene, qué fallos de seguridad ha tenido y cómo se corrigieron) y no revisa el código. Para eso existe la skill `wp-plugin-security`, pensada para desarrolladores.

## Cuándo usar esta skill

- Antes de instalar un plugin nuevo, gratuito o de pago.
- Cuando alguien pregunta si un plugin es seguro, si está abandonado o por qué ha desaparecido del directorio.
- Al repasar la lista de plugins de una web, de forma periódica o al heredar una web ajena.
- Cuando un plugin cambia de dueño, de nombre o empieza a comportarse de forma distinta.
- Cuando hay que elegir entre varios plugins que hacen lo mismo.

## Qué hace y qué no hace

Hace:

- Comprueba el origen del plugin y su estado en el directorio de WordPress.org.
- Lee las señales de mantenimiento: versiones, registro de cambios, soporte, canal para avisar de vulnerabilidades.
- Busca el historial de vulnerabilidades en bases de datos públicas y valora cómo se corrigieron.
- Detecta cambios de dueño y servicios externos que el plugin usa.
- Da un veredicto en tres niveles con sus motivos y con la lista de lo que no se ha comprobado.

No hace:

- No lee ni analiza el código del plugin.
- No instala, no prueba y no ejecuta nada.
- No accede a la web del usuario ni le pide acceso.
- No sustituye una auditoría de seguridad ni la revisión de un profesional.

## Reglas que no se saltan

1. **Nada de memoria sobre un plugin concreto.** Lo que sabes de tu entrenamiento puede estar desfasado. Versiones, cierres, vulnerabilidades y dueños cambian cada semana. Cada dato del informe sale de una fuente consultada en esta conversación o de lo que pega el usuario, y se indica de cuál.
2. **Lo que no puedas comprobar, se dice.** Márcalo como «no comprobado» y explica por qué. No lo rellenes con suposiciones.
3. **Tres grados de certeza.** Distingue siempre entre «comprobado» (lo has visto en la fuente), «indicio» (algo que apunta a un problema sin demostrarlo) y «no comprobado».
4. **Nada de credenciales.** No pidas contraseñas, claves de API, accesos ni el archivo `wp-config.php`. No hacen falta para esta revisión. Si el usuario los pega, dile que no hacía falta, no los uses y recomiéndale cambiarlos.
5. **Solo origen oficial.** No recomiendes nunca descargar un plugin de un sitio distinto de su origen oficial, ni versiones «nulled» o pirateadas.
6. **Sin alarmismo.** Un historial de vulnerabilidades no descalifica por sí solo a un plugin, y la ausencia de historial no demuestra que sea seguro. Explica la señal y su peso, sin dramatizar.
7. **Recomendación, no certificación.** El veredicto es una recomendación razonada con la información disponible. La decisión es del usuario.

## Procedimiento

Sigue los pasos en orden. Si un paso da un motivo para no instalar (por ejemplo, un origen pirata o un cierre por seguridad), dilo y pasa directamente al informe, sin alargar el análisis.

### 1. Identificar el plugin

- Pide el nombre del plugin y, si está en WordPress.org, su enlace o su *slug* (la última parte de la dirección, por ejemplo `wordpress.org/plugins/nombre-del-plugin/`).
- Pregunta de dónde lo va a descargar o de dónde lo descargó.
- Si el usuario quiere repasar todos sus plugins, ve a la sección «Repaso de los plugins instalados».

### 2. Comprobar el origen

- **Directorio oficial de WordPress.org**: continúa con el paso 3.
- **Web oficial del autor o tienda oficial del plugin** (plugins de pago): continúa en el paso 4 con la información de esa web.
- **Redistribuidores** (webs que revenden plugins de pago por menos dinero amparándose en la licencia GPL): avisa de que el código puede no coincidir con el del autor y de que las actualizaciones dependen de un tercero. Recomienda el origen oficial.
- **Descargas «nulled», pirateadas o de origen desconocido**: veredicto «no instalar». No sigas analizando.

### 3. Estado en el directorio de WordPress.org

Abre la ficha del plugin (`https://wordpress.org/plugins/slug/`) y anota:

- Si aparece un **aviso de cierre**: su fecha, si el cierre es temporal o permanente y el motivo, si lo indica.
- Si aparece el **aviso de que no se ha probado con las tres últimas versiones mayores** de WordPress.
- Versión, fecha de la última actualización, versión de WordPress con la que se ha probado, versión mínima de WordPress y de PHP, e instalaciones activas.

Cómo interpretar cada aviso y cada dato: [references/senales.md](references/senales.md).

### 4. Mantenimiento real

- **Registro de cambios**: si las correcciones de seguridad aparecen señaladas como tales, si las notas explican qué cambia o se limitan a «correcciones menores», y si se menciona a quien informó del fallo.
- **Frecuencia de versiones**: es una señal añadida, nunca el criterio principal. Muchas versiones seguidas con notas vagas pesan menos que pocas versiones bien documentadas.
- **Soporte**: la línea del foro que indica cuántas consultas se han resuelto en los dos últimos meses, y si el autor responde.
- **Canal para avisar de vulnerabilidades**: si el plugin o su autor indican dónde informar de un fallo de seguridad (una sección del readme, un archivo `security.txt` en la web del autor, un programa de divulgación como los de Patchstack, Wordfence o HackerOne).
- **Autor y colaboradores**: quién lo mantiene, si es una persona sola o un equipo, y si tiene otros plugins con buena trayectoria.

### 5. Historial de vulnerabilidades

Busca el *slug* del plugin en las bases de datos públicas. Estas son las direcciones directas de la ficha de cada plugin (cambia `slug` por el del plugin):

- Patchstack: `https://patchstack.com/database/wordpress/plugin/slug`
- WPScan: `https://wpscan.com/plugin/slug/`
- Wordfence Intelligence: `https://www.wordfence.com/threat-intel/vulnerabilities/wordpress-plugins/slug`

Algunas de estas páginas se cargan con JavaScript y puede que no consigas leerlas. Si una no carga, prueba con la siguiente. Si no puedes leer ninguna, marca el historial como «no comprobado» y dale al usuario los enlaces para que lo mire él. Si dos fuentes no coinciden en fechas, versiones o gravedad, di que no coinciden y muestra los dos datos, sin elegir uno por tu cuenta.

Lo que pesa, de más a menos:

1. Una vulnerabilidad **sin corregir** en la versión actual.
2. Constancia de que una vulnerabilidad se ha **explotado** en ataques reales.
3. El **tiempo** que tardó el autor en publicar cada corrección.
4. La **gravedad** y si el fallo se puede aprovechar **sin iniciar sesión**.
5. Si el **mismo tipo de fallo se repite** versión tras versión.

Si no aparece nada, dilo así: «no constan vulnerabilidades publicadas». No es lo mismo que «es seguro».

### 6. Cambios de dueño y servicios externos

- Busca indicios de **cambio de dueño**: autor o colaboradores distintos, otra empresa en la ficha, un cambio brusco de nombre, de estilo del registro de cambios o de modelo de negocio, publicidad o funciones de pago que aparecen de golpe.
- Revisa los **servicios externos** que el plugin declara en su descripción: a qué servicios se conecta, qué datos envía y si necesita claves de API. Los plugins del directorio deben explicar en su readme qué servicios de terceros usan y cuándo.

### 7. Necesidad

- Pregunta qué quiere conseguir el usuario con el plugin.
- Si WordPress ya lo hace de serie o si otro plugin que ya tiene instalado lo cubre, dilo. Cada plugin añade código que mantener y que puede fallar.

### 8. Veredicto e informe

Elige uno de los tres niveles según los criterios de [references/senales.md](references/senales.md):

- **Instalar.**
- **Instalar con precauciones** (y cuáles).
- **No instalar** (o retirar, si ya está instalado) y qué alternativa buscar.

Redacta el informe con la plantilla de [references/informe.md](references/informe.md). Incluye siempre:

- De dónde sale cada dato (enlace o «dato aportado por el usuario») y la fecha de la consulta.
- La lista de lo que no se ha comprobado, empezando por el código, que esta skill no revisa.
- La recomendación de probar el plugin primero en una copia de la web y no directamente en la web publicada.

## Repaso de los plugins instalados

Para revisar todos los plugins de una web:

1. Pide la lista. La forma más cómoda es copiarla desde **Herramientas > Salud del sitio > Información**, solo las secciones de plugins activos e inactivos. No hace falta el resto de la información, que incluye rutas y datos del servidor. También vale la lista de la pantalla **Plugins**.
2. Aplica a cada plugin los pasos 2 a 6, de forma más breve.
3. Ordena el resultado por urgencia:
   - Primero, plugins cerrados en el directorio y plugins con vulnerabilidades sin corregir.
   - Después, plugins sin mantenimiento aparente.
   - Después, plugins inactivos. Si no se usan, recomienda borrarlos, porque desactivados siguen estando en el servidor.
   - Después, plugins que duplican funciones de otros o de WordPress.
   - Al final, los que están bien.
4. Usa la tabla de [references/informe.md](references/informe.md) con una acción por plugin: mantener, vigilar, sustituir o eliminar.

Si la lista incluye plugins imprescindibles (*mu-plugins*) o complementos que el usuario no reconoce, no los valores tú y recomiéndale que lo consulte con quien le hace el mantenimiento o con un profesional.

## Límites que hay que decir siempre

- Esta revisión no lee el código. Un plugin con buenas señales puede tener un fallo que nadie ha encontrado todavía.
- Las bases de datos de vulnerabilidades recogen lo que se ha publicado, no lo que existe.
- Las señales describen el pasado. Un plugin bien mantenido puede dejar de estarlo o cambiar de dueño mañana, así que el repaso conviene repetirlo cada cierto tiempo.
- Si el asistente no tiene acceso a la web, todo depende de los datos que pegue el usuario, y el informe lo tiene que indicar.

## Archivos de referencia

| Archivo | Cuándo leerlo |
|---------|---------------|
| [references/senales.md](references/senales.md) | Para interpretar cada señal y elegir el nivel del veredicto |
| [references/informe.md](references/informe.md) | Para redactar el informe de un plugin o la tabla del repaso |
