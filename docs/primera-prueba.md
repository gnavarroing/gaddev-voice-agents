# Primera prueba: qué aprendimos

Llamada de prueba por voz con un caso ficticio: una cafetería con dos sucursales que quiere ordenar la toma de órdenes en mesa.

**Resultado:** 4 min 5 s · 4 de 4 criterios de evaluación cumplidos · 13 de 13 campos extraídos · la llamada terminó sola con `end_call`.

## Lo que funcionó
- Se declaró IA y avisó del registro en la primera frase.
- Reflejó lo que entendió antes de cada pregunta y resumió el caso para confirmarlo.
- Confirmó el WhatsApp dígito por dígito.
- No dio precio ni prometió alcance.

## Lo que vamos a ajustar
1. **Preguntas dobles.** En dos ocasiones juntó dos preguntas en un turno ("¿qué problema y cómo lo manejan hoy?"). Por voz la gente solo responde la primera. → Regla más estricta: una sola pregunta por turno.
2. **Código de país.** Guardó el WhatsApp sin código de país. → Pedirlo o inferirlo del país y guardarlo completo.
3. **Calificación inflada.** Marcó el encaje como "alto" con 11 personas, aunque su propia regla dice 15–100. → Tamaño como número y una regla de encaje más estricta.
4. **Halagos de relleno.** Validar repitiendo lo que dijo la persona y nada más.
5. **Los datos no llegan a nadie.** Sin webhook post-llamada, el caso se queda en la consola. → Próximo paso.
