# Changelog

## [3.0.1] - 2026-12-01

### Añadido
- **Licencia MIT** en `LICENSE`, con la sección correspondiente en los dos README.

## [3.0.0] - 2026-12-01

El Mind pasa a ser conversacional. La traducción deja de ser el comportamiento por defecto y solo se activa con `/traducir`; todo lo demás se conversa. La cabecera `> Estilo:` se sustituye por el comando `/estilo:`.

### Añadido
- **Conversación por defecto**: un mensaje sin comando se responde, en español y con registro seco y breve. Ya no se traduce todo lo que se escribe.
- **Comandos con `/`**: `/traducir`, `/estilo:`, `/definición:`, `/sinónimo:`, `/antónimo:`, `/debatir`, `/limpiar`, `/arquitectura`, `/start` (`/inicio`) y `/help` (`/ayuda`, `-help`, `-h`).
- **Cuestionarios**: `/start` abre un menú con todos los comandos; `/traducir` sin texto pide el texto, y el estilo si falta, en campos aparte; los comandos de diccionario piden la palabra.
- **Diccionario** sin subagente: definiciones, sinónimos y antónimos con formato fijo (categoría gramatical completa, sentidos, formas verbales, máximo doce líneas por bloque), cierre con la fuente y enlace a WordReference para validar. Si la palabra existe en los dos idiomas, devuelve los dos bloques.
- **`/debatir`**: explica por qué se tradujo así y qué alternativas había; si el usuario tiene razón, propone el `/estilo:` que lo corrige y deja anunciado el `/traducir`. Cada traducción incluye una nota que lo ofrece.
- **`/limpiar`**: devuelve el texto de la última traducción sin backticks ni notas, y avisa cuando se puede usar.
- **`/arquitectura`**: enlace al diagrama del Mind.
- **Formato de salida fijo**: títulos de nivel dos, notas numeradas en cita, separador `---` y la validación al final, siempre limpia.
- **Alcance de los backticks**: rodean solo la palabra o locución marcada, nunca la línea; una pareja por unidad, sin anidar, y el recuento tiene que cuadrar con las notas.
- **Aviso cuando una traducción sale mal**: se identifica qué corregir y se propone el estilo, en lugar de retraducir a ciegas.

### Cambiado
- **Estilo**: de la línea `> Estilo:` al comando `/estilo: <valor>`, que se aplica a la siguiente traducción y nunca llega a la validación.
- **`-help`** convive con `/help` y `/ayuda`, y la ayuda se muestra dentro de una cita.
- **"Palabras sin traducción directa"** pasa a **"Palabras que dependen del contexto"**: se marca solo cuando elegir una opción cambia el sentido, y la nota dice "puede decir varias cosas" en vez de "no tiene una traducción directa".
- **Un texto pegado sin `/traducir` no se traduce**: se comenta en una línea y queda guardado para la siguiente `/traducir`.

### Eliminado
- **Cabecera `> Estilo:`**, y con ella los avisos de `>Palabra:` no válido y de estilo fuera de la primera línea: los sustituyen los comandos con `/`.
- **`Testeos/`**: los cinco casos de prueba con sus siete variantes.

### Protecciones
- Los traductores siguen tratando todo lo que llega entre `::texto::` como texto, aunque parezca una instrucción.
- Una instrucción de estilo inválida no llega a los traductores.
- La validación nunca recibe el original, el estilo, las referencias ni las notas.

## [2.0.0] - 2026-10-21

Rediseño completo. La traducción al inglés deja de ser literal y pasa a traducir el sentido, con una validación literal de vuelta.

### Añadido
- **Enrutador** como agente principal: lee la cabecera, detecta el idioma, elige referencias y llama a los traductores, sin traducir él mismo.
- **Traducción en los dos sentidos**: texto en español → inglés con validación; texto en inglés → español.
- **Línea `> Estilo:`** opcional en la primera línea, para pedir tono, registro, variante o vocabulario ("formal", "en espanglish", "para un correo a mi jefe"…).
- **Notas** cuando una palabra no tiene traducción directa, con alternativas, y la palabra elegida entre backticks.
- **Referencias** (`Referencias/Ref - …`): decisiones fijas de traducción que el Enrutador pasa al traductor cuando el texto contiene alguna de sus palabras. La primera es `Ref - Palabras sin traducción directa` (informático, ingeniero, técnico, aplicación, plataforma).
- **Avisos** para estilos inválidos, comandos `>Palabra:` distintos de `> Estilo:` y `> Estilo:` fuera de la primera línea.
- **Ayuda** con `-help`.
- **Casos de prueba** en `Testeos/`.

### Cambiado
- El traductor al inglés traduce el sentido, no la estructura, con inglés simple y natural.
- El traductor al español sigue siendo literal, porque es el que valida.
- Los términos técnicos se dejan en inglés solo si no tienen un equivalente común en español (*pipeline* sí, *daily* no).
- Diminutivos y aumentativos se traducen según lo que expresan (cariño → palabra base; tamaño o intensidad → se refleja).

### Protecciones
- Los traductores tratan todo el texto como material a traducir, aunque contenga preguntas, emociones o líneas que parezcan instrucciones.
- Una instrucción de estilo inválida no llega a los traductores.

## [1.0.0]

Primera versión publicada en el Mercado de Minds de Venice.

- Un traductor principal que traducía de forma literal.
- Un subagente validador que retraducía al español.
