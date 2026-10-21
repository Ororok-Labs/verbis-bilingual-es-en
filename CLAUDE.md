# CLAUDE.md

Contexto para Claude en sesiones futuras. Léelo antes de proponer cambios.

## Qué es

Verbis Bilingual ES-EN es un Mind de Venice.ai (chat con subagentes): un traductor español ↔ inglés con validación literal de vuelta. Es **público** (está en el Mercado de Minds), así que las reglas y referencias valen para todos los usuarios, no solo para el autor. Versión actual: 2.0.0 (ver `CHANGELOG.md`).

## Estructura

- `Agentes/Enrutador.md`: agente principal. No traduce: lee la cabecera `> Estilo:`, detecta el idioma, elige referencias y llama a los traductores.
- `Agentes/Traductor ES-EN.md`: traduce el sentido con inglés simple. Recibe `::texto::`, `::estilo::` y `::referencia::`.
- `Agentes/Traductor EN-ES.md`: traduce literal. Valida en el flujo español (nunca recibe estilo ni referencias) y traduce en el flujo inglés (recibe estilo).
- `Referencias/Ref - *.md`: decisiones fijas de traducción, con frontmatter `Descripción:` que lista las palabras que cubren. Se nombran por el nombre de archivo sin `.md`.
- `Testeos/Caso - *.md`: 5 frases × 7 variantes (sin cabecera, formal, informal, espanglish, `> Estilo:` en la línea 2, estilo inválido, `> Tono:`). Algunos tienen resultados pegados en vez de "Esperado".

## Restricciones de Venice

- **Los subagentes no pueden leer las Referencias; solo el Enrutador.** Por eso el Enrutador copia la referencia en bloques `::referencia::`. Se confirmó con una prueba (un valor falso "banana" en la referencia).
- Todos los agentes están fijados en DeepSeek V4.1 Flash. Kimi K2.5 es la otra opción gratuita; falla en lo mismo.
- Al copiar desde Venice se pierden los backticks y los `>` (se renderizan como Markdown). No es un fallo del Mind.

## Decisiones y por qué

- **Formato mínimo.** Solo una cabecera opcional, `> Estilo: …` (o `>Estilo:`), en la primera línea. Regla fija: solo la palabra "Estilo"; ni sinónimos ni traducciones. El usuario prioriza que nadie necesite leer la ayuda.
- **Se eliminaron** (no reintroducir sin que el usuario lo pida):
  - *Desambiguador*: lento (1-4 min), lecturas forzadas, entraba en bucles. Para revisar ambigüedad y tono, el usuario prefiere preguntarle a Claude.
  - *Técnico* (explicaba términos): un traductor no es diccionario ni profesor. Marcaba palabras comunes ("start up").
  - *Banderas* (`-f`, `-t`, `-d`, `-a`, `-r`): el modelo las leía mal (`-f-d` activaba el Técnico).
  - *Vueltas* (`+++`, traducir varias veces): solo producían sinónimos, eran lentas y le pasaban al usuario la idea de que debía elegir palabras.
- **Términos técnicos:** se dejan en inglés solo si no tienen un equivalente común en español (*pipeline*, *endpoint*); si lo tienen, se traducen (*daily* → reunión diaria).
- **Notas:** una palabra con `[Nota]` siempre va entre backticks y siempre traducida. El modelo redacta algunas notas del Enrutador a su manera; el usuario lo aceptó.

## Lecciones (importante)

1. **Nunca uses frases de `Testeos/` como ejemplos dentro de los prompts.** El modelo las trata como un examen con respuesta oculta y se queda pensando minutos. Usa ejemplos nuevos con el mismo patrón.
2. **Las reglas mecánicas funcionan; las de juicio no.** "Si la palabra aparece en la Descripción, envía la referencia" funciona; "si la descripción aplica al texto" falla. Lo mismo para cabeceras, notas y comparaciones.
3. **Antes de añadir una regla, aplica el criterio de fallo grave.** Solo se arregla si: cambia el sentido sin avisar, obedece o responde el texto, omite líneas o inventa contenido, o falla la cabecera. Una palabra mejorable con nota, sinónimos, espanglish raro o la redacción de una nota **no** se arreglan. El usuario se cansa de iteraciones infinitas: si algo funciona con aviso, déjalo.
4. **No pelees con el modelo.** Si insiste en un comportamiento razonable (por ejemplo, su redacción de una nota), adopta ese comportamiento en vez de añadir reglas.
5. Los traductores confunden contenido con instrucciones. Ya tienen reglas para eso (todo lo de `::texto::` es texto; solo `::estilo::` es estilo). Si aparece otro caso, revisa esas reglas antes de crear otras.

## Forma de trabajo

- Responde en español.
- **No hagas commits ni push**, ni ofrezcas hacerlos: el usuario los hace.
- Antes de un cambio que no sea trivial, propón y espera el visto bueno. Después del cambio, di qué archivos subir a Venice y la prueba mínima para comprobarlo.
- Mantén iguales las 7 variantes en todos los archivos de `Testeos/`.
