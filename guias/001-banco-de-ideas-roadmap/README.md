# Ama Lab AI Toolkit · Recurso 001

## Roadmap + Banco de ideas + Backlog + Artifact Review

**Recurso gratuito · v1.2 · Español**  
Creado por Amarilis Ocasio · Ama Lab · _Ama lo explica_

Una metodología de trabajo con inteligencia artificial para organizar ideas, mantener el enfoque y revisar decisiones sin interrumpir tu proyecto. Úsala para páginas web, aplicaciones, diseño, campañas, estudios o cualquier proyecto profesional.

### Los cuatro pilares del sistema

1. **Roadmap:** fases, prioridades y criterios de aceptación.
2. **Banco de ideas:** registra propuestas sin interrumpir la tarea activa. Conserva el archivo `DEATHNOTE.md` y el comando `DEATHNOTE:` del Toolkit.
3. **Backlog:** Claude evalúa, tú apruebas para planificación; la implementación requiere autorización correspondiente.
4. **Artifact Review:** evalúa alternativas, registra comentarios y conserva la decisión humana.

### Empieza aquí

1. [Lee o descarga la guía PDF (11 páginas)](guia.pdf).
2. [Copia el prompt maestro para Claude](CLAUDE.md).
3. Usa las [plantillas editables](docs/development/). Si estás leyendo este documento en GitHub, también puedes [descargar el kit completo en ZIP](ama-lab-toolkit-001.zip).
4. [Consulta el ejemplo ficticio](examples/ejemplo.md) para entender cómo capturar una idea, evaluarla y aprobarla para planificación.

### Cómo instalarlo

**Claude Code:** descomprime el kit en una carpeta temporal. Copia o integra `CLAUDE.md` en la raíz de tu propio proyecto y conserva tus instrucciones existentes. Copia `docs/development/` respetando los archivos que ya tengas. Pídele a Claude que audite el proyecto y proponga el roadmap antes de cambiar código.

**Claude u otro asistente de IA:** pega las instrucciones del prompt maestro en tu conversación o proyecto. Guarda los registros Markdown en una carpeta a la que tengas acceso; sincronízalos manualmente si el asistente no puede escribir archivos. Usa Artifacts si está disponible, y copia los comentarios al chat si no existe conexión con el panel.

### Comandos rápidos

Escribe estas instrucciones en el chat de Claude Code tras integrar `CLAUDE.md`. Son convenciones del Toolkit, no comandos nativos, comandos con barra ni comandos de terminal.

| Comando | Qué hace |
|---|---|
| AUDIT | Audita el estado real del proyecto. |
| DEATHNOTE: [idea] | Registra la idea en el Banco de ideas; no la ejecuta. |
| ROADMAP | Muestra el orden de trabajo. |
| STATUS | Informa del progreso comprobado. |
| SPRINT | Muestra la tarea activa y su objetivo. |
| REVIEW IDEAS | Revisa ideas, estados y prioridades. |
| Muestra BACKLOG.md sin modificar el sprint. | Consulta las tareas sin alterar el trabajo aprobado. |
| ARTIFACT REVIEW | Presenta el panel de revisión. |
| COMMENT IDEA-001: [comentario] | Solicita evaluación y registra el intercambio. |
| APPROVE IDEA IDEA-001 | Autoriza planificación, no implementación. |
| REPLAN | Propone cambios para aprobación. |
| BUG: [descripción] | Registra un error y su severidad. |
| CONTINUAR | Retoma la tarea activa. |
| CHECKPOINT | Documenta estado y evidencia. |
| HANDOFF | Documenta continuidad y próximos pasos. |

El PDF incluye una fotografía del prototipo real y una maqueta ilustrativa. Este recurso es una metodología y un conjunto de plantillas, no una integración que sincronice automáticamente comentarios con Claude. Adapta los permisos y funciones al entorno que uses.

Sigue aprendiendo con [Ama en Instagram](https://instagram.com/amarilisocasio_) y [YouTube](https://www.youtube.com/@soyamarilisocasio).
