# Verbis Bilingual ES-EN

[Español](README.md) · **English**

A Spanish ↔ English translator you can talk to. It translates when you ask it to. It runs as a Mind (a chat with subagents) on [Venice.ai](https://venice.ai).

Current version: **3.0.1** · [Changelog](CHANGELOG.md) · [Architecture](docs/arquitectura.en.md)

## What it's for

When you write in a language you don't master, the risk isn't making mistakes. The risk is **sending something that doesn't say what you meant**. Verbis translates your text and then translates the English back to Spanish literally, so you can see what it really says before you send it.

It works for work messages, emails, chats or any everyday text. The translation uses simple, natural English, without going above your real level.

You can also talk to it: ask about a word, ask it to change the tone, or discuss why it chose a translation.

## How to use it

By default it **talks**. It only translates when you ask with `/traducir`.

### Translating

```text
/traducir
/estilo: formal
Quedo atento a sus comentarios sobre la propuesta.
```

- `/traducir` on its own, with no text, opens a field to paste the text.
- `/estilo:` is optional, goes on its own line before the text and applies to the next translation.
- If something doesn't convince you, say so in the chat: it tells you what to fix and gets `/traducir` ready.

### Dictionary

```text
/definición: prueba
/sinónimo: prueba
/antónimo: prueba
```

Definitions, synonyms and antonyms are written by the Mind, always explained in Spanish, with the part of speech, an example and a WordReference link to check them. If the word exists in both Spanish and English, you get both blocks.

### Other commands

| Command | What it does |
|---|---|
| `/inicio` or `/start` | menu with every command |
| `/debatir` | discusses the last translation |
| `/limpiar` | returns the text of the last translation, without backticks or notes |
| `/arquitectura` | link to the diagram of the Mind |
| `/ayuda`, `/help`, `-help`, `-h` | help |

## Style

Optional, on its own line before the text. It adjusts the tone, register or variety:

```text
/estilo: formal
/estilo: para un correo a mi jefe
/estilo: romántico
```

- It only adjusts how the text is translated: tone, register, language variety or vocabulary. If it asks for something else (analyze, summarize, give an opinion), it's ignored and you get a note.
- Without a style, the translation is casual and natural.

## What you get back

**If you write in Spanish:**

1. **English translation.**
2. **Notes**, if a word depends on the context. They go below the translation.
3. **Validation: back to Spanish.** A literal translation of the English above, with no notes. If it says something different from what you meant, rewrite your text.

**If you write in English:** you get the Spanish translation.

### Notes

Notes are written in Spanish, since the tool is aimed at Spanish speakers.

- `[Nota: "informático" puede decir varias cosas; usé "developer"…]`: the translator had to choose between options that change the meaning. The note gives you alternatives.
- `[Nota: instrucción de estilo ignorada]`: your style wasn't a translation adjustment.
- `[Nota: Verbis no siempre razona igual…]`: it appears on every translation and reminds you that you can write `/debatir`.

## Limitations

Verbis uses language models, and no translator is always right. So it doesn't promise a perfect translation: it promises that when it fails, **you'll see it**.

- If it was unsure, a note tells you.
- If the meaning changed, the validation shows it.

Always read the validation before sending something important.

## How it's built

| Piece | File | Role |
|---|---|---|
| Router | [`Agentes/Enrutador.md`](Agentes/Enrutador.md) | Main agent. Talks, runs the commands, detects the language, picks references and calls the translators. It doesn't translate. |
| ES-EN translator | [`Agentes/Traductor ES-EN.md`](Agentes/Traductor%20ES-EN.md) | Translates meaning, not structure, in simple English. Applies style and references. |
| EN-ES translator | [`Agentes/Traductor EN-ES.md`](Agentes/Traductor%20EN-ES.md) | Translates literally. Validates in the Spanish flow and translates in the English flow. |
| References | [`Referencias/`](Referencias) | Fixed translation decisions. Only the router reads them and passes them on. |
| Diagram | [`docs/arquitectura.en.md`](docs/arquitectura.en.md) | How the Mind is built, step by step. |

The prompts are written in Spanish.

## License

MIT. See [`LICENSE`](LICENSE).
