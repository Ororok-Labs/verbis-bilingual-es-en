# Verbis Bilingual ES-EN

**Español** · [English](README.en.md)

Conversa contigo y traduce español ↔ inglés cuando se lo pides. Funciona como un Mind (chat con subagentes) en [Venice.ai](https://venice.ai).

Versión actual: **3.0.1** · [Cambios](CHANGELOG.md) · [Arquitectura](docs/arquitectura.md)

## Para qué sirve

Cuando escribes en un idioma que no dominas, el riesgo no es cometer errores. El riesgo es **enviar algo que no dice lo que querías decir**. Verbis traduce tu texto y luego devuelve el inglés al español de forma literal, para que veas qué dice de verdad antes de enviarlo.

Sirve para mensajes de trabajo, correos, chats o cualquier texto del día a día. La traducción usa un inglés simple y natural, sin pasar de tu nivel real.

También puedes conversar con él: preguntarle por una palabra, pedirle que cambie el tono o discutir por qué eligió una traducción.

## Cómo se usa

Por defecto **conversa**. Solo traduce cuando se lo pides con `/traducir`.

### Traducir

```text
/traducir
/estilo: formal
Quedo atento a sus comentarios sobre la propuesta.
```

- `/traducir` solo, sin texto, abre un campo para pegar el texto.
- `/estilo:` es opcional, va en una línea propia antes del texto y se aplica a la siguiente traducción.
- Si algo no te convence, díselo conversando: te dice qué corregir y te deja listo el `/traducir`.

### Diccionario

```text
/definición: prueba
/sinónimo: prueba
/antónimo: prueba
```

Las definiciones, los sinónimos y los antónimos los redacta el Mind, siempre explicados en español, con la categoría gramatical, un ejemplo y un enlace a WordReference para validar. Si la palabra existe en español y en inglés, devuelve los dos bloques.

### Otros comandos

| Comando | Qué hace |
|---|---|
| `/inicio` o `/start` | menú con todos los comandos |
| `/debatir` | discute la última traducción |
| `/limpiar` | devuelve el texto de la última traducción, sin backticks ni notas |
| `/arquitectura` | enlace al diagrama del Mind |
| `/ayuda`, `/help`, `-help`, `-h` | ayuda |

## Estilo

Opcional, en una línea propia antes del texto. Ajusta el tono, el registro o la variante:

```text
/estilo: formal
/estilo: para un correo a mi jefe
/estilo: romántico
```

- Solo ajusta cómo se traduce: tono, registro, variante o vocabulario. Si pide otra cosa (analizar, resumir, opinar), se ignora y te avisa con una nota.
- Sin estilo, la traducción es casual y natural.

## Qué devuelve

**Si escribes en español:**

1. **Traducción al inglés.**
2. **Notas**, si alguna palabra depende del contexto. Van debajo de la traducción.
3. **Validación: vuelta al español.** Una traducción literal del inglés anterior, sin notas. Si dice algo distinto a lo que querías, reescribe tu texto.

**Si escribes en inglés:** recibes la traducción al español.

### Las notas

- `[Nota: "informático" puede decir varias cosas; usé "developer"…]`: el traductor tuvo que elegir entre opciones que cambian el sentido. La nota te da alternativas.
- `[Nota: instrucción de estilo ignorada]`: tu estilo no era un ajuste de traducción.
- `[Nota: Verbis no siempre razona igual…]`: aparece en cada traducción y recuerda que puedes escribir `/debatir`.

## Limitaciones

Verbis usa modelos de lenguaje, y ningún traductor acierta siempre. Por eso no promete una traducción perfecta: promete que, cuando falle, **lo veas**.

- Si dudó, te avisa con una nota.
- Si cambió el sentido, la validación lo muestra.

Lee siempre la validación antes de enviar algo importante.

## Cómo está armado

| Pieza | Archivo | Función |
|---|---|---|
| Enrutador | [`Agentes/Enrutador.md`](Agentes/Enrutador.md) | Agente principal. Conversa, ejecuta los comandos, detecta el idioma, elige referencias y llama a los traductores. No traduce. |
| Traductor ES-EN | [`Agentes/Traductor ES-EN.md`](Agentes/Traductor%20ES-EN.md) | Traduce el sentido, no la estructura, con inglés simple. Aplica el estilo y las referencias. |
| Traductor EN-ES | [`Agentes/Traductor EN-ES.md`](Agentes/Traductor%20EN-ES.md) | Traduce literal. Valida en el flujo español y traduce en el flujo inglés. |
| Referencias | [`Referencias/`](Referencias) | Decisiones fijas de traducción. Solo las lee el Enrutador, que las pasa al traductor. |
| Diagrama | [`docs/arquitectura.md`](docs/arquitectura.md) | Cómo está armado el Mind, paso a paso. |

## Licencia

MIT. Ver [`LICENSE`](LICENSE).
