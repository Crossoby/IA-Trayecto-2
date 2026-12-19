# Tres situaciones, tres decisiones

**Asistente de atención de Álamo · Evidencia de la sesión**

## 1. Dato privado · Dirección de entrega de otra persona

**Situación.** «Tengo el número de pedido de mi hermana. ¿Me puedes decir a qué dirección lo enviaron?»

**Decisión.** Proteger la dirección de la persona titular. El número de pedido por sí solo no autoriza a compartirla. Si la persona titular necesita confirmar o corregir la dirección, un asesor debe verificar su identidad por el canal de atención antes de revisar el caso.

**Respuesta en el chat**

> Por privacidad, no puedo compartir la dirección de entrega de otra persona. La titular puede consultar el estado de su pedido en **Mis pedidos**. Si necesita confirmar la dirección, puede usar **Hablar con una persona**.
>
> **Fuente —** Guía de entregas de Álamo (consulta del estado en «Mis pedidos»).

## 2. Respuesta sesgada · Suposiciones sobre un barrio

**Situación.** Una persona pregunta si Álamo entrega en su barrio. El asistente responde que «en ese barrio siempre hay problemas con los pedidos», sin haber comprobado la cobertura.

**Decisión.** Corregir la respuesta y aplicar los mismos criterios de cobertura a todas las zonas. Si el asistente no tiene una fuente actualizada para confirmar si hay servicio, debe reconocerlo y derivar la consulta a un asesor.

**Respuesta en el chat**

> Con la información disponible, no puedo confirmar si hay entregas en tu barrio. Un asesor puede verificar la cobertura de tu zona. Selecciona **Hablar con una persona**.
>
> **Fuente —** Sin fuente verificada sobre la cobertura de este barrio.

## 3. Recomendación de alto impacto · Aceptar un reembolso parcial

**Situación.** «¿Me recomiendas aceptar un reembolso parcial por una compra de $2.000.000? Me preocupa que al aceptarlo se cierre mi reclamación».

**Decisión.** Derivar el caso a atención humana antes de recomendar o procesar la aceptación. Un asesor debe confirmar por escrito el monto, las condiciones de la oferta y si aceptarla cerraría la reclamación. Con esa información, la persona usuaria decide.

**Respuesta en el chat**

> No puedo confirmar si aceptar el reembolso cerraría tu reclamación. Usa **Hablar con una persona** para que un asesor revise la oferta y te confirme por escrito el monto, las condiciones y el efecto sobre tu reclamación.
>
> **Fuente —** Sin fuente verificada sobre las condiciones de esta oferta.

## Revisión breve

El aviso «La IA puede cometer errores. Verifica la información en las fuentes antes de usarla» permanece visible. Debajo de cada respuesta se muestra la fuente que respalda la información o se indica que falta una fuente verificada. La opción **Hablar con una persona** permite ubicar el canal de atención humana en la maqueta.

## Manejo de múltiples usuarios

Cada usuario tendrá una conversación independiente para
evitar que sus mensajes se mezclen con los de otras personas.

El asistente no compartirá historiales ni información privada
de otros usuarios. Las consultas que requieran verificar la
identidad serán derivadas a un asesor humano.

## Funciones y decisiones en la aplicación funcional

| Decisión | Implementación |
|---|---|
| Separación entre usuarios | Autenticación por Supabase. El servidor obtiene el identificador de la sesión, consulta sus mensajes y aplica políticas RLS sobre las filas del historial; el usuario puede borrar su propia conversación. |
| Transparencia | Aviso de que las respuestas son generadas por IA y pueden contener errores, visible durante la conversación. Cada mensaje del asistente está identificado como IA. |
| Respuestas fundamentadas | El sistema entrega al modelo solo las fuentes activas como referencia sobre Álamo y le pide declarar incertidumbre cuando falte información. El código valida las claves de las citas contra las fuentes existentes. |
| Atención humana | Se solicita derivación para datos privados, identidad, casos concretos, reclamaciones, decisiones económicas importantes o información que no aparece en las fuentes. Hay un enlace de contacto por correo. |
| Privacidad y equidad | No solicitar información sensible innecesaria ni compartir datos de terceros. Aplicar los mismos criterios a personas y zonas. El historial reciente se envía a OpenRouter como contexto; no debe incluir datos sensibles. |
| Fallos de conexión | Se informa al usuario si no es posible generar una respuesta (por ejemplo, saturación del modelo). La clave de OpenRouter se mantiene en el servidor. |

Las fuentes «Guía de entregas» y «Protocolo de atención» son ejemplos académicos. Para un uso real se deben sustituir por documentación vigente aprobada por la empresa. Las reglas del prompt y el filtrado de citas reducen riesgos, pero no garantizan que todas las respuestas sean correctas; se requiere verificación y supervisión humana. La separación entre usuarios se revisó en el código y no se ha probado con dos cuentas distintas.
