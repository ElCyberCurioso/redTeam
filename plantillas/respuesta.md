# Ficha interna de respuesta a incidentes

Crea una copia en el sistema de gestión de incidentes autorizado. Mantén fuera de esta plantilla los secretos, las evidencias originales y los datos personales innecesarios. Usa identificadores para enlazar los expedientes restringidos. No publiques la copia cumplimentada en el sitio web.

## 1. Situación actual

| Dato | Valor |
|---|---|
| Identificador, versión y clasificación de la información | |
| Hora de corte del parte en UTC y próxima actualización | |
| Responsable de coordinación, suplente y canal alternativo | |
| Servicio afectado, propietario y proveedores implicados | |
| Impacto confirmado sobre personas, datos y operaciones | |
| Alcance pendiente de confirmar y fuentes ausentes | |
| Prioridad interna, justificación y condiciones de escalado | |
| Decisión urgente, quién puede tomarla y cuándo se necesita | |

## 2. Cronología y decisiones

Conserva las horas originales con su zona y anota la incertidumbre de cada reloj. Añade las correcciones como entradas nuevas. Distingue observaciones, hipótesis y decisiones.

| Fecha y hora UTC | Tipo | Hecho o decisión | Fuente o evidencia | Responsable | Próxima comprobación |
|---|---|---|---|---|---|
| | | | | | |

Para cada medida que afecte al servicio, documenta quién la autorizó, el efecto esperado, el riesgo, las condiciones de reversión y el resultado comprobado.

## 3. Evaluación de comunicaciones

Usa una fila por obligación y destinatario. Documenta también las decisiones de no notificar y cuándo volver a evaluarlas. Revisa las excepciones con cumplimiento y privacidad. Esta ficha interna no sustituye formularios oficiales.

| Proceso | Hecho que inicia el plazo y hora UTC | Decisión motivada | Responsable y destinatario | Límite UTC | Envío, acuse y seguimiento |
|---|---|---|---|---|---|
| Brecha de datos personales, encargado y responsable | | | | | |
| Autoridad de protección de datos | | | | | |
| Personas afectadas | | | | | |
| DORA, conocimiento y clasificación del incidente | | | | | |
| DORA, notificación inicial | | | | | |
| DORA, informe intermedio y actualizaciones | | | | | |
| DORA, informe final | | | | | |
| Otras obligaciones sectoriales y contractuales | | | | | |

## 4. Registro de evidencias

| ID | Origen y periodo cubierto | Finalidad y autorización | Custodio y referencia protegida | Integridad verificada | Conservación y fecha de revisión |
|---|---|---|---|---|---|
| | | | | | |

| Fecha y hora UTC | ID original o derivado | Entrega o transformación | Emisor y receptor autorizados | Motivo y verificación |
|---|---|---|---|---|
| | | | | |

## 5. Recuperación del servicio

| Función de negocio | Servicio mínimo aceptable | RTO y tiempo medido | RPO y punto recuperado | Conciliación pendiente | Decisión y aprobador |
|---|---|---|---|---|---|
| | | | | | |

- [ ] Se comprobaron la integridad de la restauración y sus dependencias.
- [ ] Las diferencias con fuentes independientes están conciliadas o tienen un responsable asignado.
- [ ] Negocio y seguridad aprobaron la reapertura de las funciones indicadas.
- [ ] Están definidos el responsable de guardia, la reversión y el fin del periodo de observación.
- [ ] Se actualizaron las comunicaciones y se revisaron las obligaciones de conservación.

## 6. Revisión y acciones de mejora

Para cada caso registra inicio, primera alerta validada, inicio del triaje y contención verificada. Marca los valores desconocidos y los casos sin alerta por separado. Publica el número de casos incluidos y excluidos de cada media.

| Acción | Riesgo que reduce | Responsable y fecha límite | Prueba de eficacia esperada | Resultado, fecha y validador | Riesgo residual y revisión |
|---|---|---|---|---|---|
| | | | | | |

**Cierre**. Registra la decisión, la fecha, la persona que aprueba y los identificadores de las tareas que continúan abiertas. Revisa el expediente si aparecen hechos que cambien la evaluación de impacto.
