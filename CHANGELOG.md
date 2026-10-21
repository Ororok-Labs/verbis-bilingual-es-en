# Changelog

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
