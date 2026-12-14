[← Dialoga](../README.md) · [Galería](../galeria/README.md) · [Decisiones técnicas](../decisiones.md)

# Arquitectura de Dialoga

Estas siete vistas explican cómo se distingue cada intento y cómo se conserva la evidencia. Los modelos se limitan al recorrido académico del piloto.

[Contexto](#contexto-del-sistema) · [Contenedores](#contenedores-de-software) · [Roles](#casos-de-uso) · [Secuencia](#secuencia-de-una-llamada) · [Estados](#estados-del-intento) · [Datos](#modelo-conceptual-de-datos) · [Despliegue](#despliegue-del-piloto)

## Contexto del sistema

El instructor organiza la actividad. La pareja comparte una práctica con tareas distintas. El asesor registra lo ocurrido y el usuario simulado sigue el guion reservado.

![Vista C4 de Dialoga y sus tres roles académicos.](contexto.svg)

## Contenedores de software

La interfaz React corre en los navegadores. Las solicitudes HTTPS a Express coordinan el intercambio de señales y los permisos. La conversación utiliza WebRTC. El navegador del asesor combina ambas voces y envía la grabación por partes.

![Navegadores conectados mediante WebRTC y una API que separa los datos académicos de los archivos de audio.](contenedores.svg)

## Casos de uso

El instructor asigna parejas, revisa los intentos y publica valoraciones. Los dos aprendices participan en la llamada. El asesor redacta el registro y el usuario simulado accede a su propio guion. Se representan los casos principales de esta actividad.

![Diagrama de casos de uso UML para instructor, asesor y usuario simulado.](roles.svg)

## Secuencia de una llamada

El diagrama resume un intento satisfactorio. Tras el consentimiento, los navegadores negocian la conexión a través de la API. El asesor envía los fragmentos mientras transcurre la conversación. Al cierre, el servidor comprueba el archivo antes de habilitar su consulta. La validación del archivo por sí sola no confirma que ambas voces se entiendan.

![Secuencia UML de consentimiento, conexión, audio, carga, cierre y consulta posterior.](secuencia.svg)

## Estados del intento

La llamada puede interrumpirse antes de terminar. Si el plazo y el límite de repeticiones lo permiten, la pareja crea un nuevo intento. El anterior permanece en su historial. La entrega del registro y la publicación de la valoración tienen sus propios estados.

![Ciclo del intento desde la preparación hasta el cierre o la interrupción.](estados.svg)

## Modelo conceptual de datos

Una actividad agrupa asignaciones por pareja. Cada asignación conserva la versión del escenario y de la rúbrica. Al crear un intento se prepara su registro. Puede quedar sin grabación final y admitir distintas valoraciones. El modelo omite tablas auxiliares y datos de identidad.

![Modelo conceptual con actividad, asignación, intento, registro, grabación y valoración.](datos.svg)

## Despliegue del piloto

El navegador solicita la interfaz compilada y se comunica con la API por HTTPS. El proceso de Node.js sirve la aplicación y consulta la base de datos y el almacenamiento privado. El diagrama agrupa servicios por responsabilidad y omite ubicaciones, credenciales y configuración operativa.

![Esquema lógico de acceso web al servidor, a MariaDB y al almacenamiento privado.](despliegue.svg)

[Revisar las decisiones técnicas](../decisiones.md) · [Volver al caso](../README.md)
