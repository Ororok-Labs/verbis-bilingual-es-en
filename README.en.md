# Verbis Bilingual ES-EN

[Español](README.md) · **English**

A Spanish ↔ English translator for writing in English **while understanding what you send**. It runs as a Mind (a chat with subagents) on [Venice.ai](https://venice.ai).

Current version: **2.0.0** · [Changelog](CHANGELOG.md)

## What it's for

When you write in a language you don't master, the risk isn't making mistakes. The risk is **sending something that doesn't say what you meant**. Verbis translates your text and then translates it back to Spanish literally, so you can see what the English really says before you send it.

It works for work messages, emails, chats or any everyday text. The translation uses simple, natural English, without going above your real level.

## How to use it

Write your text and send it. That's it.

If you want a specific style, add it on the **first line**:

```text
> Estilo: formal
Quedo atento a sus comentarios sobre la propuesta.
```

More style examples:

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

- Both `> Estilo:` and `>Estilo:` work, in any letter case.
- The keyword is always the Spanish word **"Estilo"** ("style"), on the first line only. `> Style:`, `> Tono:` or any other word is not a command.
- The style only adjusts how the text is translated: tone, register, language variety or vocabulary. If it asks for something else (analyze, summarize, give an opinion), it's ignored.
- Without a style, the translation is casual and natural.
- Type `-help` to see the help text.

## What you get back

**If you write in Spanish:**

1. **English translation.** Uncertain words are wrapped in `backticks` with a note below.
2. **Validation: back to Spanish.** A literal translation of the English above. If it says something different from what you meant, rewrite your text.

**If you write in English:** you get the Spanish translation.

Notes are written in Spanish, since the tool is aimed at Spanish speakers.

### Notes

- `[Nota: "informático" no tiene una traducción directa al inglés; usé "developer"…]`: the translator had to choose between options. The note gives alternatives in case you meant something else.
- `[Nota: instrucción de estilo ignorada]`: your style line wasn't a translation adjustment.
- `[Nota: "> Tono:" no es un comando válido; usa "> Estilo:"]`: you used another word instead of "Estilo".

## Limitations

Verbis uses language models, and no translator is always right. So it doesn't promise a perfect translation: it promises that when it fails, **you'll see it**.

- If it was unsure, a note tells you.
- If the meaning changed, the validation shows it.

Always read the validation before sending something important.

## How it's built

| Piece | File | Role |
|---|---|---|
| Router | [`Agentes/Enrutador.md`](Agentes/Enrutador.md) | Main agent. Reads the header, detects the language, picks references and calls the translators. It doesn't translate. |
| ES-EN translator | [`Agentes/Traductor ES-EN.md`](Agentes/Traductor%20ES-EN.md) | Translates meaning, not structure, in simple English. Applies style and references. |
| EN-ES translator | [`Agentes/Traductor EN-ES.md`](Agentes/Traductor%20EN-ES.md) | Translates literally. Validates in the Spanish flow and translates in the English flow. |
| References | [`Referencias/`](Referencias) | Fixed translation decisions (for example, words with no direct translation). Only the router reads them and passes them on. |
| Test cases | [`Testeos/`](Testeos) | Test sentences with style variants and results. Not uploaded to Venice. |

The prompts are written in Spanish.