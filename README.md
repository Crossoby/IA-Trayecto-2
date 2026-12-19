# Asistente Álamo — Inteligencia Artificial, Trayecto 2

Asistente de atención al cliente de un proyecto académico de Riwi. Permite consultar información sobre pedidos y entregas utilizando fuentes de demostración, con límites de IA y derivación a una persona.

## Entrega

- **Chatbot publicado:** [Abrir Asistente Álamo](https://alamo-answers-human-handoff.lovable.app/)
- **Repositorio de entrega:** [IA-Trayecto-2](https://github.com/Crossoby/IA-Trayecto-2)
- **Repositorio sincronizado con Lovable:** [alamo-answers-human-handoff](https://github.com/Crossoby/alamo-answers-human-handoff)

| Componente de la entrega | Evidencia |
|---|---|
| Maquetación HTML previa a Lovable | [asistente-alamo.html](asistente-alamo.html) |
| Resumen de funciones y decisiones responsables | [decisiones-uso-responsable-alamo.md](decisiones-uso-responsable-alamo.md) |
| Comparación y selección del modelo | [comparacion-modelos.md](comparacion-modelos.md) |
| Conexión con OpenRouter y código funcional | [chatbot/](chatbot/) · [documentación técnica](chatbot/README.md) |
| Chatbot publicado y pruebas | [Aplicación](https://alamo-answers-human-handoff.lovable.app/) · [pruebas-chatbot.md](pruebas-chatbot.md) |

## Cómo revisar

1. Abre `asistente-alamo.html` en el navegador para ver la maqueta original (HTML y CSS, sin conexión).
2. Accede al enlace público del chatbot. Puedes crear tu propia cuenta o iniciar sesión; no se necesita permiso del propietario.
3. Realiza una pregunta sobre pedidos y entregas, comprueba las citas y el aviso de IA. Prueba una pregunta que no esté respaldada por las fuentes; debe reconocer la falta de información y ofrecer atención humana.

## Modelo elegido

`nvidia/nemotron-3.5-lightning:free` mediante OpenRouter. La comunicación con el modelo ocurre en el servidor; la clave se almacena como secreto `OPENROUTER_API_KEY` de Lovable Cloud. Los valores de configuración privada no se distribuyen.

Los archivos de `chatbot/` son una copia del código de la aplicación publicada, tomada del repositorio conectado a Lovable (commit `3d23be742e0bdb98f360f10e4069f8b9301407cd`). Se excluyeron la configuración del proyecto remoto y el archivo de entorno con valores, y se agregó un ejemplo de configuración sin credenciales para la entrega. El repositorio original se mantiene como la fuente de desarrollo.

Las fuentes actuales son de demostración y no acreditan políticas reales de Álamo. El modelo gratuito está sujeto a disponibilidad. El documento de comparación distingue las pruebas realizadas de las mediciones pendientes.
