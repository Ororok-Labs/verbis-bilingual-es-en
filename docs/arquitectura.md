```mermaid
flowchart TD
  A([Mensaje]) --> B{¿Alguna línea empieza por / o guion?}

  B -- No --> C[Conversación<br/>registro seco y neutro]
  C --> C1[Si pega un texto, lo comenta<br/>y ofrece /traducir]
  C1 --> C2[Ese texto queda como texto actual]
  C2 --> C
  C --> C3[Si dice que la traducción salió mal:<br/>propone /estilo: y deja /traducir pendiente]

  B -- Sí --> D{¿Está en la lista de la ayuda?}
  D -- No --> D1[Comando desconocido:<br/>aviso y oferta de /start]

  D -- Sí --> E{Qué comando}

  E -- /start · /inicio --> E1[Cuestionario:<br/>menú de todos los comandos]
  E1 --> E

  E -- /help · /ayuda · -help · -h --> F[Ayuda en markdown<br/>dentro de una cita]

  E -- /estilo: X --> G[Fija el estilo<br/>para la próxima /traducir]
  G --> G1[Confirmación en una línea]

  E -- /estilo sin valor --> G2[Cuestionario:<br/>campo de estilo]
  G2 --> G

  E -- /debatir --> T{¿Hay traducción previa?}
  T -- No --> T0[Lo dice en una línea]
  T -- Sí --> T1[Explica la elección<br/>y las alternativas]
  T1 --> T2[Si tiene razón, propone /estilo:<br/>y deja /traducir pendiente]

  E -- /limpiar --> U{¿Hay traducción con backticks?}
  U -- No --> U0[Lo dice en una línea]
  U -- Sí --> U1[Texto pelado:<br/>sin backticks, títulos ni notas]

  E -- /arquitectura --> H[Enlace al diagrama]

  E -- /definición: P · /sinónimo: P · /antónimo: P --> I{¿Existe en algún idioma?}
  I -- No --> I0[Esa palabra no está<br/>ni en inglés ni en español]
  I -- Sí --> I1[Verbis redacta en español]
  I1 --> I2[Cierre en cita:<br/>FUENTE + enlace de validación]

  E -- /traducir --> K{¿Trae texto?}
  K -- Sí --> N
  K -- No, pero hay /traducir pendiente --> N
  K -- No, y no hay pendiente --> L[Cuestionario: campo de texto<br/>y campo de estilo si falta]
  L --> N

  N{Idioma del texto}
  N -- Español --> O[[Subagente Traductor ES-EN]]
  O --> O1[Referencias pertinentes si el texto<br/>nombra alguna palabra de su Descripción]
  O1 --> O
  O --> P[[Subagente Traductor EN-ES<br/>validación literal]]
  O --> Q[Salida]
  P --> Q

  N -- Inglés --> R[[Subagente Traductor EN-ES]]
  R --> Q

  Q --> Q1[Esqueleto fijo en markdown normal:<br/>traducción · notas del traductor<br/>· nota /debatir siempre<br/>· nota /limpiar solo con backticks<br/>· --- · validación limpia]

  N -- Ni español ni inglés --> S[Devuelve el texto igual<br/>+ nota]
```
