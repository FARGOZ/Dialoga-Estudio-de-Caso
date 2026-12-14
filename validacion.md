[← Dialoga](README.md) · [Decisiones técnicas](decisiones.md) · [Galería](galeria/README.md)

# Validación e investigación educativa

## Evidencia técnica

| Comprobación | Alcance de la evidencia |
| --- | --- |
| Pruebas automatizadas | En la revisión documentada del piloto pasaron las 24 pruebas de la suite principal. |
| Compilación | La compilación con Node.js 24.16 generó la interfaz web y la portada. |
| Integración con MariaDB | Se ejecuta por separado sobre una base de pruebas. No se incluye en las 24 pruebas anteriores. |
| Recorrido de la interfaz | Las capturas utilizan respuestas simuladas y datos ficticios. No acreditan una llamada de campo. |
| Audio en redes distintas | Pendiente de validar con dos equipos reales y comprobar la inteligibilidad de ambas voces. |

## Una llamada de ejemplo

Imagina que eres el instructor. El criterio de esta práctica es **confirmar que el asesor entendió el motivo de la llamada**. El diálogo y los tiempos son ficticios.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/llamada-oscuro.png">
  <img src="assets/llamada-claro.png" width="100%" alt="Línea de tiempo ilustrativa. El usuario habla en el segundo 3, el asesor en el 12 y el usuario confirma en el 19.">
</picture>

> **00:03 · Usuario** — En mi factura aparecen dos cobros. Solo hice una compra el martes.
>
> **00:12 · Asesor** — ¿Me confirma que hizo una sola compra el martes y que el mismo importe figura dos veces?
>
> **00:19 · Usuario** — Exactamente. Los dos cobros son por el mismo valor.

**¿Qué fragmento usarías como evidencia de escucha activa?**

<details>
<summary><strong>00:03 · El usuario explica el problema</strong></summary>

Aquí se identifica el motivo de la llamada. Para valorar cómo escuchó el asesor, hace falta oír su respuesta.

</details>

<details>
<summary><strong>00:12 y 00:19 · El asesor reformula y el usuario confirma</strong></summary>

Es el fragmento más útil. El asesor recupera la fecha y el número de compras, pregunta por el importe y obtiene confirmación. Esta evidencia permite valorar la comprensión del caso. La resolución del cobro requeriría otra evidencia.

</details>

[Ver cómo se registra la observación](galeria/README.md#evaluación-del-instructor)

## Pregunta de investigación

¿Cambia la proporción de asesores que reformulan el motivo de consulta y obtienen confirmación después de recibir retroalimentación sobre un fragmento concreto de su llamada?

### Diseño propuesto

1. Realizar una primera práctica por pareja y anotar dos conductas observables. El asesor reformula el motivo de consulta y obtiene confirmación del usuario.
2. Revisar con el instructor un intervalo de la llamada y acordar una mejora concreta.
3. Realizar una segunda práctica de dificultad comparable con el mismo aprendiz como asesor y la misma rúbrica.
4. Comparar ambas rondas en las parejas con evidencia completa. Informar por separado cuántas se excluyeron por interrupciones o problemas de audio.

**Indicador por ronda** · Porcentaje de asesores que cumplen ambas condiciones entre los asesores con evidencia comparable en las dos prácticas. La diferencia entre los porcentajes se expresa en puntos porcentuales.

**Límite** · El ejercicio permitiría describir cambios observados. Para atribuirlos a la retroalimentación habría que considerar otras explicaciones, como el aprendizaje por repetición. Esta propuesta todavía no tiene resultados de campo.

## Próxima verificación de campo

En una práctica autorizada con un caso ficticio, comprobar la entrada y la salida de audio en cada equipo, confirmar la conversación bidireccional y escuchar la grabación final. Revisar que la evidencia quede vinculada al intento correcto y que una interrupción permita documentar la recuperación.

[Ver el recorrido de los participantes](galeria/README.md) · [Volver al caso](README.md)
