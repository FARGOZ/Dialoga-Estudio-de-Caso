[← Dialoga](README.md) · [Diagramas](arquitectura/README.md) · [Pruebas](validacion.md)

# Decisiones de ingeniería

Cuando una llamada falla, pueden quedar un registro a medias, fragmentos de audio y una pareja que necesita repetir el ejercicio. El diseño mantiene la historia de cada intento para que el instructor sepa qué puede evaluar.

## Alcance y participación

**Mi trabajo** abarcó el rediseño del seguimiento por parejas, el catálogo de rúbricas y la emisión de certificados de participación para prácticas aprobadas. Las decisiones siguientes describen el funcionamiento conjunto de Dialoga.

| Tecnología | Responsabilidad en la práctica |
| --- | --- |
| React y Vite | Interfaz de los roles, filtros, historial de intentos y compilación web. |
| Node.js y Express | Reglas académicas, autorización por práctica, señales de conexión y acceso a evidencias. |
| MariaDB | Relaciones entre asignaciones e intentos, transacciones e historial de registros. |
| WebRTC | Conversación entre los navegadores de la pareja. |
| Web Audio y MediaRecorder | Mezcla de las voces y grabación por fragmentos en el navegador del asesor. |
| PDF-lib | Composición del certificado de participación. |

## Un historial por pareja

Mostrar solo el último estado oculta el contexto de una repetición. En el [seguimiento](galeria/README.md#historial-de-intentos), la fila resume el intento más reciente. Al desplegarla se consultan las fechas, los estados y el registro de cada intento. El instructor mantiene la vista general y necesita una acción adicional para revisar el detalle.

## Dos roles en una misma práctica

El servidor selecciona las instrucciones del participante. El asesor recibe el protocolo y puede editar su registro durante el plazo habilitado. El usuario simulado recibe el guion de su personaje. El instructor asignado consulta el registro sin editarlo. La API aplica estas reglas al responder a cada solicitud.

[Ver casos de uso](arquitectura/README.md#casos-de-uso)

## Dos pestañas y un mismo borrador

Una escritura que sustituyera siempre el contenido anterior podría borrar una corrección reciente. Cada guardado incluye la versión leída. Dentro de una transacción, el servidor comprueba esa versión antes de aceptar la escritura.

| Acción de ejemplo | Resultado esperado |
| --- | --- |
| Dos pestañas abren la versión 3. | Ambas parten del mismo texto. |
| La primera guarda una corrección. | El servidor conserva una revisión y avanza a la versión 4. |
| La segunda intenta guardar su copia de la versión 3. | Recibe un conflicto HTTP 409. La versión 4 queda intacta. |

El asesor debe conservar sus cambios y reconciliarlos con la revisión más reciente. Esta decisión evita que una escritura desactualizada sustituya un trabajo válido.

## Grabar la conversación

La API intercambia señales de conexión. La voz viaja por WebRTC. El navegador del asesor combina el micrófono local y la señal recibida. MediaRecorder genera fragmentos de audio durante la llamada, lo que permite comenzar la transferencia antes del cierre.

Esto crea una dependencia del equipo del asesor. Una interrupción puede dejar el archivo incompleto. El servidor comprueba que estén todas las partes y valida el archivo final. La audibilidad de ambas voces sigue siendo una comprobación aparte.

[Seguir la secuencia](arquitectura/README.md#secuencia-de-una-llamada)

## Evaluar y certificar

Para valorar con la rúbrica se necesitan una llamada finalizada, una grabación disponible y un registro entregado. Cuando falta evidencia, el instructor puede documentar la incidencia, indicar pasos de recuperación y comunicar su decisión sin asignar un porcentaje automático.

La generación del certificado depende de una valoración aprobatoria publicada por el instructor y de las condiciones de acceso. La imagen de la [galería](galeria/README.md#certificado-de-participación) es una muestra del formato.

## Lecciones y evolución

- Distinguir el estado de la llamada del estado del registro ayuda a explicar por qué una pareja aún tiene trabajo pendiente.
- Una prueba de archivo válido y una prueba de conversación inteligible responden a preguntas distintas.
- La prioridad del piloto es comprobar la conversación en equipos y redes diferentes. Después se podrá medir el efecto pedagógico de señalar intervalos concretos durante la retroalimentación.

[Ver el plan de validación](validacion.md) · [Volver al caso](README.md)
