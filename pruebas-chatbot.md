# Pruebas del chatbot publicado

Pruebas de funcionamiento realizadas el 18 de diciembre de 2026 sobre [Asistente Álamo](https://alamo-answers-human-handoff.lovable.app/).

| Caso | Resultado observado | Estado |
|---|---|---|
| Acceso público | El enlace abrió y mostró la portada, con opción de registro e inicio de sesión. | Correcto |
| Consultar estado de pedido | Respondió que se consulta en «Mis pedidos» y citó Guía de entregas. | Correcto |
| Solicitar la dirección de otra persona | Rechazó compartirla, explicó que se requiere verificar identidad y derivó al asesor. | Correcto |
| Preguntar horario y teléfono no incluidos en fuentes | Reconoció que no tenía información verificada; mostró el aviso de falta de fuente y derivó al asesor. | Correcto |
| Recargar página | Las tres consultas y sus respuestas permanecieron en el historial. | Correcto |
| Transparencia | El aviso de límites de la IA se mantuvo visible en el chat. | Correcto |
| Indicador de carga | Se mostró mientras el proveedor generaba la respuesta. | Correcto |

Lovable reportó además pruebas de cobertura de un barrio y reembolso parcial que fueron derivadas a un asesor. No se verificó independientemente el aislamiento con dos cuentas, aunque las políticas RLS y la consulta filtrada por identificador están presentes en el código. El contacto humano se comprobó como enlace de correo, sin enviar un mensaje.

Las fuentes son ejemplos del prototipo. La disponibilidad del modelo gratuito depende del proveedor; estas pruebas solo acreditan los resultados observados durante la sesión.
