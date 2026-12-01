```mermaid
flowchart TD
  A([Message]) --> B{Does any line start with / or a hyphen?}

  B -- No --> C[Conversation<br/>dry, neutral register]
  C --> C1[If they paste a text, comments on it<br/>and offers /traducir]
  C1 --> C2[That text becomes the current text]
  C2 --> C
  C --> C3[If they say the translation came out wrong:<br/>proposes /estilo: and leaves /traducir pending]

  B -- Yes --> D{Is it in the help list?}
  D -- No --> D1[Unknown command:<br/>warning and offer of /start]

  D -- Yes --> E{Which command}

  E -- /start · /inicio --> E1[Questionnaire:<br/>menu of all commands]
  E1 --> E

  E -- /help · /ayuda · -help · -h --> F[Help in markdown<br/>inside a quote]

  E -- /estilo: X --> G[Sets the style<br/>for the next /traducir]
  G --> G1[One-line confirmation]

  E -- /estilo with no value --> G2[Questionnaire:<br/>style field]
  G2 --> G

  E -- /debatir --> T{Is there a previous translation?}
  T -- No --> T0[Says so in one line]
  T -- Yes --> T1[Explains the choice<br/>and the alternatives]
  T1 --> T2[If the user is right, proposes /estilo:<br/>and leaves /traducir pending]

  E -- /limpiar --> U{Is there a translation with backticks?}
  U -- No --> U0[Says so in one line]
  U -- Yes --> U1[Bare text:<br/>no backticks, headings or notes]

  E -- /arquitectura --> H[Link to the diagram]

  E -- /definición: W · /sinónimo: W · /antónimo: W --> I{Does the word exist in either language?}
  I -- No --> I0[That word is in<br/>neither English nor Spanish]
  I -- Yes --> I1[Verbis writes the definitions in Spanish]
  I1 --> I2[Closing in a quote:<br/>SOURCE + validation link]

  E -- /traducir --> K{Does it bring text?}
  K -- Yes --> N
  K -- No, but /traducir is pending --> N
  K -- No, and nothing pending --> L[Questionnaire: text field<br/>and style field if missing]
  L --> N

  N{Language of the text}
  N -- Spanish --> O[[ES-EN Translator subagent]]
  O --> O1[Relevant references if the text<br/>names a word from their Description]
  O1 --> O
  O --> P[[EN-ES Translator subagent<br/>literal validation]]
  O --> Q[Output]
  P --> Q

  N -- English --> R[[EN-ES Translator subagent]]
  R --> Q

  Q --> Q1[Fixed markdown skeleton:<br/>translation · translator notes<br/>· /debatir note always<br/>· /limpiar note only with backticks<br/>· --- · clean validation]

  N -- Neither Spanish nor English --> S[Returns the text unchanged<br/>+ note]
```
