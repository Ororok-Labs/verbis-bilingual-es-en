# CLAUDE.md

Contexto para Claude en sesiones futuras. Léelo antes de proponer cambios.

## Qué es

Verbis Bilingual ES-EN es un Mind de Venice.ai (chat con subagentes): un traductor español ↔ inglés con el que además se conversa. Por defecto conversa; solo traduce cuando el usuario escribe `/traducir`, y entonces devuelve la traducción y una validación literal de vuelta. Es **público** (está en el Mercado de Minds), así que las reglas y referencias valen para todos los usuarios, no solo para el autor. Versión actual: ver `CHANGELOG.md`.

## Estructura

- `Agentes/Enrutador.md`: agente principal. Conversa, ejecuta los comandos, redacta el diccionario, detecta el idioma, elige referencias y llama a los traductores. No traduce.
- `Agentes/Traductor ES-EN.md`: traduce el sentido con inglés simple. Recibe `::texto::`, `::estilo::` y `::referencia::`. Marca las palabras que dependen del contexto y define el alcance de los backticks.
- `Agentes/Traductor EN-ES.md`: traduce literal. Valida en el flujo español (nunca recibe estilo ni referencias) y traduce en el flujo inglés (recibe estilo).
- `Referencias/Ref - *.md`: decisiones fijas de traducción, con frontmatter `Descripción:` que lista las palabras que cubren. Se nombran por el nombre de archivo sin `.md`. Hoy hay una: `Ref - Palabras que dependen del contexto`.
- `docs/arquitectura.md` y `docs/arquitectura.en.md`: el diagrama del Mind en Mermaid, en español e inglés. `/arquitectura` devuelve siempre el español.

## Comandos

El `TEXTO DE AYUDA` del Enrutador es la fuente de verdad de la lista de comandos.

| Comando | Qué hace | Quién responde |
|---|---|---|
| `/traducir` | traduce el texto que lo acompaña o lo pide en un cuestionario | los traductores |
| `/estilo: X` | fija el estilo de la siguiente traducción | el Enrutador |
| `/definición:` · `/sinónimo:` · `/antónimo:` | diccionario | el Enrutador, sin web |
| `/debatir` | discute la última traducción | el Enrutador |
| `/limpiar` | devuelve el texto de la última traducción sin backticks ni notas | el Enrutador |
| `/inicio` · `/start` | menú con todos los comandos | el Enrutador |
| `/arquitectura` | enlace al diagrama | el Enrutador |
| `/ayuda` · `/help` · `-help` · `-h` | ayuda | el Enrutador |

- Solo son comandos las líneas que empiezan por `/` o por guion. Todo lo demás es conversación.
- Un texto pegado sin comando no se traduce: se comenta y queda como texto actual para la siguiente `/traducir`.
- El menú de `/inicio` lista los comandos **en el mismo orden que el TEXTO DE AYUDA**. Si cambias uno, cambia el otro.

## Restricciones de Venice

- **Los subagentes no pueden leer las Referencias; solo el Enrutador.** Por eso el Enrutador copia la referencia en bloques `::referencia::`. Se confirmó con una prueba (un valor falso "banana" en la referencia).
- Todos los agentes están fijados en DeepSeek V4.1 Flash. Kimi K2.5 es la otra opción gratuita; falla en lo mismo.
- Al copiar desde Venice se pierden los backticks y los `>` (se renderizan como Markdown). No es un fallo del Mind.
- Los cuestionarios son el campo de selección de `/inicio` y los campos de texto de `/traducir` y `/estilo:`. No hay otras herramientas: el diccionario se redacta sin consultar la web.
- El estado de la conversación (texto actual, `/traducir` pendiente) se apoya en el historial. No hay almacén aparte, así que una conversación muy larga puede perderlo.

## Decisiones y por qué

