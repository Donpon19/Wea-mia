# Decisiones

## D-001 — Nombre del repositorio

- Fecha: 2026-11-13.
- Estado: confirmado.
- Decisión del dueño: «wea mia».
- Implementación: usar el repositorio existente `Donpon19/Wea-mia`.
- Fuente: respuesta del usuario y observación del repositorio privado en su navegador.

## D-002 — Enfoque del asistente

- Fecha: 2026-11-13.
- Estado: confirmado.
- Decisión del dueño: proyectos e ideas en general, con ayuda para detectar y corregir errores.
- Fuente: solicitud inicial y respuesta a la pregunta de alcance.

## D-003 — Nombres y especialidades de los asistentes

- Fecha: 2026-11-13.
- Estado: confirmado.
- Decisión del dueño: llamar «wn enojon» al asistente crítico y crear «perkin» para escribir y desarrollar ideas.
- Implementación: perfiles WN_ENOJON.md y PERKIN.md, con selección y memoria compartida en ASISTENTE.md y AGENTS.md.
- Fuente: instrucción del dueño en este chat.

## D-004 — Registro de la novela

- Fecha: 2026-12-11.
- Proyecto: novela.
- Estado: confirmado.
- Decisión del dueño: la narración se escribe en un registro neutro (ni muy formal ni muy informal); un personaje que lo requiera habla en el registro que le corresponde, y eso no se limita.
- Motivo: no indicado por el dueño.
- Alternativas relevantes: narración formal o informal en todo el texto.
- Implementación: regla «Registro y voz» en `proyectos/novela/AGENTS_NOVELA.md`; campo «Registro de habla» en cada ficha de personaje.
- Fuente: instrucción del dueño en este chat.

## D-005 — Modo de trabajo por capítulo

- Fecha: 2026-12-11.
- Proyecto: novela.
- Estado: confirmado.
- Decisión del dueño: durante las ideas, la estructura y la escritura trabaja con perkin; al escribir exactamente FIN DE CAPITULO, los otros perfiles revisan lo hecho.
- Motivo: no indicado por el dueño.
- Alternativas relevantes: revisión continua durante el capítulo.
- Implementación: sección «Modo de trabajo» en `proyectos/novela/AGENTS_NOVELA.md`.
- Fuente: instrucción del dueño en este chat.

## D-006 — Visibilidad del repositorio

- Fecha: 2026-12-11.
- Proyecto: memoria compartida.
- Estado: confirmado.
- Decisión del dueño: hacer público el repositorio `Donpon19/Wea-mia`.
- Motivo: no indicado por el dueño.
- Alternativas relevantes: mantenerlo privado.
- Implementación: visibilidad pública verificada en GitHub.
- Fuente: instrucción explícita del dueño y consulta de GitHub.

## D-007 — Dirección de género de la novela

- Fecha: 2026-12-11.
- Proyecto: novela.
- Estado: confirmado.
- Decisión del dueño: orientar la novela a fantasía, seinen, aventura, cultivación y bestias.
- Motivo: no indicado por el dueño.
- Alternativas relevantes: no indicadas.
- Implementación: registrar esta dirección en el campo «Género y subgénero» de `proyectos/novela/canon/premisa.md`; los detalles de trama y mundo siguen por definir.
- Fuente: instrucción del dueño en este chat.

## D-008 — Prioridad de fantasía y evaluación de ciencia ficción

- Fecha: 2026-12-11.
- Proyecto: novela.
- Estado: confirmado.
- Decisión del dueño: mantener la fantasía como base; considerar elementos de ciencia ficción solo si se pueden acomodar sin forzarlos.
- Motivo: conservar la dirección fantástica indicada en D-007 mientras se evalúa compatibilidad.
- Alternativas relevantes: reemplazar fantasía por ciencia ficción o imponer una mezcla de géneros.
- Implementación: mantener D-007 como dirección principal; la posible integración de ciencia ficción queda condicionada a que encaje.
- Fuente: instrucción del dueño en este chat.

## D-009 — Dirección provisional de la trama

- Fecha: 2026-12-11.
- Proyecto: novela.
- Estado: vigente por ahora; abierta a revisión.
- Decisión del dueño: seguir la ruta de los asentamientos, con una expedición que intenta abrir y mantener una ruta entre comunidades aisladas.
- Motivo: indicado al elegir «la ruta de los asentamientos» por ahora.
- Alternativas relevantes: disputa política por los vinculadores; investigación del origen de la evolución.
- Implementación: dirección provisional en proyectos/novela/canon/estructura.md; el desarrollo completo sigue en resultados/novela/propuesta_trama_y_talentos.md.
- Fuente: instrucción del dueño en este chat.

## D-010 — Categorías por color de las artes marciales

- Fecha: 2026-12-11.
- Proyecto: novela.
- Estado: confirmado parcialmente.
- Decisión del dueño: habrá cuatro niveles identificados por colores y el negro será el más fuerte; habrá muchas artes marciales, cuyos nombres y efectos se incorporarán gradualmente al escribir.
- Confirmación del 2026-12-12: los colores serán blanco, azul, rojo y negro, como escala de rareza; el negro es el más fuerte.
- Motivo: indicado por el dueño en este chat.
- Alternativas relevantes: no indicadas.
- Implementación: registrar rareza y orden de colores en proyectos/novela/canon/mundo.md. Los efectos generales por color quedan sujetos a los artes concretos.
- Fuente: instrucción del dueño en este chat.

## D-011 — Etapas y manuales de las artes marciales

- Fecha: 2026-12-12.
- Proyecto: novela.
- Estado: confirmado parcialmente.
- Decisión del dueño: cada arte marcial tendrá tres etapas —básico, medio y alto—; cuanto más alta la etapa, mayor fuerza y despliegue. Se necesita el manual del arte para iniciarse.
- Motivo: indicado por el dueño en este chat.
- Alternativas relevantes: no indicadas.
- Implementación: reglas en proyectos/novela/canon/mundo.md. La función de los manuales ajenos y el requisito de manuales para las etapas superiores siguen pendientes de precisión.
- Fuente: instrucción del dueño en este chat.

## Propuestas y elecciones de implementación

La estructura de archivos y el perfil de asistente son una implementación inicial del encargo. No implican que el dueño haya elegido un proveedor API, autorizado costos, contratado un servicio ni solicitado un bot permanente.

La privacidad fue una propuesta inicial. Después, el dueño solicitó hacer público el repositorio; la visibilidad pública se verificó en GitHub (ver D-006).

Para futuras decisiones, registrar fecha, proyecto, decisión, motivo, alternativas relevantes y fuente. Si una decisión cambia, añadir una entrada que indique a cuál reemplaza y por qué.
