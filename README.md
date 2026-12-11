# Wea mia

Memoria de proyectos e ideas, compartida entre su dueño y las IA con las que trabaja.

Repositorio: https://github.com/Donpon19/Wea-mia

## Empezar

1. Trabaja con una IA que pueda leer este repositorio público, o adjunta los archivos de contexto a tu chat.
2. Pídele: **«Lee AGENTS.md, ESTADO.md y MEMORIA.md y continuemos desde el próximo paso»**.
3. Sube un archivo o explica tu idea. Para archivarlo puedes decir: **«Guarda esto en Wea-mia y actualiza el estado»**.
4. Antes de cambiar de chat o de IA, pide: **«Guarda el avance y prepara el traspaso»**.

Una IA necesita acceso de lectura para recuperar contexto y de escritura para guardarlo. Aunque el repositorio sea público, una URL no concede permisos de escritura.

## Tus asistentes

- **[wn enojon](WN_ENOJON.md):** revisa ideas y textos, detecta errores y propone correcciones explicando sus razones. Ejemplo: «wn enojon, revisa este plan».
- **[perkin](PERKIN.md):** escribe textos y desarrolla ideas hasta convertirlas en propuestas o borradores concretos. Ejemplo: «perkin, desarrolla esta idea y escribe una primera versión».

Puedes pedir: «perkin crea un borrador, wn enojon lo revisa y perkin lo mejora». Son perfiles de trabajo dentro del chat y comparten la memoria del proyecto. [Cómo elegirlos](ASISTENTE.md).

- **Proyecto novela:** trabaja con perkin para desarrollar ideas, estructurarlas y escribir. Al escribir FIN DE CAPITULO se ejecutan, en orden, las revisiones de arquitecto, wn enojon y canon. Las extensiones están en `proyectos/novela/`.

## Qué contiene

| Archivo | Para qué sirve |
| --- | --- |
| [AGENTS.md](AGENTS.md) | Instrucciones del asistente y del guardado |
| [ASISTENTE.md](ASISTENTE.md) | Selección de perfiles y trabajo compartido |
| [WN_ENOJON.md](WN_ENOJON.md) | Perfil crítico: wn enojon |
| [PERKIN.md](PERKIN.md) | Escritura y desarrollo de ideas: perkin |
| [ESTADO.md](ESTADO.md) | Trabajo actual, pendientes y siguiente paso |
| [MEMORIA.md](MEMORIA.md) | Preferencias y contexto estable confirmado |
| [FUENTES.md](FUENTES.md) | Índice de archivos originales y referencias |
| [DECISIONES.md](DECISIONES.md) | Decisiones, motivos y cambios posteriores |
| [SESIONES.md](SESIONES.md) | Resúmenes breves de cada sesión de trabajo |
| [CONTINUAR_CON_OTRA_IA.md](CONTINUAR_CON_OTRA_IA.md) | Mensaje listo para retomar con otra IA |
| [PLANTILLA_PROYECTO.md](PLANTILLA_PROYECTO.md) | Base para registrar un proyecto nuevo |

## Cómo se guarda

Al trabajar en este repositorio, el asistente conserva los materiales del proyecto, actualiza el contexto relevante y registra el cambio en GitHub cuando tiene herramientas y permisos. Debe indicar qué archivos guardó y el enlace al commit. Si solo creó una copia local, debe decirlo.

Los originales se conservarán en `archivos/<proyecto>/`, los proyectos en `proyectos/<nombre>.md` y los resultados en `resultados/<proyecto>/`. Estas carpetas se crean cuando haya contenido real. Cada archivo recibido tendrá una entrada en FUENTES.md. Las versiones nuevas se guardan con nombres distintos o mediante el historial de Git, sin confundir el original con una corrección.

## Alcance real

Esta es una memoria en archivos y una configuración de asistente para usar dentro de un chat. No es un servicio que se ejecute solo ni un bot conectado permanentemente. Crear el repositorio no copia automáticamente todos los mensajes, adjuntos ni conversaciones de otras IA. El guardado ocurre cuando la IA trabaja con acceso al repositorio o cuando tú subes los archivos.

En Codex, AGENTS.md aporta instrucciones al trabajar dentro del repositorio. En otras IA, pide explícitamente que lo lean o adjunta su contenido junto con el estado. Los resúmenes sirven para recuperar decisiones y pendientes; no equivalen a conservar una conversación completa.

Referencia de OpenAI Docs consultada al crear esta estructura: [instrucciones de proyecto con AGENTS.md](https://learn.chatgpt.com/docs/agent-configuration/agents-md).

## Cuidado de los materiales

El repositorio es público: cualquiera puede leer sus archivos y su historial. No guardes contraseñas, tokens, claves API ni datos personales sensibles. No cambies la visibilidad ni des acceso a otras personas o aplicaciones sin autorización del dueño.
