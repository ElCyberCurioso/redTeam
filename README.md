# Red Team Field Manual

Manual web en español para equipos de seguridad y responsables de servicio. Incluye 26 secciones de consulta, búsqueda con **Ctrl + K**, tema claro y oscuro y una [ficha de respuesta a incidentes](plantillas/respuesta.md) reutilizable. Funciona sin compilación ni servidor de aplicaciones.

**Uso exclusivo autorizado.** Trabaja con autorización escrita, alcance y exclusiones documentados. Usa datos ficticios en la interfaz. Ante indicios de un incidente real, detén la actividad relacionada y activa el procedimiento de respuesta de la organización.

## Rutas de lectura

| Necesidad | Secciones |
|---|---|
| Distinguir una evaluación interna de una obligación regulatoria | [01 · Fundamentos, DORA y TIBER-ES](index.html#sec-fundamentos) |
| Revisar la detección y mitigación de las 15 tácticas de ATT&CK Enterprise | [03 · Matriz interactiva v20.1](index.html#sec-mitre) y [21 · Preguntas de revisión defensiva](index.html#sub-attack) |
| Medir detección y contención sin perder de vista los casos sin datos | [20 · Informes y métricas del SOC](index.html#sec-reporting) |
| Revisar controles de identidad, sistemas, nube y proveedores | [21 · Controles](index.html#sec-controles) |
| Coordinar una incidencia y evaluar comunicaciones | [22 · Respuesta](index.html#sec-incidentes) y [23 · RGPD y DORA](index.html#sec-notificaciones) |
| Documentar custodia, recuperación y cierre | [24 · Evidencias](index.html#sec-evidencias) y [25 · Continuidad](index.html#sec-recuperacion) |
| Verificar legislación, guías y fechas de referencia | [26 · Fuentes y versiones](index.html#sec-fuentes) |

Las secciones 02 y 04 a 19 conservan el material de campo, las utilidades y las listas del manual original. La división en once fases es una convención editorial. Las estimaciones de ruido dependen del entorno.

## Alcance de la revisión del 14 de diciembre de 2026

Se revisaron los fundamentos, la normativa de la UE y las referencias para España, las métricas, la privacidad y los contenidos defensivos. El capítulo de fuentes enlaza los textos oficiales junto con las recomendaciones técnicas. Los casos de pagos y las convenciones de medición son ejemplos ficticios. Confirma la aplicabilidad de cada obligación con el equipo de cumplimiento.

La matriz incluye las 15 tácticas de [MITRE ATT&CK Enterprise v20.1](https://attack.mitre.org/tactics/enterprise/). Cada ficha ilustra una técnica con fuentes de datos, medidas de detección y mitigación y enlaces a las referencias de MITRE. Las recomendaciones en español son editoriales. La cobertura de una técnica no implica la de toda la táctica.

Usa **Ctrl + K** para abrir una ficha por nombre o identificador de táctica, técnica, estrategia de detección o mitigación. Por ejemplo, busca `TA0112` o `DET0497` para consultar la ficha de deterioro de las defensas. La sección 21 añade preguntas para la revisión de controles. Los comandos, las herramientas y las estimaciones operativas originales quedan fuera de la verificación de vigencia.

## Uso local y privacidad

Abre [index.html](index.html) en un navegador moderno. El contenido y los estilos residen en el proyecto. El navegador intenta cargar tipografías de Google Fonts y usa fuentes del sistema si no hay conexión. Los enlaces a fuentes externas requieren conexión.

- La aplicación utiliza `localStorage` para el tema, las casillas de progreso y seis variables de ejemplo. Estos datos pueden persistir en el dispositivo. La interfaz interactiva requiere que el navegador permita el almacenamiento local.
- `PASS` y `HASH` tienen marcadores fijos. Al cargar una configuración anterior válida, la aplicación intenta retirar ambos campos del registro `rt_field_vars` de ese origen y perfil. Las copias en otros navegadores o ubicaciones permanecen fuera de su alcance.
- Evita introducir secretos, tokens reales o datos de terceros. La lectura del contenido de un JWT no acredita su autenticidad. Si ya se expuso un secreto, sigue el procedimiento de revocación o rotación de la organización.
- Guarda las fichas cumplimentadas y los expedientes en el sistema interno autorizado, fuera de la carpeta web.

## Archivos y mantenimiento

| Ruta | Función |
|---|---|
| `index.html` | Contenido, navegación, referencias y diálogos. |
| `css/styles.css` | Estilos, temas, adaptación a pantallas pequeñas e impresión. |
| `js/data.js` | Fichas defensivas de ATT&CK Enterprise v20.1, catálogos y listas de comprobación. |
| `js/app.js` | Navegación, búsqueda, preferencias y componentes interactivos. |
| `plantillas/respuesta.md` | Ficha vacía de decisiones, comunicaciones, custodia, continuidad y seguimiento. |
| `.nojekyll` | Archivo auxiliar para alojamiento estático en GitHub Pages. |

Al actualizar contenido, conserva los identificadores enlazados, sincroniza el índice y el recuento de secciones y deja constancia de la versión y fecha de las fuentes. Revisa las referencias cuando cambien las normas o los catálogos. Para comprobar la sintaxis de JavaScript con Node.js, ejecuta `node --check js/app.js` y `node --check js/data.js` desde la carpeta del proyecto.

