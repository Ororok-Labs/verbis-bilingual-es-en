# Verbis Bilingual ES-EN

**Español** · [English](README.en.md)

Traductor español ↔ inglés para escribir en inglés **entendiendo lo que envías**. Funciona como un Mind (chat con subagentes) en [Venice.ai](https://venice.ai).

Versión actual: **2.0.0** · [Cambios](CHANGELOG.md)

## Para qué sirve

Cuando escribes en un idioma que no dominas, el riesgo no es cometer errores. El riesgo es **enviar algo que no dice lo que querías decir**. Verbis traduce tu texto y luego lo devuelve al español de forma literal, para que veas qué dice de verdad el inglés antes de enviarlo.

Sirve para mensajes de trabajo, correos, chats o cualquier texto del día a día. La traducción usa un inglés simple y natural, sin pasar de tu nivel real.

## Cómo se usa

Escribe tu texto y envíalo. Eso es todo.

Si quieres un estilo concreto, añade en la **primera línea**:

```text
> Estilo: formal
Quedo atento a sus comentarios sobre la propuesta.
```

Más ejemplos de estilo:

```text
> Estilo: informal, como hablando con un amigo
¿Vamos por unas pizzas después de la pega?
```

```text
> Estilo: en espanglish
Hoy tengo reunión con el equipo para revisar las tareas pendientes.
```

```text
> Estilo: para un correo a un reclutador, cordial y breve
Me interesa mucho la vacante y me gustaría conversar sobre mi experiencia.
```

- Vale `> Estilo:` o `>Estilo:`, con mayúsculas o minúsculas.
- Solo funciona en la primera línea y solo con la palabra "Estilo". `> Tono:` u otras palabras no son comandos.
- El estilo solo ajusta cómo se traduce: tono, registro, variante o vocabulario. Si pide otra cosa (analizar, resumir, opinar), se ignora.
- Sin estilo, la traducción es casual y natural.
- Escribe `-help` para ver la ayuda.

## Qué devuelve

**Si escribes en español:**

1. **Traducción al inglés.** Las palabras dudosas van entre `backticks` y tienen una nota debajo.
2. **Validación: vuelta al español.** Una traducción literal del inglés anterior. Si dice algo distinto a lo que querías, reescribe tu texto.

**Si escribes en inglés:** recibes la traducción al español.

### Las notas

- `[Nota: "informático" no tiene una traducción directa al inglés; usé "developer"…]`: el traductor tuvo que elegir entre varias opciones. La nota te da alternativas por si querías decir otra cosa.
- `[Nota: instrucción de estilo ignorada]`: tu línea de estilo no era un ajuste de traducción.
- `[Nota: "> Tono:" no es un comando válido; usa "> Estilo:"]`: usaste otra palabra en lugar de "Estilo".

## Limitaciones

Verbis usa modelos de lenguaje, y ningún traductor acierta siempre. Por eso no promete una traducción perfecta: promete que, cuando falle, **lo veas**.

- Si dudó, te avisa con una nota.
- Si cambió el sentido, la validación lo muestra.

Lee siempre la validación antes de enviar algo importante.

## Cómo está armado

| Pieza | Archivo | Función |
|---|---|---|
| Enrutador | [`Agentes/Enrutador.md`](Agentes/Enrutador.md) | Agente principal. Lee la cabecera, detecta el idioma, elige referencias y llama a los traductores. No traduce. |
| Traductor ES-EN | [`Agentes/Traductor ES-EN.md`](Agentes/Traductor%20ES-EN.md) | Traduce el sentido, no la estructura, con inglés simple. Aplica el estilo y las referencias. |
| Traductor EN-ES | [`Agentes/Traductor EN-ES.md`](Agentes/Traductor%20EN-ES.md) | Traduce literal. Valida en el flujo español y traduce en el flujo inglés. |
| Referencias | [`Referencias/`](Referencias) | Decisiones fijas de traducción (por ejemplo, palabras sin traducción directa). Solo las lee el Enrutador, que las pasa al traductor. |
| Casos de prueba | [`Testeos/`](Testeos) | Frases de prueba con variantes de estilo y resultados. No se suben a Venice. |
