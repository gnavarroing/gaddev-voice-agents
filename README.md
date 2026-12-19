# GadDev Voice Agents

Dos agentes de voz y chat construidos con **ElevenLabs Agents** durante el Build Night de Ai Labs × ElevenLabs (San Salvador, diciembre 2026), para resolver un cuello de botella real de una agencia de dos fundadores: **el tiempo de los fundadores antes de la primera reunión con un cliente.**

| Agente | Qué hace | Con quién habla |
|---|---|---|
| **Asistente de descubrimiento** | Atiende fuera de horario, entiende el negocio del prospecto en ~4 minutos y lo deja listo para una llamada de descubrimiento de 30 min con los fundadores. Nunca cotiza ni rechaza a nadie. | Prospectos (web/widget) |
| **Pre-levantamiento** | Entrevista de ~10 min a personas del equipo del cliente (operaciones, despacho, recepción) para mapear su proceso real **antes** de la sesión de descubrimiento. | Equipo del cliente |

👉 **Pruébalo:** abre [`index.html`](./index.html) (o la versión publicada en GitHub Pages) y habla con el asistente.

## Productos de ElevenLabs que usa

- **ElevenLabs Agents** (conversación de voz en tiempo real + modo texto)
- **Text-to-Speech** — modelo `eleven_v4_turbo`, voz en español
- **Speech-to-Text** — `Scribe v3 Live` para la transcripción en vivo
- **Herramientas de sistema:** `end_call` y `language_detection` (cambia a inglés si la persona habla inglés)
- **Data collection:** 13 campos estructurados que se extraen de cada conversación (rubro, tamaño, problema, urgencia, decisor, WhatsApp…) → [`data-collection.json`](./agents/asistente-descubrimiento/data-collection.json)
- **Evaluation criteria:** 4 criterios que auditan cada llamada automáticamente (no dio precio, no prometió alcance, sin voseo, confirmó WhatsApp) → [`evaluation-criteria.json`](./agents/asistente-descubrimiento/evaluation-criteria.json)
- **Widget embebible** (`@elevenlabs/convai-widget-embed`)

## Cómo está construido

No hay backend: los agentes se configuran en la consola de ElevenLabs (creados vía el MCP de ElevenLabs desde Claude). Este repo versiona lo que define su comportamiento:

```
agents/
  asistente-descubrimiento/
    system-prompt.md          # rol, tono, guion de descubrimiento y límites
    first-message.txt         # saludo (se declara IA y avisa que se registra)
    data-collection.json      # campos que se extraen al terminar la llamada
    evaluation-criteria.json  # criterios de éxito automáticos
  pre-levantamiento/
    system-prompt.md          # entrevista de proceso (ejemplo: pedidos y despacho)
index.html                    # demo con el widget embebido
docs/primera-prueba.md        # qué aprendimos de la primera llamada real
```

## Decisiones de diseño

- **Transparencia primero:** el agente dice en la primera frase que es una IA y que la conversación queda registrada.
- **Nunca cotiza, nunca descalifica.** En una venta consultiva, un bot que filtra leads cuesta más cierres de los que ahorra. Su trabajo es entender y pasar el caso a un humano.
- **Una pregunta por turno, una o dos oraciones.** La voz no tolera listas.
- **Datos sensibles fuera:** no pide ni repite documentos, tarjetas ni datos de pacientes; si aparecen, interrumpe con amabilidad.
- **Las reglas se auditan, no se asumen:** cada regla dura del prompt tiene un criterio de evaluación que la verifica en cada llamada.

## Próximos pasos

- Webhook post-llamada → notificación al equipo con los 13 campos.
- Suite de tests (precio insistente, cliente actual, inglés, intento de sacarlo de tema, silencio).
- Canal de WhatsApp.

---

Hecho por **GadDev** — Estrategia · Tecnología · [@gaddevtech](https://instagram.com/gaddevtech)
