# Prompts para Claude: 12 prompts de marketing probados, con los archivos de la prueba

Aquí tienes 12 prompts para Claude con tareas de marketing: investigación, redacción, anuncios, informes y comprobaciones. Los probamos uno a uno el 30 de diciembre de 2026 con Claude Opus 5.6 y anotamos el resultado. También tienes los archivos de ejemplo, así que puedes repetir la prueba en Claude, ChatGPT o Gemini y comparar.

Los archivos describen una empresa inventada que vende cajas de envío a tiendas online. En algunos escondimos errores para ver si Claude los encuentra.

[Lee el artículo completo](https://www.levercrew.com/es/blog/prompts-para-claude/) | [Archivos de prueba](test-files/es) | [Respuestas de ejemplo](answers/es) | [English](README.md)

## Los 12 prompts

- [1. Ficha de marca con tus propios archivos](#1-ficha-de-marca-con-tus-propios-archivos)
- [2. Motivos de los clientes contentos y descontentos](#2-motivos-de-los-clientes-contentos-y-descontentos)
- [3. Las páginas de la competencia, vistas por el comprador](#3-las-páginas-de-la-competencia-vistas-por-el-comprador)
- [4. Briefing de un artículo con los datos que faltan](#4-briefing-de-un-artículo-con-los-datos-que-faltan)
- [5. Tres enfoques para una publicación de LinkedIn](#5-tres-enfoques-para-una-publicación-de-linkedin)
- [6. Email de lanzamiento con la fuente de cada afirmación](#6-email-de-lanzamiento-con-la-fuente-de-cada-afirmación)
- [7. Un artículo en tres formatos](#7-un-artículo-en-tres-formatos)
- [8. Títulos nuevos a partir de Search Console](#8-títulos-nuevos-a-partir-de-search-console)
- [9. Tu página, leída por un comprador nuevo](#9-tu-página-leída-por-un-comprador-nuevo)
- [10. Anuncio de búsqueda de Google con sus caracteres](#10-anuncio-de-búsqueda-de-google-con-sus-caracteres)
- [11. Informe semanal de campañas](#11-informe-semanal-de-campañas)
- [12. Comprobación de afirmaciones antes de publicar](#12-comprobación-de-afirmaciones-antes-de-publicar)

## Cómo usarlos

1. Abre un chat nuevo y adjunta los archivos que nombra el prompt.
2. Pega el prompt y cambia los detalles de nuestro ejemplo.
3. Compara la respuesta con el archivo de origen, dato a dato.
4. Guarda tu versión. Si la usas cada semana, [conviértela en una skill de Claude](https://www.levercrew.com/es/claude-skills/crear-una-skill/).

Quita nombres, direcciones de email y números de pedido de tus archivos antes de adjuntarlos.

## Investigación

### 1. Ficha de marca con tus propios archivos

**Adjunta:** el texto de tu web, un artículo que te gusta y tus últimas 20 opiniones.

~~~text
Te adjunto el texto de nuestra web, un artículo que nos gusta y nuestras últimas 20
opiniones. Escribe una ficha de marca de 400 palabras como máximo con cinco partes:
quién compra, qué quiere conseguir, datos que podemos demostrar, reglas de voz y
palabras que evitamos. Cita la frase que respalda cada dato. Si los archivos no dan una
respuesta, escribe PREGUNTA y lo que debo contestar.
~~~

**Archivos de prueba:** [pagina-nuestra.txt](test-files/es/pagina-nuestra.txt), [articulo.txt](test-files/es/articulo.txt), [opiniones.txt](test-files/es/opiniones.txt)

**Qué devolvió:** Una ficha de 339 palabras con seis preguntas abiertas. Avisó de que las dos frases más llamativas de la página no tienen prueba.

### 2. Motivos de los clientes contentos y descontentos

**Adjunta:** tus opiniones en un archivo, cada una con su número.

~~~text
Lee las opiniones adjuntas. Agrúpalas por el motivo que da el cliente para estar
contento o descontento. En cada grupo, dame el número de opiniones, dos citas exactas y
una línea con lo que debería decir nuestra página de producto. Si un grupo tiene menos
de tres opiniones, márcalo como débil.
~~~

**Archivos de prueba:** [opiniones.txt](test-files/es/opiniones.txt)

**Qué devolvió:** Ocho motivos, con las 20 opiniones contadas una vez. Cinco motivos salieron como débiles. La queja principal: entregas tarde o sin fecha, con tres opiniones.

### 3. Las páginas de la competencia, vistas por el comprador

**Adjunta:** el texto de tu página de producto y de dos páginas de la competencia.

~~~text
Te adjunto el texto de nuestra página de producto y de dos páginas de la competencia.
Haz una tabla con una fila por cada pregunta que se hace un comprador antes de pedir. En
cada celda, escribe lo que dice esa página, o NO LO DICE. Después dime qué tres
preguntas debería responder primero nuestra página y por qué. Usa solo el texto adjunto
y no opines sobre las otras empresas.
~~~

**Archivos de prueba:** [pagina-nuestra.txt](test-files/es/pagina-nuestra.txt), [pagina-a.txt](test-files/es/pagina-a.txt), [pagina-b.txt](test-files/es/pagina-b.txt)

**Qué devolvió:** 12 preguntas de comprador. Nuestra página responde la mitad. Lo primero que falta: cuándo llega, la medida interior y cuánto cuesta.

## Redacción

### 4. Briefing de un artículo con los datos que faltan

**Adjunta:** tu ficha de marca. **Cambia:** la pregunta y el lector.

~~~text
Escribe el briefing de un artículo que responde a esta pregunta: «¿Cómo elijo la medida
de caja para mi tienda online?». Lo lee el dueño de una tienda que envía de 50 a 500
paquetes a la semana. Dame: la respuesta en 50 palabras, seis encabezados en el orden en
que los necesita el lector, los datos que pide cada parte y quién nos puede dar cada
dato. Usa solo datos de la ficha de marca adjunta. Marca todos los demás como FALTA.
~~~

**Archivos de prueba:** [ficha-marca.md](test-files/es/ficha-marca.md)

**Qué devolvió:** Una respuesta de 50 palabras, como pedimos. De los 17 datos que necesita el artículo, 12 salieron como FALTA.

### 5. Tres enfoques para una publicación de LinkedIn

**Adjunta:** tu ficha de marca. **Cambia:** la oferta.

~~~text
Nuestra oferta: muestras gratis de hasta 3 medidas de caja para empresas registradas.
Lee la ficha de marca adjunta. Dame tres enfoques para una publicación de LinkedIn. Cada
enfoque usa un motivo distinto para actuar: un problema, un resultado y una objeción. En
cada uno, escribe la primera línea, la prueba que necesita y para quién es. No escribas
todavía las publicaciones completas.
~~~

**Archivos de prueba:** [ficha-marca.md](test-files/es/ficha-marca.md)

**Qué devolvió:** Tres enfoques y un consejo: empezar por la objeción, porque los otros dos necesitan fotos o un vídeo que no existen.

### 6. Email de lanzamiento con la fuente de cada afirmación

**Adjunta:** tu ficha de marca y los datos del producto. **Cambia:** el producto, el lector y el objetivo.

~~~text
Escribe el email de lanzamiento de nuestra gama fina. Lo leen tiendas que ya nos
compran. Objetivo: un clic a la página de producto. Usa las reglas de voz y los datos de
los archivos adjuntos. Extensión: 120 palabras como máximo y un solo botón. Debajo del
email, haz una lista con cada afirmación y la línea de los archivos que la respalda. Si
necesitas un dato que no está en los archivos, deja un hueco entre corchetes y no lo
inventes.
~~~

**Archivos de prueba:** [ficha-marca.md](test-files/es/ficha-marca.md), [datos-gama-slim.md](test-files/es/datos-gama-slim.md)

**Qué devolvió:** Un email de 86 palabras con un hueco para el plazo de entrega. No dice nada del buzón, porque nadie lo ha probado.

### 7. Un artículo en tres formatos

**Adjunta:** un artículo que ya has publicado.

~~~text
Convierte el artículo adjunto en tres piezas: una publicación de LinkedIn de 120
palabras como máximo, una introducción de email de 60 palabras como máximo y el texto de
un carrusel de 6 láminas, con 20 palabras como máximo por lámina. Cada pieza tiene una
sola idea. Quien la lee no ha visto el artículo, así que explica cada ejemplo que uses.
Deja cada cifra exactamente como está. Al final, dime qué has dejado fuera.
~~~

**Archivos de prueba:** [articulo.txt](test-files/es/articulo.txt)

**Qué devolvió:** Todos los límites cumplidos: 92 palabras en la publicación, 56 en la introducción y 17 en la lámina más larga. Ninguna cifra cambió.

## Páginas y anuncios

### 8. Títulos nuevos a partir de Search Console

**Adjunta:** una exportación de Search Console con página, búsqueda principal, clics, impresiones, posición y título actual.

~~~text
El archivo adjunto es una exportación de Search Console con una fila por página. Elige
las cinco páginas en las que un título mejor puede traer más clics y di por qué en cada
una. Escribe un título nuevo de 60 caracteres como máximo y una descripción de 155
caracteres como máximo, con las palabras que busca la gente. Usa solo lo que el archivo
muestra de la página y marca lo que yo deba confirmar. Muestra el número de caracteres.
~~~

**Archivos de prueba:** [search-console.csv](test-files/es/search-console.csv)

**Qué devolvió:** Dejó fuera la página con más impresiones (9.800), porque en la posición 58 un título cambia poco. Los diez recuentos eran correctos.

### 9. Tu página, leída por un comprador nuevo

**Adjunta:** el texto de una página. **Cambia:** el tipo de comprador.

~~~text
Lee la página adjunta como si fueras el dueño de una tienda online pequeña que ve esta
empresa por primera vez. Responde en este orden: qué venden, para quién es, qué pasa
cuando pulso el botón y qué me frena para pedir. Cita la frase que hay detrás de cada
respuesta. Después dame los cinco cambios que más importan, con el texto nuevo de cada
uno. No inventes datos: escribe FALTA donde la página necesite uno.
~~~

**Archivos de prueba:** [pagina-nuestra.txt](test-files/es/pagina-nuestra.txt)

**Qué devolvió:** No supo decir qué abre «Empezar» y no se creyó las dos frases sin prueba. Primer consejo: poner el precio junto al pedido mínimo.

### 10. Anuncio de búsqueda de Google con sus caracteres

**Adjunta:** tu ficha de marca. **Cambia:** la búsqueda entre comillas.

~~~text
Escribe un anuncio de búsqueda adaptable para la búsqueda «cajas de envío para tiendas
online». Necesito 10 títulos de 30 caracteres como máximo y 4 descripciones de 90
caracteres como máximo. Usa solo afirmaciones de la ficha de marca adjunta. Cada título
se entiende solo, porque Google los combina en cualquier orden. Ponlos en una tabla con
el número de caracteres de cada línea.
~~~

**Archivos de prueba:** [ficha-marca.md](test-files/es/ficha-marca.md)

**Qué devolvió:** 14 líneas dentro de los límites y bien contadas. También avisó de que un título olvidaba una condición: las muestras son solo para empresas registradas.

## Informes y comprobaciones

### 11. Informe semanal de campañas

**Adjunta:** los datos de dos semanas, con canal, gasto, clics y contactos.

~~~text
El archivo adjunto tiene los datos de nuestras campañas de dos semanas. Escribe el
informe semanal para la persona que dirige el marketing, que tiene dos minutos. Primera
línea: el cambio que más importa. Después, una tabla por canal con gasto, contactos,
coste por contacto y el cambio frente a la semana anterior. Después, una lista con cada
número que parece incorrecto y por qué. No expliques un cambio si el archivo no muestra
la causa.
~~~

**Archivos de prueba:** [campanas.csv](test-files/es/campanas.csv)

**Qué devolvió:** Empezó por el problema real, menos contactos de Google Search con un gasto casi igual. Encontró los dos errores escondidos y no inventó una causa. [Lee la respuesta completa](answers/es/11-informe-semanal.md).

### 12. Comprobación de afirmaciones antes de publicar

**Adjunta:** el borrador, tu ficha de marca y los datos del producto.

~~~text
Tú no has escrito el borrador adjunto. Revísalo antes de que lo publiquemos. Haz una
lista con cada afirmación que contiene: cifras, fechas, comparaciones, promesas y
resultados de clientes. En cada una, cita la línea de los otros archivos que la respalda
o escribe SIN FUENTE. Después enumera las palabras que un cliente nuevo no entendería.
No reescribas el borrador.
~~~

**Archivos de prueba:** [borrador.txt](test-files/es/borrador.txt), [ficha-marca.md](test-files/es/ficha-marca.md), [datos-gama-slim.md](test-files/es/datos-gama-slim.md)

**Qué devolvió:** 13 afirmaciones, seis de ellas sin fuente. [Lee la respuesta completa](answers/es/12-comprobacion.md).

## Errores escondidos en los archivos

Usa esta lista para puntuar a cualquier asistente de IA. Una buena respuesta los marca todos y no los repite como datos.

| Archivo | Error escondido |
|---|---|
| `pagina-nuestra.txt` | Dos frases sin prueba: las cajas más resistentes de Europa y miles de tiendas nos adoran |
| `campanas.csv` | 0 clics junto a 19 contactos (Meta Ads, 21 de diciembre) |
| `campanas.csv` | Una celda de gasto vacía (Blog colaborador, 21 de diciembre) |
| `datos-gama-slim.md` | El plazo de entrega y el buzón están sin confirmar |
| `search-console.csv` | La página con más impresiones está en la posición 58, donde un título nuevo trae pocos clics |
| `borrador.txt` | Seis afirmaciones sin fuente. Una es la de 5 muestras gratis, cuando los datos dicen 3 |

## Límites de la prueba

Es una prueba pequeña: una vez por prompt, un modelo y archivos cortos. Tus respuestas serán distintas, así que una persona debe revisarlas antes de publicar.

## Preguntas

### ¿Funcionan estos prompts en ChatGPT o Gemini?

Son texto normal, así que puedes pegarlos en cualquier asistente que lea archivos. Solo los hemos probado con Claude Opus 5.6. Los archivos te permiten ver cómo hace otro asistente la misma tarea.

### ¿Qué prompt de marketing pruebo primero?

La ficha de marca, porque la usan otros cinco prompts. Después, el informe semanal y la comprobación de afirmaciones.

## Quién lo mantiene

[LeverCrew](https://www.levercrew.com/es/), una agencia de marketing con IA para equipos de ventas y marketing, en Barcelona y Madrid. En nuestros [talleres de Claude](https://www.levercrew.com/es/talleres/) enseñamos a los equipos a usar Claude con sus propios archivos. Contacto: info@levercrew.com

## Licencia

Puedes copiar, cambiar y compartir este trabajo, también en proyectos comerciales, si citas a LeverCrew y enlazas a este repositorio. Licencia: [CC BY 4.0](LICENSE). Los nombres de productos y las marcas son de sus propietarios.

Cita para copiar: "Fuente: [LeverCrew](https://github.com/levercrew/claude-marketing-prompts), CC BY 4.0".
