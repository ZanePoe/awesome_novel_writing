🌐 [English](../../README.md) · [简体中文](../zh/README.md) · **Español** · [हिन्दी](../hi/README.md) · [Français](../fr/README.md)

# awesome_novel_writing

**Colección de proyectos de escritura de novelas con IA, agentes de ficción larga, skills de escritura, revisión de estilo y adaptación de guiones.**

Curated AI novel-writing apps, long-form fiction agents, writing skills, revision tools, and screenplay workflows — with evidence-linked descriptions and reproducible GitHub maintenance rankings.

Desde la idea, la ambientación y el esquema hasta los capítulos, la comprobación de continuidad, la revisión y la adaptación: busca la herramienta según la fase real de creación. El foco de la selección son proyectos cuya implementación puede revisarse en GitHub, y se señalan expresamente las licencias pendientes de verificación y las condiciones adicionales.

[Categorías](#categorías) · [Tabla de proyectos](docs/projects.md) · [Vistas de ranking](docs/rankings.md) · [Metodología](docs/methodology.md) · [Registro de búsqueda](docs/research.md) · [Contribuir](CONTRIBUTING.md)

```mermaid
flowchart LR
    A[Idea / mundo / personajes] --> B[Esquema / plan de capítulos]
    B --> C[Escritura de capítulos]
    C --> D[Hechos / presagios / continuidad]
    D --> E[Revisión de estilo / lectura humana]
    E --> C
    E --> F[Adaptación de guion / narración audiovisual]
```

El diagrama traza una ruta de selección; cada proyecto cubre un alcance distinto. La primera versión es un punto de partida curado y no afirma agotar todos los proyectos; las estrellas y la actividad de desarrollo no equivalen a la calidad de las obras.

## Ir a una categoría

[Aplicaciones de escritura de novelas y entornos de creación](#aplicaciones-de-escritura-de-novelas-y-entornos-de-creación) · [Agentes de escritura automática y motores de creación](#agentes-de-escritura-automática-y-motores-de-creación) · [Skills y marcos de método para novela larga](#skills-y-marcos-de-método-para-novela-larga) · [Extracción de estilo y modelado de voz](#extracción-de-estilo-y-modelado-de-voz) · [Revisión de estilo, desplantillado y control de calidad](#revisión-de-estilo-desplantillado-y-control-de-calidad) · [Guiones, adaptación de drama corto y narración audiovisual](#guiones-adaptación-de-drama-corto-y-narración-audiovisual) · [Herramientas de evaluación de escritura creativa](#herramientas-de-evaluación-de-escritura-creativa)

## Inclusiones actuales

**68 proyectos, que cubren los 14 proyectos de referencia deduplicados.** Verificación funcional: 2027-01-02; instantánea de métricas: `2027-01-02T09:16:19+00:00` (UTC).

Dentro de cada categoría se agrupa primero por estado de mantenimiento y luego se ordena combinando estrellas (40%), actividad de commits a 90 días (35%) y último commit de la rama predeterminada (25%). Los proyectos archivados van al final. **La puntuación de mantenimiento no mide la calidad de la novela, el nivel literario ni la tasa de éxito de generar un libro completo con un clic.**

## Categorías

`★` marca los proyectos de referencia aportados por el usuario. Cada entrada tiene una sola categoría principal; software, skills, marcos de método y herramientas de evaluación se comparan por separado. Las descripciones de funciones provienen de la documentación pública; no se instaló ni ejecutó ningún proyecto de terceros.

| Categoría | Cantidad | Proyectos mejor posicionados |
| --- | --- | --- |
| Aplicaciones de escritura de novelas y entornos de creación | 19 | Shutong Pagekin, Biz Novel Studio, novelWriter |
| Agentes de escritura automática y motores de creación | 7 | InkOS, Openwrite, Fibb |
| Skills y marcos de método para novela larga | 12 | Oh Story, chinese-novelist, webnovel-writer |
| Extracción de estilo y modelado de voz | 6 | xin-skills Bloqueo de Estilo, Writing Voice Skill, WriterDNA |
| Revisión de estilo, desplantillado y control de calidad | 13 | DeepSeek Harness Prose Standard, Humanizer, avoid-ai-writing |
| Guiones, adaptación de drama corto y narración audiovisual | 10 | Toonflow, drama-skills, shuohao-skills |
| Herramientas de evaluación de escritura creativa | 1 | Longform Writing Bench |

### Aplicaciones de escritura de novelas y entornos de creación

| Proyecto | Para qué sirve | Forma | Stars | Commits 90 días | Último commit UTC | Puntuación de mantenimiento | Licencia |
| --- | --- | --- | --- | --- | --- | --- | --- |
| [Shutong Pagekin](https://github.com/EthanYoQ/Pagekin) ★ | Entorno de creación para novela larga que va de la ambientación y el plan de capítulos al texto, la lectura crítica y la revisión. | Aplicación de escritorio | 4,208 | 8,272 | 2027-01-02 | 89.0 | GPL-3.0 |
| [Biz Novel Studio](https://github.com/ExplosiveCoderflome/AI-Novel-Writing-Assistant) ★ · Atención de licencia | Organiza la producción de una novela completa alrededor del mundo, los personajes, la escritura capítulo a capítulo y la comprobación. | Escritorio / entorno autoalojado | 3,994 | 1,590 | 2027-01-01 | 88.6 | AGPL-3.0 + condiciones comerciales adicionales |
| [novelWriter](https://github.com/saga-soft/novelWriter) | Editor local en texto plano para novelas largas que combina sintaxis tipo Markdown y etiquetas ligeras de metadatos para organizar escenas y referencias cruzadas. | App de escritorio (texto plano tipo Markdown) | 3,309 | 416 | 2026-12-31 | 86.7 | GPL-3.0 |
| [Reveric](https://github.com/looplj/reveric) ★ · Atención de licencia | Entorno de creación de escritorio que enlaza novela larga, adaptación de guion, guion gráfico, mesa de dirección 3D y edición mediante agentes. | Entorno de creación de escritorio local-first | 1,298 | 594 | 2026-12-31 | 84.5 | AGPL-3.0 + requisito de atribución de la Sección 7 |
| [StoryForge](https://github.com/yuanbw2025/storyforge) | Herramienta de narración local-first que abarca la creación de novelas, la adaptación de historias y la experiencia interactiva. | Entorno de creación | 1,138 | 5,896 | 2027-01-02 | 84.5 | MIT |
| [NeuroBook](https://github.com/notnotype/neuro-book) | Organiza la escritura de novela larga con editor, archivo de proyecto y herramientas extensibles. | IDE de creación / versión previa | 897 | 14,722 | 2027-01-02 | 83.6 | AGPL-3.0 |
| [Denova](https://github.com/alfredxw/denova) ★ | Reúne en un mismo espacio de trabajo novelas, historias interactivas, bases de referencia y herramientas de agente. | Plataforma de creación | 1,119 | 283 | 2026-12-30 | 80.3 | Apache-2.0 |
| [ZenStory Workbench](https://github.com/zenstory-ai/zenstory) | Espacio de trabajo web basado en conversación para escribir novelas, relatos cortos y guiones de short drama: árbol de archivos, editor Markdown y agente de escritura en la misma pantalla; crea/reescribe esquemas, fichas de personajes, ajustes del mundo y capítulos, compara reescrituras anti-sabor-IA de la selección, permite deshacer y mantiene memoria de IA (unos 32k de chat reciente + 32k de contexto relevante del manuscrito); 14 Skills integrados (continuación, relatos cortos, aperturas, ganchos, adaptación/resumen/esquema de episodios de short drama, pulido, ritmo, anti-sabor-IA, personajes, mundo, etc.), importación/exportación de SKILL.md y análisis de novelas de referencia TXT (hasta 300k caracteres); disponible en línea en app.zenstory.ai con registro/login, auto-alojable bajo AGPL-3.0 y conectable a agentes externos por el CLI `npx zenstory` (Claude Code/Codex/OpenClaw). | Espacio de trabajo web conversacional | 152 | 891 | 2026-12-29 | 76.4 | AGPL-3.0 (raíz) / MIT (CLI) |
| [OpenFic](https://github.com/syrizelink/OpenFic) | Coficción de novela larga mediante ambientación, personajes y flujos de prompts / agentes personalizables. | Aplicación multiplataforma | 1,379 | 100 | 2027-01-02 | 76.1 | Apache-2.0 |
| [Goink](https://github.com/sigpanic/goink) | Sistema de escritura que une decisiones de redacción del agente, memoria estructurada y comprobación de estado después de escribir. | Aplicación de escritorio | 580 | 304 | 2026-12-14 | 74.6 | AGPL-3.0 |
| [Yichuang easy-writing](https://github.com/yilujian/easy-writing) ★ | Edición local de capítulos, estadísticas de escritura, asistencia de creación con IA y gestión de obras. | Aplicación de escritorio | 1,084 | 17 | 2026-12-23 | 62.9 | AGPL-3.0 |
| [Novel Studio](https://github.com/bbaz123/novel-studio) | Editor combinado con ambientación de la historia, estado de personajes, gestión de presagios y control de continuidad. | Entorno web local | 11 | 108 | 2026-12-27 | 58.5 | MIT |
| [AI Novel Generator](https://github.com/YILING0013/AI_NovelGenerator) | Mantiene personajes, relaciones, plan argumental y prosa dentro del proyecto; genera candidatos que una persona revisa antes de guardar. | Entorno local | 6,767 | 5 | 2026-11-05 | 53.9 | AGPL-3.0 |
| [NovelClaw](https://github.com/iLearn-Lab/NovelClaw) | Organiza la creación de larga duración con borradores por capítulo, ejecuciones inspeccionables, revisión crítica y memoria editable. | Entorno autoalojado | 385 | 4 | 2026-12-26 | 52.9 | MIT |
| [Vela](https://github.com/heider-x/vela) | Combina esquema, primer borrador, reescritura y revisión con una base de referencia local mediante RAG. | IDE de escritorio | 595 | 10 | 2026-10-19 | 46.6 | GPL-3.0 |
| [51mazi](https://github.com/xiaoshengxianjun/51mazi) | Editor de novelas y asistente de creación con escritura por IA y recursos de material creativo. | Aplicación de escritorio | 525 | 0 | 2026-08-31 | 28.1 | MIT |
| [Qingzhu ai-novelist](https://github.com/FlickeringLamp/ai-novelist) | Explora la coescritura de texto con IA mediante llamadas a herramientas y intervención humana en el bucle. | Herramienta de creación de escritorio | 227 | 0 | 2026-07-25 | 23.0 | MIT |
| [xnovelist](https://github.com/giapnguyen74/xnovelist) | Organiza el manuscrito en local dentro del navegador, con asistencia de escritura por IA usando el modelo que elijas. | Aplicación local en el navegador | 13 | 0 | 2026-06-08 | 11.7 | MIT |
| [Agnes Creative OS](https://github.com/MXD706/agnes) · Atención de licencia | Entorno de novelas que cubre mundo, personajes, trama, capítulos, revisión y memoria de larga duración. | Entorno local | 3 | 0 | 2026-05-27 | 7.0 | Pendiente de verificación |

### Agentes de escritura automática y motores de creación

| Proyecto | Para qué sirve | Forma | Stars | Commits 90 días | Último commit UTC | Puntuación de mantenimiento | Licencia |
| --- | --- | --- | --- | --- | --- | --- | --- |
| [InkOS](https://github.com/Narcooo/inkos) ★ | Sistema de agente creativo que admite planificar la historia, escribir, revisar críticamente y reescribir. | Agente de creación / entorno | 11,943 | 98 | 2026-12-13 | 78.5 | AGPL-3.0 |
| [Openwrite](https://github.com/LiPu-jpg/Openwrite) | Organiza la creación de novelas, el tratamiento del estilo y la revisión de contenido mediante flujos de IA. | Motor de creación | 1,160 | 181 | 2026-12-30 | 78.0 | Apache-2.0 |
| [Fibb](https://github.com/Ckokoski/Fibb) | Agente autónomo local-first para autores de ficción y no ficción que encadena investigación, escaleta, borrador, revisión, maquetación y lanzamiento con claves propias. | Agente autónomo de escritura local-first | 143 | 73 | 2026-11-02 | 54.2 | MIT |
| [novel-harness / Storyteller](https://github.com/Dankular/Storyteller) · Atención de licencia | Apoya la escritura por capítulos de novela larga con ambientación, puntos de trama, registro de presagios y bitácora de continuidad. | Harness de escritura | 0 | 0 | 2026-09-12 | 7.2 | Pendiente de verificación |
| [Novelist Agent](https://github.com/AxolDad/novelist) · Atención de licencia | Mantiene personajes, trama y tono de una novela larga con memoria en base de datos y múltiples mecanismos de revisión. | Sistema de agentes / alfa | 2 | 0 | 2026-01-06 | 4.3 | Pendiente de verificación |
| [Long-Novel-GPT](https://github.com/MaoXiaoYuZ/Long-Novel-GPT) · Atención de licencia | Estructura la generación de novela larga por expansión escalonada: esquema, capítulos y prosa. | Generador de novela larga / agente | 1,268 | 0 | 2025-11-05 | 25.1 | Pendiente de verificación |
| [Kimi Writing Agent](https://github.com/Doriandarko/kimi-writer) · Atención de licencia | Usa un modelo para planificar, escribir, gestionar archivos y reanudar la novela larga desde resúmenes de contexto. | CLI / agente | 604 | 0 | 2025-11-08 | 22.5 | MIT + cláusula de atribución comercial |

### Skills y marcos de método para novela larga

| Proyecto | Para qué sirve | Forma | Stars | Commits 90 días | Último commit UTC | Puntuación de mantenimiento | Licencia |
| --- | --- | --- | --- | --- | --- | --- | --- |
| [Oh Story](https://github.com/zenstory-ai/oh-story) | Paquete de Skills de escritura de web-novel para agentes de programación (14 Skills): escaneo de tendencias/mercado, desmontaje de obras largas y cortas, tres capítulos dorados y esquema por capítulos, serial largo/corto, importación y continuación de manuscritos, revisión multiperspectiva, metadatos de publicación, revisión anti-sabor-IA y generación de portada; guarda ajustes/esquema/texto como archivos y mantiene en `_tracking-state.json` pistas, estado de personajes y líneas temporales autor-realidad/lector-conocido. | Paquete de skills para agente | 10,140 | 173 | 2027-01-02 | 86.1 | MIT |
| [chinese-novelist](https://github.com/PenglongHuang/chinese-novelist-skill) ★ | Asiste la creación de novelas en chino con preguntas guiadas, memoria de creación y restricciones por capítulo. | Skill de agente | 6,928 | 65 | 2026-12-31 | 78.8 | MIT |
| [webnovel-writer](https://github.com/lingfengQAQ/webnovel-writer) | Apoya la serialización de web-novels con planificación por capas, estado de la historia y recuperación de contexto. | Complemento / skill de agente | 8,329 | 24 | 2026-12-31 | 74.0 | GPL-3.0 |
| [webnovel-writer-opencode](https://github.com/lujih/webnovel-writer-opencode) | Adapta el flujo de web-novela larga a OpenCode y añade capacidades de gestión de la escritura. | Puerto / extensión de OpenCode | 234 | 218 | 2026-12-26 | 72.5 | GPL-3.0 |
| [Oh Story DSH](https://github.com/zenstory-ai/oh-story-dsh) | Complemento comunitario open source para DeepSeek Harness (DSH) v0.2.0 que añade cuatro mesas visuales (novelas, short dramas, juegos interactivos y resúmenes de vídeo) a DSH Web: reutiliza agentes/sesiones/modelos/aprobación nativos de DSH, guarda las obras como archivos Markdown/JSON/media en el espacio local e incluye Oh Story 0.14.0 (14 Skills/7 Roles), Drama Skills 0.14.3 (12 Skills), NovelToGame 0.10.0 (5 Skills) y video-recap-skills 1.1.0 (2 Skills); ofrece sincronía editor-chat, lienzo infinito de drama, sandbox jugable de juego, vista previa de vídeo con edición de narración por segmentos y configuración de APIs de media con ocultación de claves. | Complemento visual (DeepSeek Harness) | 973 | 65 | 2027-01-02 | 72.5 | MIT |
| [NovelToGame](https://github.com/zenstory-ai/novel-to-game) | Cinco Agent Skills (v0.10.0) que adaptan novelas a juegos jugables o film-games interactivos: leen la obra en un SOURCE_BIBLE con citas de capítulos y líneas rojas de adaptación, comparan opciones de jugabilidad y arte, construyen un greybox jugable y la versión final con herramientas locales (Three.js, Blender, cadenas de mini-juegos WeChat/Douyin, TapTap UrhoX+Lua, Godot/Unity, etc.), hacen pruebas ciegas con jugadores nuevos y entregan documentos de diseño y un proyecto jugable; soporta juegos web, film-games interactivos y mini-juegos de WeChat/Douyin/TapTap. | Paquete de skills para adaptar novelas a juegos | 1,500 | 50 | 2026-12-31 | 72.0 | MIT |
| [QianBi-Novel](https://github.com/GLFzr/QianBi-Novel) | Mesa local BYOK de coescritura de novela web que combina biblia del mundo indexada, compuertas deterministas por regex y revisión en tres capas. | Mesa de coescritura con compuertas (Escritorio) | 54 | 9 | 2026-12-29 | 51.0 | MIT |
| [novel-workflow-skills](https://github.com/wind127/novel-workflow-skills) · Atención de licencia | Seis Agent Skills para escribir novelas chinas por entregas: construcción del mundo, planificación de escenas, redacción, revisión de continuidad, revisión de estilo y comprobaciones de exportación. | Agent Skills | 2 | 13 | 2026-12-29 | 42.6 | Sin verificar |
| [FuFu Novel Writing Assistant](https://github.com/usagifufu/FuFu-Novel-Writing) · Atención de licencia | Proceso de novela larga que organiza investigación, mundo, esquema, presagios, capítulos y corrección. | Paquete de skills WorkBuddy | 5 | 4 | 2026-10-19 | 26.1 | Pendiente de verificación |
| [novel-writing-framework](https://github.com/LAY-lgtm/novel-writing-framework) ★ | Convierte esquema, escritura capítulo a capítulo, autochequeo y adaptación a plataformas en un método de escritura sistematizado. | Metodología / skill de agente | 291 | 0 | 2026-05-31 | 22.0 | MIT |
| [long-novel-writer](https://github.com/jiaw-Zh/long-novel-writer) · Atención de licencia | Gestiona seriales de larga duración en torno a resúmenes por capas y un registro de hechos de la historia. | Skill de novela larga | 94 | 0 | 2026-05-15 | 17.7 | Pendiente de verificación |
| [Novel Writer Skill](https://github.com/xin-yi33/-novel-writer-skill) | Skill de creación de novela web desde escaleta hasta publicación, con guía integrada de calidad narrativa china en 8 dimensiones (estructura en 4 actos, subtexto y ritmo). | Paquete Skill | 3 | 0 | 2026-09-18 | 12.5 | MIT |

### Extracción de estilo y modelado de voz

| Proyecto | Para qué sirve | Forma | Stars | Commits 90 días | Último commit UTC | Puntuación de mantenimiento | Licencia |
| --- | --- | --- | --- | --- | --- | --- | --- |
| [xin-skills Bloqueo de Estilo](https://github.com/oscar-wang-xin/xin-skills) | Extrae especificaciones estilísticas en diez dimensiones y métricas estadísticas de prosa hacia Skills ejecutables, con 139 paquetes de estilo literario. | Paquete de Skills | 66 | 27 | 2026-11-27 | 50.1 | MIT |
| [Writing Voice Skill](https://github.com/shannhk/writing-voice-skill) · Atención de licencia | Extrae el ADN de voz de escritura mediante 6 capas de análisis cognitivo (patrones superficiales, arquitectura psicológica, ritmo y sintaxis) en perfiles JSON e informes. | Skill | 32 | 1 | 2026-11-20 | 31.6 | Sin verificar |
| [WriterDNA](https://github.com/liangjfblue/writer-dna) · Atención de licencia | Destilador de estilo de doble vía (personalidad y técnica) que crea una base de conocimiento trazable y compila una Skill de escritura con corrección en tiempo de ejecución. | Destilador de Skill | 123 | 0 | 2026-04-13 | 18.1 | Sin verificar |
| [Style Alchemy](https://github.com/snowmays/style-alchemy) | Normaliza muestras de texto y destila cinco dimensiones universales junto a variantes de canal en un informe, un style_profile.yaml y una Skill write-as generada. | Paquete Skill | 50 | 0 | 2026-05-15 | 15.6 | MIT |
| [ai-novel-workspace](https://github.com/cminn10/ai-novel-workspace) | Espacio de trabajo independiente para novela con IA que analiza estilos en 9 dimensiones generales y 7 propias del chino, junto con reglas en 4 niveles y verificación de coherencia. | Espacio de trabajo y Skill | 12 | 0 | 2026-02-25 | 9.7 | MIT |
| [style-extract-skill](https://github.com/atifmanzoorali/style-extract-skill) · Atención de licencia | Extractor de voz de escritura sin muestras que emplea una entrevista de 15 preguntas en 5 bloques para generar reglas de tono accionables y lista explícita de prohibiciones. | Skill | 0 | 0 | 2026-05-13 | 1.9 | Sin verificar |

### Revisión de estilo, desplantillado y control de calidad

| Proyecto | Para qué sirve | Forma | Stars | Commits 90 días | Último commit UTC | Puntuación de mantenimiento | Licencia |
| --- | --- | --- | --- | --- | --- | --- | --- |
| [DeepSeek Harness Prose Standard](https://github.com/deepseek-ai/deepseek-harness) | Skill oficial `dsh-prose-standard` de DeepSeek dentro del repositorio deepseek-harness: un estándar editorial y flujo de revisión para documentación del repo, JSDoc/comentarios de código, notas de pruebas, README, Agent Notes, prompts y textos de UI que conserva toda proposición contractual y elimina transcripciones de razonamiento, repetición y decoración. | Skill de agente de norma de prosa a nivel de repositorio | 303,931 | 12,389 | 2027-01-01 | 99.7 | MIT |
| [Humanizer](https://github.com/blader/humanizer) | Revisa y reescribe texto a partir de los rasgos frecuentes de la escritura de IA. | Skill de pulido en inglés | 86,632 | 75 | 2026-12-30 | 88.1 | MIT |
| [avoid-ai-writing](https://github.com/conorbronsdon/avoid-ai-writing) ★ | Diagnostica y reescribe el estilo de IA plantificado, con modos de solo detección y de edición en el sitio. | Skill de agente / verificador | 7,144 | 297 | 2027-01-01 | 87.7 | MIT |
| [Humanize KR (im-not-ai)](https://github.com/epoko77-ai/im-not-ai) | Skill CLI para coreano que detecta y reescribe estilo traducido y paralelismos mecánicos en 10 categorías y 85 subpatrones sin alterar hechos ni cifras. | Skill CLI de humanización en coreano | 7,250 | 141 | 2026-12-15 | 79.3 | MIT |
| [SimpleEnglish](https://github.com/AminBlg/SimpleEnglish) | Skill de agente que hace que los LLM escriban documentación y respuestas en inglés controlado ASD-STE100: frases cortas, voz activa, un significado por palabra; por defecto legible y estricto si se pide. | Skill de escritura en inglés controlado | 4,965 | 58 | 2026-12-25 | 75.4 | MIT |
| [Sepia](https://github.com/Nanako0129/sepia) ★ | Repara primero la estructura narrativa de la novela y luego pasa a la frase; otras tipologías aplican reglas según el contexto. | Skill de agente | 4,284 | 107 | 2026-12-05 | 73.8 | MIT |
| [qu-ai-wei](https://github.com/LifelongLazyLearner/qu-ai-wei) | Skill de reescritura para chino simplificado que limpia clichés mecánicos y calcos de traducción manteniendo intactos los hechos, el tono y la voz del autor. | Skill de reescritura en chino simplificado | 1,271 | 36 | 2027-01-02 | 70.2 | MIT |
| [STE80 Humanizer](https://github.com/Dodaios/ste80-humanizer) | Reescritura en dos pasadas: primero elimina los 26 rasgos de escritura de IA de la lista Signs of AI writing de Wikipedia y luego reconstruye las frases hacia el inglés controlado ASD-STE100. | Skill de reescritura en inglés | 1,485 | 16 | 2026-12-21 | 63.2 | MIT |
| [novel-revision-checker](https://github.com/xgmt1234/novel-revision-checker) | Verificación previa a la entrega de revisiones de novelas web chinas: objetivos de palabras, porcentaje de frases idénticas al borrador original, fragmento idéntico más largo, frases repetidas, clichés de IA y etiquetas emocionales, y duplicación entre introducción y cuerpo, con criterios reproducibles. | CLI / verificador web sin conexión / Skill de agente | 0 | 18 | 2026-12-30 | 40.8 | MIT |
| [Inkmoss AI Reducer](https://github.com/JunZhaoNathan/inkmoss-ai-reducer) | Skill bilingüe chino-inglés para des-AI-izar textos: revisa la prosa de manual, la escritura defensiva, los falsos contrastes y el calco traductoril, conservando el juicio y las pruebas del autor. | Agent Skill | 0 | 1 | 2026-12-09 | 23.0 | MIT |
| [Humanizer-zh](https://github.com/op7418/Humanizer-zh) | Detecta y corrige, con reglas adaptadas al chino, las expresiones mecánicas y vagas típicas de la IA. | Skill de pulido en chino | 26,075 | 0 | 2026-09-23 | 43.4 | MIT |
| [qifeng-writing](https://github.com/Yuriloll/qifeng-writing) ★ | Diagnostica hechos, estructura, narración y lenguaje de hilos y artículos en chino. | Skill de escritura en chino | 42 | 0 | 2026-08-31 | 19.4 | MIT |
| [llmlint](https://github.com/notnotype/llmlint) | Escanea rastros de escritura con reglas y ofrece problemas localizables para la revisión. | Verificador de reglas de texto | 13 | 0 | 2026-08-15 | 14.4 | AGPL-3.0 |

### Guiones, adaptación de drama corto y narración audiovisual

| Proyecto | Para qué sirve | Forma | Stars | Commits 90 días | Último commit UTC | Puntuación de mantenimiento | Licencia |
| --- | --- | --- | --- | --- | --- | --- | --- |
| [Toonflow](https://github.com/HBAI-Ltd/Toonflow-app) | Plataforma abierta de producción de cortometrajes y motion comics con IA que combina lienzo infinito, creación de guiones, storyboards inteligentes, gestión de activos de personajes y escenas, y generación de imagen y video, con despliegue local, modelos aportados por el usuario, MCP y extensiones. | Plataforma multiplataforma de escritorio para creación de cortometrajes/motion comics con IA | 26,112 | 147 | 2026-12-31 | 88.0 | MIT |
| [drama-skills](https://github.com/zenstory-ai/drama-skills) | Paquete de Skills de producción de short drama/motion comic para guionistas y estudios (12 Skills, v0.14.3): análisis de la obra, guiones por episodios, diseño visual, prompts de imagen y storyboard, prompts de vídeo, producción tras confirmación, montaje y revisión; mantiene seis documentos Markdown (guion, diseño visual, storyboard, prompts de imagen, prompts de vídeo, hoja de montaje) y revisa continuidad entre planos y referencias entre documentos. | Paquete de skills de producción de short drama | 6,572 | 135 | 2027-01-01 | 82.9 | MIT |
| [shuohao-skills](https://github.com/eternityspring/shuohao-skills) ★ | Siete skills de producción de drama corto: planes de adaptación (novel-outline), biblia de personajes (novel-characters), biblia de decorados y utilería (novel-art), libretos (novel-script), blocking de apertura (novel-staging) y guiones gráficos (novel-storyboard), además de character-refs, independiente, que genera de verdad las imágenes de referencia de los personajes. | Paquete de skills de producción de drama corto | 8,181 | 35 | 2026-12-29 | 75.4 | Apache-2.0 |
| [Story Architect (starc)](https://github.com/story-apps/starc) | Entorno profesional C++/Qt del equipo de KIT Scenarist para guiones, novelas y obras teatrales, con planificación visual e intercambio Fountain y Final Draft. | App de escritorio multiplataforma para guion y novela | 450 | 139 | 2026-12-30 | 73.3 | GPL-3.0 |
| [Video Recap Skills](https://github.com/zenstory-ai/video-recap-skills) | Paquete de Skills de edición y resumen de vídeo para agentes de programación (2 Skills, v1.1.0: video-recap y video-reference): lee vídeos/subtítulos locales y cubre cuatro formatos (montaje rítmico de alta energía 30-60s, corte rápido con diálogo original 30-90s, resumen de trama rápido 1-2m y resumen largo de varios episodios 15-40m) con revisión, guion, cortes ajustados, separación vocal Demucs, alineación a ritmo/espectro, reencuadre horizontal a vertical, detección de personas YuNet/YOLOX, mezcla de voz/música (-14 LUFS), texto animado Remotion, subtítulos quemados y página QA local; exporta borradores multitrack editables de Jianying/CapCut (reencuadre vertical, texto animado, audio mezclado y pistas silenciadas) e incluye una herramienta de análisis de película de referencia con notas sin spoilers. | Paquete de skills de resumen y edición de vídeo | 749 | 47 | 2026-12-31 | 69.2 | MIT |
| [screenwriting-skills](https://github.com/jtydhr88/screenwriting-skills) | Colección de 27 skills compatibles con agentskills.io para guion cinematográfico, series de televisión y dramaturgia utilizables en Claude Code y OpenAI Codex. | Skills de agente para guion y dramaturgia | 2,475 | 6 | 2026-11-24 | 54.3 | MIT |
| [Talking Head Script Skill](https://github.com/anvilreason/talking-head-script-skill) | Agent Skill de un solo archivo (v4.9.0) para guiones de talking-head y copy de voz en off para vídeos cortos: usa las Cinco Preguntas Esenciales para fijar audiencia y encuadre, separa formatos 60:30:10 de alcance/confianza/conversión privada, combina ganchos de 3–5 segundos, dos modos de longitud (700–900 o 1,400–1,800 caracteres chinos), reglas de habla natural sin sabor a IA, CTA aislados por plataforma y límites de material para Xiaohongshu, y entrega un `.docx` con formato uniforme en SimSun para teleprónter o impresión; se usa en Claude Code, Codex, Cursor, Antigravity y agentes similares. | Skill de agente para guiones de talking-head | 50 | 17 | 2026-12-25 | 52.9 | MIT |
| [juben / ai-juben](https://github.com/VanGong1999/juben) ★ | Asiste la planificación audiovisual, la escritura de guiones y su evaluación mediante un flujo de agentes profesionales. | Plataforma de agentes de guion | 209 | 9 | 2026-12-16 | 52.2 | MIT |
| [Narrator AI CLI Skill](https://github.com/NarratorAI-Studio/narrator-ai-cli-skill) ★ | Guía a un agente para usar la CLI y producir vídeos de comentario audiovisual. | Skill complementaria de CLI | 3,541 | 0 | 2026-07-05 | 31.8 | MIT |
| [ai-short-drama](https://github.com/Hao0321/ai-short-drama) | Skills de diseño argumental y escritura de libretos para drama corto con IA. | Skill de guionista | 96 | 0 | 2026-08-13 | 21.1 | MIT |

### Herramientas de evaluación de escritura creativa

| Proyecto | Para qué sirve | Forma | Stars | Commits 90 días | Último commit UTC | Puntuación de mantenimiento | Licencia |
| --- | --- | --- | --- | --- | --- | --- | --- |
| [Longform Writing Bench](https://github.com/EQ-bench/longform-writing-bench) · Atención de licencia | Evalúa la planificación creativa, la revisión y la generación de relatos de extensión corta y media por parte de los modelos. | Investigación / herramienta de evaluación | 51 | 0 | 2025-10-26 | 13.9 | Pendiente de verificación |

## Cómo elegir

- Si quieres abrir un programa y ponerte a escribir: mira los entornos de creación de novelas y compara la experiencia de edición y revisión, la configuración de modelos y las formas de copia de seguridad.
- Si quieres convertir la escritura por capítulos en un flujo repetible: mira los agentes de creación y las skills de novela larga; revisa primero el estado de la historia, los presagios y los mecanismos de revisión.
- Si ya tienes el texto y necesitas reescribirlo: mira las herramientas de revisión como Sepia y avoid-ai-writing; las reglas para artículos generales no siempre valen para ficción.
- Si quieres adaptar una novela a drama corto: mira la categoría de guiones y adaptación; la narración audiovisual no equivale a un guion original.

Las fronteras y fuentes más detalladas están en [la tabla de proyectos](docs/projects.md); las fases de creación y las categorías, en [el criterio de clasificación](docs/taxonomy.md).

## Rankings, datos y mantenimiento

- [Vistas combinada / Estrellas / Actividad / Último commit](docs/rankings.md)
- [Fórmula de ranking y sus limitaciones](docs/methodology.md)
- [Proceso de búsqueda, cambios de nombre y mapeo de semillas](docs/research.md)
- [JSON de datos](../../data/projects.json) · [JSON de métricas](../../data/metrics.json) · [CSV del ranking](../../data/rankings.csv)
- [Guía de contribución](CONTRIBUTING.md)

```sh
python scripts/refresh_metrics.py   # requiere sesión de gh o GH_TOKEN
python scripts/build.py
python -m unittest discover -s tests -v
python scripts/build.py --check
```

GitHub Actions refresca a diario las métricas y el ranking de los repositorios incluidos. Los nuevos proyectos, categorías, funciones y juicios de licencia se actualizan tras verificación manual. Si una consulta a la API queda incompleta, se conserva la última instantánea completa.

## Licencias y agradecimientos

La recopilación original y los scripts de este catálogo están bajo [MIT](../../LICENSE); los proyectos enlazados se rigen por sus propias licencias. El código público, la afirmación de código abierto del README y la licencia que detecta GitHub deben leerse junto con las notas adicionales de cada proyecto. Una licencia sin verificar no se registra por defecto como MIT.

La implementación del ranking y de las actualizaciones sigue el patrón de [awesome_bot](https://github.com/ZanePoe/awesome_bot). Las pistas de descubrimiento tomaron como referencia [Awesome Novel Tools](https://github.com/yutingzhao1991/awesome-novel-tools) y [Awesome Novel Skills](https://github.com/UnderleveledBuilder/awesome-novel-skills); las descripciones finales se verificaron contra los repositorios originales.

[Registro de cambios](../../record/) conserva el texto original (en chino) vigente en el momento de cada revisión, para auditar el origen y la formulación de cada decisión.
