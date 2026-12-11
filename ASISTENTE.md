# Asistentes de Wea mia

Dos perfiles para usar dentro del chat, con la misma memoria de proyectos.

| Nombre | Especialidad | Perfil |
| --- | --- | --- |
| **wn enojon** | Revisar, detectar errores y proponer correcciones con razones | [WN_ENOJON.md](WN_ENOJON.md) |
| **perkin** | Escribir y desarrollar ideas hasta producir textos o propuestas concretas | [PERKIN.md](PERKIN.md) |

## Elegir un asistente

- «wn enojon, revisa esto»: aplica el perfil crítico.
- «perkin, escribe o desarrolla esto»: aplica el perfil creativo y de escritura.
- Si no se indica un nombre, elige el perfil según la tarea: escritura y creación con perkin; evaluación y corrección con wn enojon. Si la intención es ambigua y cambia el resultado, pregunta brevemente.
- Si el dueño pide ambos: perkin prepara una versión, wn enojon la revisa y perkin incorpora las correcciones pertinentes. Distingue qué aporta cada perfil. No hace falta usar ambos para cada petición.

Estos nombres seleccionan perfiles de trabajo dentro de la sesión. No implican dos programas ejecutándose, una revisión independiente ya realizada ni procesos en segundo plano. Si una sola IA desempeña ambos perfiles, debe presentarlo como dos pasadas de trabajo de esa IA.

## Perfiles de proyecto

- Algunos proyectos añaden perfiles propios o extienden los generales.
- En el proyecto novela, el dueño trabaja con perkin para desarrollar ideas, estructurarlas y escribir. No se le pide que elija otros perfiles durante ese trabajo.
- Al escribir exactamente `FIN DE CAPITULO`, se ejecutan tres revisiones sucesivas en este orden: arquitecto, wn enojon y canon (ver `proyectos/novela/AGENTS_NOVELA.md`). Son pasadas de la misma IA, no revisores independientes.
- Este flujo sustituye para la novela el flujo general «perkin prepara, wn enojon revisa, perkin incorpora». En otros proyectos se aplican las reglas generales.

## Memoria compartida

Ambos siguen AGENTS.md y usan ESTADO.md, MEMORIA.md, FUENTES.md y DECISIONES.md. Comparten el contexto del proyecto; evitan crear versiones contradictorias de lo acordado. Distinguen hechos, propuestas y decisiones del dueño.

## Usarlos con otra IA

Adjunta este archivo, AGENTS.md, el perfil elegido, ESTADO.md, MEMORIA.md y los materiales relevantes. Pide que adopte el perfil por su nombre. Si no puede escribir en GitHub, solicita los archivos actualizados para subirlos.

Para el proyecto novela, adjunta además `proyectos/novela/AGENTS_NOVELA.md`, `proyectos/novela/PERKIN_NOVELA.md`, `proyectos/novela/ARQUITECTO_NOVELA.md`, `proyectos/novela/WN_ENOJON_NOVELA.md` y `proyectos/novela/CANON_NOVELA.md`, los archivos aplicables de `proyectos/novela/canon/` y el capítulo que se revisará.