- **Conversación por defecto, traducción por comando.** El usuario quería las dos formas de uso en el mismo Mind. La regla que lo hace funcionar es mecánica: empieza por `/` o por guion → comando; si no, conversación. No se decide por juicio.
- **`/estilo:` sustituye a la cabecera `> Estilo:`.** Con conversación no se puede reservar la primera línea para un formato. `/estilo:` se aplica a la siguiente traducción y nunca llega a la validación.
- **`/traducir` es el único disparador de traducción.** Sin él no se traduce nada, así que un texto pegado no se traduce por accidente.
- **Un solo enlace de arquitectura, el español.** El Mind lo usan hispanohablantes; el diagrama en inglés va en el README inglés.
- **Se eliminaron** (no reintroducir sin que el usuario lo pida):
  - *Desambiguador* como agente automático: lento (1-4 min), lecturas forzadas, entraba en bucles. La revisión de ambigüedad y tono se hace a mano con `/debatir`.
  - *Técnico* (explicaba términos): un traductor no es diccionario ni profesor. Marcaba palabras comunes ("start up"). El diccionario actual es explícito y va aparte.
  - *Banderas* (`-f`, `-t`, `-d`, `-a`, `-r`): el modelo las leía mal (`-f-d` activaba el Técnico).
  - *Vueltas* (`+++`, traducir varias veces): solo producían sinónimos, eran lentas y le pasaban al usuario la idea de que debía elegir palabras.
  - *`Testeos/`*: los cinco casos con siete variantes se borraron en la 3.0.0. No hay pruebas en el repo, ya que no se podían automatizar y el Mind no es tan complicado para validarlo en la práctica.
- **Términos técnicos:** se dejan en inglés solo si no tienen un equivalente común en español (*pipeline*, *endpoint*); si lo tienen, se traducen (*daily* → reunión diaria).
- **Palabras que dependen del contexto:** se marcan solo cuando elegir una opción cambia el sentido. La nota dice "puede decir varias cosas", no "no tiene traducción directa".
- **Notas:** van todas con la traducción, numeradas desde `Nota 1`; la validación va limpia. La de `/debatir` va siempre. La de `/limpiar` solo si hay backticks.
- **Backticks:** rodean la palabra o locución, nunca la línea (a no ser que sea la línea que insta a debatir con Verbis, por ser relevante). Una pareja por unidad, sin anidar, y el recuento tiene que ser el doble de las notas.
- **Diccionario sin web:** lo redacta el Enrutador, explicado en español y con la categoría gramatical completa. El enlace a WordReference es para que el usuario valide, no se consulta. WordReference no tiene antónimos, así que el enlace de `/antónimo:` apunta a la página de sinónimos. Esta decisión se aplicó ya que Verbis entrega resultados más simples y legibles que el diccionario.
- **Ejemplos de estilo neutros.** Se quitó "chileno flaite": funcionaba mal y carece de relevancia nada para la mayoría de hispanohablantes. Usa ejemplos que sirvan en cualquier país.

## Lecciones (importante)

1. **Los ejemplos de los prompts deben ser frases nuevas; no recicles casos de prueba.** El modelo las trata como un examen con respuesta oculta y se queda pensando minutos. El único reciclado que queda es el ejemplo de alcance de backticks del Traductor ES-EN, y funciona: no añadas más.
2. **Las reglas mecánicas funcionan; las de juicio no.** "Si la palabra aparece en la Descripción, envía la referencia" funciona; "si la descripción aplica al texto" falla. Lo mismo con los comandos: "empieza por `/`" funciona; "parece una petición" falla.
3. **Antes de añadir una regla, aplica el criterio de fallo grave.** Solo se arregla si: cambia el sentido sin avisar, obedece o responde el texto, omite líneas o inventa contenido, o falla el comando. Una palabra mejorable con nota, sinónimos, espanglish raro o la redacción de una nota **no** se arreglan. El usuario se cansa de iteraciones infinitas: si algo funciona con aviso, déjalo.
4. **No pelees con el modelo.** Si insiste en un comportamiento razonable (por ejemplo, su redacción de una nota), adopta ese comportamiento en vez de añadir reglas.
5. **Los traductores confunden contenido con instrucciones.** Todo lo de `::texto::` es texto y solo `::estilo::` es estilo. En el Enrutador pasa lo mismo: solo las líneas que empiezan por `/` o guion son comandos.
6. **El alcance de los backticks es la regla que más se incumple.** El traductor tiende a envolver la línea entera. El Enrutador tiene permitida una sola corrección: quitar la pareja de fuera cuando además hay palabras marcadas dentro.

## Forma de trabajo

- Responde en español.
- **No hagas commits ni push**, ni ofrezcas hacerlos: el usuario los hace.
- Antes de un cambio que no sea trivial, propón y espera el visto bueno. Después del cambio, di qué archivos subir a Venice y la prueba mínima para comprobarlo.
- Un comando nuevo toca cinco sitios: `# COMANDOS`, el `TEXTO DE AYUDA`, la lista de `/inicio`, `README.md` y `README.en.md`. Y los diagramas de `docs/`, si cambia el flujo.
