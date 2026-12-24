<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/portada-oscuro.png">
  <img src="assets/portada-claro.png" width="100%" alt="Dialoga · Simulador académico de atención telefónica. Auriculares y globos de conversación.">
</picture>

<h1 align="center">¿Qué puede evaluar el instructor si se corta la llamada?</h1>

<p align="center">En Dialoga, dos aprendices practican cómo atender por teléfono una consulta por un cobro duplicado. El primer intento se interrumpe y el segundo termina con un registro entregado. Este caso sigue a la pareja desde la preparación hasta la evaluación.</p>

<p align="center"><a href="https://dialoga.cfmasoft.com/">Sitio público</a> &nbsp; · &nbsp; <a href="galeria/README.md">16 imágenes</a> &nbsp; · &nbsp; <a href="arquitectura/README.md">7 diagramas</a> &nbsp; · &nbsp; <a href="decisiones.md">Decisiones técnicas</a> &nbsp; · &nbsp; <a href="validacion.md">Pruebas e investigación</a></p>

![El instructor expande el historial de Laura y Daniel. Un intento se interrumpió y el otro se entregó.](galeria/historial.png)

*Vista del instructor con datos ficticios. La primera fila muestra los dos intentos de la misma pareja.*

**Mi aporte** · Como desarrollador Full Stack, rediseñé la vista de seguimiento para que el instructor pudiera identificar a cada pareja y revisar sus intentos. Mejoré el catálogo de rúbricas e implementé la generación de certificados de participación para prácticas aprobadas.

**Alcance** · Este repositorio documenta un piloto de formación profesional. El código fuente del simulador es privado. El [sitio público](https://dialoga.cfmasoft.com/#como-funciona) explica la práctica. El espacio de trabajo requiere iniciar sesión. Las capturas de esta ficha proceden de la aplicación ejecutada en un entorno local de demostración.

## Del trazo al código

El asesor recibe un protocolo de atención. Su compañero interpreta al usuario y recibe el guion del caso. El instructor necesita saber qué evidencia pertenece a cada intento y qué le falta para evaluarlo.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/boceto-oscuro.png">
  <img src="assets/boceto-claro.png" width="100%" alt="Dos roles, una llamada y una evaluación del instructor.">
</picture>

### Antes de hablar

El aprendiz revisa su función y prueba los auriculares. La sala indica quién es su compañero y pide consentimiento para grabar. En esta captura todavía no se ha establecido la llamada.

![Sala del asesor antes de entrar, con el nombre ficticio de su pareja y la opción de consentimiento.](galeria/sala.png)

[Ver la preparación del audio](galeria/README.md#prueba-de-auriculares) · [Ver la experiencia móvil](galeria/README.md#vista-móvil)

### Atender desde el celular

Al abrir un intento disponible, el usuario simulado ve la tarjeta **Atiende la llamada desde tu celular** en la esquina inferior derecha. El código QR permanece visible al desplazarse para consultar el guion. El aprendiz lo escanea con la cámara del celular, ingresa con su cuenta de Dialoga, acepta la grabación y pulsa **Contestar** para hablar y escuchar desde el teléfono en el mismo intento.

<p align="center">
  <img src="assets/llamada-desde-el-celular.png" width="67%" alt="Sala de llamada de Dialoga con el código QR para atender desde el celular.">
  <img src="assets/llamada-en-curso-celular.png" width="30%" alt="Llamada en curso en el celular, con un cronómetro y los botones Silenciar y Colgar.">
</p>

*Sala de llamada en el computador y llamada en curso en el celular después de escanear el QR. Capturas de una práctica local con cuentas ficticias.*

### Cuando la evidencia está incompleta

Tras la interrupción, el instructor consulta qué falta, deja una observación e indica cómo repetir el ejercicio. La ruta de recuperación permite documentar el incidente sin convertirlo automáticamente en una calificación de cero.

![El instructor comprueba la llamada, el audio y el registro antes de redactar una actividad de recuperación.](galeria/recuperacion.png)

### Cuando la pareja completa el ejercicio

En el segundo intento, el asesor confirma el importe, la fecha y el número de compras. El instructor revisa el registro, selecciona un nivel de la rúbrica y señala el intervalo que respalda su observación.

![Ejemplo de evaluación de escucha activa con un intervalo del segundo 12 al 19 y una observación del instructor.](galeria/evaluacion.png)

[Consultar el registro](galeria/README.md#registro-de-atención) · [Revisar la rúbrica](galeria/README.md#catálogo-de-rúbricas) · [Ver el certificado de muestra](galeria/README.md#certificado-de-participación)

## Arquitectura

Los navegadores de los aprendices intercambian la voz por WebRTC. La API en Node.js y Express coordina la conexión y recibe los fragmentos de la grabación. MariaDB conserva el seguimiento académico. El audio se guarda por separado en almacenamiento privado.

![Aplicación React en dos navegadores, canal de voz WebRTC, API, MariaDB y almacenamiento de audio privado.](arquitectura/contenedores.svg)

[Explorar los siete diagramas](arquitectura/README.md) · [Seguir una llamada paso a paso](arquitectura/README.md#secuencia-de-una-llamada)

## Una decisión técnica

**¿Qué pasa si dos pestañas guardan el mismo borrador?** La API comprueba la versión recibida antes de escribir. Cuando otra pestaña ya guardó una versión más reciente, el servidor responde con `409 Conflict`. El asesor puede revisar sus cambios antes de volver a guardar.

[Leer las decisiones sobre acceso, grabación, concurrencia y evaluación](decisiones.md)

## Validación del piloto

La revisión documentada superó **24 pruebas automatizadas** y la compilación. Falta verificar la grabación de ambas voces entre dos equipos en redes distintas. Los datos de esta demostración son ficticios y no representan resultados del piloto.

**Pregunta de investigación** · ¿Cambia la manera en que el asesor confirma el motivo de consulta después de revisar con su instructor un fragmento de la llamada?

[Evaluar el diálogo de ejemplo y consultar el plan de medición](validacion.md)

---

<p align="center">
  <a href="https://github.com/FARGOZ"><img src="assets/fargoz.jpg" width="72" height="72" alt="Firma de FARGOZ"></a>
</p>
<p align="center">
  <strong>Farley Giovanni González Londoño</strong><br>
  Ingeniería de sistemas y diseño gráfico · Colombia<br>
  <a href="https://github.com/FARGOZ">GitHub</a> &nbsp; · &nbsp; <a href="https://www.linkedin.com/in/fargoz/">LinkedIn</a> &nbsp; · &nbsp; <a href="https://www.behance.net/FARGOZ">Behance</a>
</p>
