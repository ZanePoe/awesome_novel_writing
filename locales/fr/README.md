🌐 [English](../../README.md) · [简体中文](../zh/README.md) · [Español](../es/README.md) · [हिन्दी](../hi/README.md) · **Français**

# awesome_novel_writing

**Collection d'applications d'écriture de romans par IA, d'agents de création long format, de Skills d'écriture, d'outils de révision stylistique et de workflows d'adaptation de scénarios.**

Sélection de projets d'écriture de romans par IA, de fiction long format agentique, de Skills d'écriture, d'outils de révision et de workflows de scénarisation — avec des descriptions liées à des preuves et des classements de maintenance GitHub reproductibles.

De l'inspiration, de la bible et du plan jusqu'aux chapitres, aux contrôles de cohérence, à la révision et à l'adaptation, cherchez l'outil selon l'étape réelle de création. Le catalogue privilégie les projets dont l'implémentation est consultable sur GitHub, en signalant explicitement les licences à vérifier et les conditions de licence supplémentaires.

[Index par catégorie](#index-par-catégorie) · [Détail des projets](docs/projects.md) · [Vues de classement](docs/rankings.md) · [Méthode](docs/methodology.md) · [Journal de recherche](docs/research.md) · [Contribuer](CONTRIBUTING.md)

```mermaid
flowchart LR
    A[Inspiration / univers / personnages] --> B[Plan / découpage de chapitres]
    B --> C[Écriture des chapitres]
    C --> D[Faits / fils rouges / cohérence]
    D --> E[Révision stylistique / relecture humaine]
    E --> C
    E --> F[Adaptation en scénario / explication de films]
```

Le diagramme est un chemin de choix ; les projets ne couvrent pas tous les mêmes périmètres. La première version est un point de départ sélectif et ne prétend pas recenser tous les projets ; les étoiles et l'activité de développement ne disent rien de la qualité des œuvres.

## Aller à une catégorie

[Logiciels et ateliers d'écriture de romans](#logiciels-et-ateliers-décriture-de-romans) · [Agents d'écriture automatisés et moteurs de création](#agents-décriture-automatisés-et-moteurs-de-création) · [Skills et cadres méthodologiques pour le long format](#skills-et-cadres-méthodologiques-pour-le-long-format) · [Extraction de style et modélisation de voix](#extraction-de-style-et-modélisation-de-voix) · [Révision stylistique, détemplatisation et contrôle qualité](#révision-stylistique-détemplatisation-et-contrôle-qualité) · [Scénarios, adaptation en mini-drames et explications de films](#scénarios-adaptation-en-mini-drames-et-explications-de-films) · [Outils d'évaluation de l'écriture créative](#outils-dévaluation-de-lécriture-créative)

## Sélection actuelle

**67 projets, couvrant la totalité des 14 projets de référence dédupliqués.** Vérification fonctionnelle : 2026-12-29 ; instantané des métriques : `2026-12-29T08:46:03+00:00` (UTC).

Dans chaque catégorie, les projets sont d'abord stratifiés par état de maintenance, puis classés en combinant étoiles (40 %), commits sur 90 jours (35 %) et récence du dernier commit de la branche par défaut (25 %). Les projets archivés sont relégués en fin de liste. **Le score de maintenance ne représente ni la qualité d'un roman, ni son niveau littéraire, ni un taux de réussite de génération automatique de livres entiers.**

## Index par catégorie

`★` signale un projet de référence fourni par l'utilisateur. Chaque entrée n'a qu'une seule catégorie principale ; logiciels, Skills, cadres méthodologiques et outils d'évaluation sont comparés séparément. Les descriptions des fonctionnalités proviennent de la documentation publique ; les projets tiers n'ont pas été installés ni exécutés.

| Catégorie | Nombre | Projets les mieux classés |
| --- | --- | --- |
| Logiciels et ateliers d'écriture de romans | 19 | Pagekin, Biz Novel Studio, novelWriter |
| Agents d'écriture automatisés et moteurs de création | 7 | InkOS, Openwrite, Fibb |
| Skills et cadres méthodologiques pour le long format | 12 | Oh Story, chinese-novelist, webnovel-writer-opencode |
| Extraction de style et modélisation de voix | 6 | xin-skills Verrou de Style, Writing Voice Skill, WriterDNA |
| Révision stylistique, détemplatisation et contrôle qualité | 12 | DeepSeek Harness Prose Standard, Humanizer, avoid-ai-writing |
| Scénarios, adaptation en mini-drames et explications de films | 10 | Toonflow, drama-skills, shuohao-skills |
| Outils d'évaluation de l'écriture créative | 1 | Longform Writing Bench |

### Logiciels et ateliers d'écriture de romans

| Projet | Usage | Forme | Étoiles | Commits 90 j | Dernier commit UTC | Score de maintenance | Licence |
| --- | --- | --- | --- | --- | --- | --- | --- |
| [Pagekin](https://github.com/EthanYoQ/Pagekin) ★ | Atelier d'écriture long format, de la bible et du découpage de chapitres jusqu'au texte, à la relecture et à la révision. | Application de bureau | 3,883 | 7,917 | 2026-12-29 | 88.7 | GPL-3.0 |
| [Biz Novel Studio](https://github.com/ExplosiveCoderflome/AI-Novel-Writing-Assistant) ★ · Attention licence | Organise la production d'un roman entier autour de l'univers, des personnages, de l'écriture chapitre par chapitre et des contrôles. | Atelier desktop / auto-hébergé | 3,939 | 1,535 | 2026-12-27 | 88.3 | AGPL-3.0 + conditions commerciales supplémentaires |
| [novelWriter](https://github.com/saga-soft/novelWriter) | Éditeur local en texte brut pour romans longs combinant syntaxe proche du Markdown et balises légères pour assembler chapitres, notes et renvois. | Application bureau (texte brut style Markdown) | 3,301 | 440 | 2026-12-22 | 85.6 | GPL-3.0 |
| [StoryForge](https://github.com/yuanbw2025/storyforge) | Outil narratif local-first couvrant l'écriture de romans, l'adaptation de récits et les expériences interactives. | Atelier de création | 1,130 | 5,773 | 2026-12-29 | 84.4 | MIT |
| [Reveric](https://github.com/looplj/reveric) ★ · Attention licence | Atelier de création desktop reliant longs romans, adaptation de scénarios, storyboard, table de réalisation 3D et montage via des agents. | Atelier de création desktop local-first | 1,276 | 481 | 2026-12-26 | 83.8 | AGPL-3.0 + exigence d'attribution Section 7 |
| [NeuroBook](https://github.com/notnotype/neuro-book) | Organise l'écriture long format avec éditeur, fichiers de projet et outils extensibles. | IDE de création / version d'aperçu | 887 | 13,751 | 2026-12-28 | 83.3 | AGPL-3.0 |
| [Denova](https://github.com/alfredxw/denova) ★ | Réunit romans, histoires interactives, bases documentaires et outils d'agents dans un même espace de travail. | Plateforme de création | 1,115 | 291 | 2026-12-29 | 81.3 | Apache-2.0 |
| [ZenStory Workbench](https://github.com/zenstory-ai/zenstory) | Espace de travail web par conversation pour écrire romans, nouvelles courtes et scénarios de mini-drames : arbre de fichiers, éditeur Markdown et agent d'écriture côte à côte ; crée/modifie plans, fiches de personnages, réglages du monde et chapitres, compare les réécritures anti-saveur-IA d'une sélection, permet d'annuler et conserve une mémoire IA (environ 32k de chat récent + 32k de contexte manuscrit pertinent) ; 14 Skills intégrés (continuation, nouvelles courtes, ouvertures, accroches, adaptation/résumé/plans d'épisodes, polissage, rythme, anti-saveur-IA, personnages, monde, etc.), import/export SKILL.md et analyse de romans de référence TXT (jusqu'à 300k caractères) ; disponible en ligne sur app.zenstory.ai avec inscription/connexion, auto-hébergeable sous AGPL-3.0 et connectable à des agents externes via le CLI `npx zenstory` (Claude Code/Codex/OpenClaw). | Espace de travail web conversationnel | 144 | 959 | 2026-12-29 | 77.2 | AGPL-3.0 (racine) / MIT (CLI) |
| [Goink](https://github.com/sigpanic/goink) | Système d'écriture combinant décisions d'écriture par agent, mémoire structurée et vérifications d'état après rédaction. | Application de bureau | 577 | 323 | 2026-12-14 | 75.8 | AGPL-3.0 |
| [OpenFic](https://github.com/syrizelink/OpenFic) | Co-création long format appuyée sur la bible, les personnages et des workflows Prompt / Agent personnalisables. | Application multiplateforme | 1,365 | 96 | 2026-12-23 | 74.2 | Apache-2.0 |
| [easy-writing](https://github.com/yilujian/easy-writing) ★ | Édition locale des chapitres, statistiques de frappe, assistance à la création par IA et gestion des œuvres. | Application de bureau | 1,079 | 17 | 2026-12-23 | 63.9 | AGPL-3.0 |
| [Novel Studio](https://github.com/bbaz123/novel-studio) | Éditeur couplant bible narrative, état des personnages, gestion des fils rouges et contrôles de cohérence. | Atelier web local | 11 | 115 | 2026-12-27 | 59.9 | MIT |
| [AI Novel Generator](https://github.com/YILING0013/AI_NovelGenerator) | Garde personnages, relations, plan narratif et texte dans un projet ; après génération des candidats, l'auteur relit et sauvegarde. | Atelier local | 6,744 | 5 | 2026-11-05 | 54.4 | AGPL-3.0 |
| [NovelClaw](https://github.com/iLearn-Lab/NovelClaw) | Organise la création au long cours autour de brouillons de chapitres, d'exécutions inspectables, de relecture et d'une mémoire éditable. | Atelier auto-hébergé | 384 | 4 | 2026-12-26 | 54.0 | MIT |
| [Vela](https://github.com/heider-x/vela) | Combine plan, premier jet, réécriture et relecture avec une base documentaire RAG locale. | IDE de bureau | 594 | 10 | 2026-10-19 | 47.1 | GPL-3.0 |
| [51mazi](https://github.com/xiaoshengxianjun/51mazi) | Éditeur de romans et assistant de création, avec écriture par IA et ressources créatives. | Application de bureau | 525 | 0 | 2026-08-31 | 28.4 | MIT |
| [ai-novelist](https://github.com/FlickeringLamp/ai-novelist) | Exploration de la co-création de texte avec l'IA par appels d'outils et boucle de rétroaction humaine. | Outil de création de bureau | 227 | 0 | 2026-07-25 | 23.2 | MIT |
| [xnovelist](https://github.com/giapnguyen74/xnovelist) | Organise les manuscrits localement dans le navigateur, avec assistance d'écriture par IA sur le modèle de votre choix. | Application locale dans le navigateur | 13 | 0 | 2026-06-08 | 11.8 | MIT |
| [Agnes Creative OS](https://github.com/MXD706/agnes) · Attention licence | Atelier de roman couvrant univers, personnages, intrigue, chapitres, relecture et mémoire longue. | Atelier local | 3 | 0 | 2026-05-27 | 7.1 | À vérifier |

### Agents d'écriture automatisés et moteurs de création

| Projet | Usage | Forme | Étoiles | Commits 90 j | Dernier commit UTC | Score de maintenance | Licence |
| --- | --- | --- | --- | --- | --- | --- | --- |
| [InkOS](https://github.com/Narcooo/inkos) ★ | Système d'agents de création pour la planification narrative, l'écriture, la relecture et la révision. | Agent de création / atelier | 11,910 | 98 | 2026-12-13 | 79.4 | AGPL-3.0 |
| [Openwrite](https://github.com/LiPu-jpg/Openwrite) | Organisation de la création de romans, du traitement du style et de la modération de contenu par workflows IA. | Moteur de création | 1,142 | 171 | 2026-12-25 | 77.5 | Apache-2.0 |
| [Fibb](https://github.com/Ckokoski/Fibb) | Agent d'écriture autonome local-first pour auteurs de fiction et non-fiction reliant recherche, plan, rédaction, révision, mise en page et lancement via clés personnelles. | Agent d'écriture autonome local-first | 143 | 73 | 2026-11-02 | 54.8 | MIT |
| [novel-harness / Storyteller](https://github.com/Dankular/Storyteller) · Attention licence | Écriture long format par chapitres, appuyée sur la bible narrative, les points d'intrigue, le registre des fils rouges et la cohérence. | Harness d'écriture | 0 | 0 | 2026-09-12 | 7.5 | À vérifier |
| [Novelist Agent](https://github.com/AxolDad/novelist) · Attention licence | Maintient personnages, intrigue et ton d'un long roman via une mémoire en base de données et des relectures par plusieurs voies. | Système d'agents / Alpha | 2 | 0 | 2026-01-06 | 4.3 | À vérifier |
| [Long-Novel-GPT](https://github.com/MaoXiaoYuZ/Long-Novel-GPT) · Attention licence | Génération de romans longs par expansion hiérarchique : plan, chapitres puis texte. | Générateur long format / Agent | 1,267 | 0 | 2025-11-05 | 25.1 | À vérifier |
| [Kimi Writing Agent](https://github.com/Doriandarko/kimi-writer) · Attention licence | S'appuie sur le modèle pour planifier, écrire, gérer les fichiers et reprendre la création long format à partir de résumés du contexte. | CLI / Agent | 601 | 0 | 2025-11-08 | 22.5 | MIT + clause d'attribution commerciale |

### Skills et cadres méthodologiques pour le long format

| Projet | Usage | Forme | Étoiles | Commits 90 j | Dernier commit UTC | Score de maintenance | Licence |
| --- | --- | --- | --- | --- | --- | --- | --- |
| [Oh Story](https://github.com/zenstory-ai/oh-story) | Pack de Skills d'écriture de web-roman pour agents de programmation (14 Skills) : veille tendances/marché, démontage d'œuvres longues et courtes, trois chapitres d'or et plans par chapitre, écriture de séries longues/courtes, import et continuation de manuscrits, relecture multiperspective, métadonnées de publication, révision anti-saveur-IA et génération de couverture ; stocke les réglages/plans/textes en fichiers et suit dans `_tracking-state.json` les indices, l'état des personnages et les chronologies vérité-auteur/connu-du-lecteur. | Pack de Skills pour agent | 10,016 | 163 | 2026-12-28 | 85.4 | MIT |
| [chinese-novelist](https://github.com/PenglongHuang/chinese-novelist-skill) ★ | Assiste l'écriture de romans en chinois par questions-réponses, mémoire de création et contraintes par chapitre. | Agent Skill | 6,841 | 63 | 2026-12-27 | 78.5 | MIT |
| [webnovel-writer-opencode](https://github.com/lujih/webnovel-writer-opencode) | Adapte le workflow de série web long format à OpenCode et ajoute des capacités de pilotage d'écriture. | Portage / extension OpenCode | 235 | 238 | 2026-12-26 | 74.1 | GPL-3.0 |
| [NovelToGame](https://github.com/zenstory-ai/novel-to-game) | Cinq Agent Skills (v0.10.0) qui adaptent des romans en jeux jouables ou film-games interactifs : lisent l'œuvre dans un SOURCE_BIBLE avec citations de chapitres et lignes rouges d'adaptation, comparent les options de gameplay et d'art, construisent un greybox jouable puis la version finale avec les outils locaux (Three.js, Blender, chaînes de mini-jeux WeChat/Douyin, TapTap UrhoX+Lua, Godot/Unity, etc.), mènent des tests à l'aveugle avec de nouveaux joueurs et livrent documents de design et projet jouable ; prend en charge jeux web, film-games interactifs et mini-jeux WeChat/Douyin/TapTap. | Pack de Skills roman-vers-jeu | 1,477 | 54 | 2026-12-27 | 72.4 | MIT |
| [webnovel-writer](https://github.com/lingfengQAQ/webnovel-writer) | Série web long format appuyée sur une planification hiérarchique, l'état de l'histoire et la récupération contextuelle. | Plugin / Skill pour agent | 8,301 | 24 | 2026-12-19 | 71.9 | GPL-3.0 |
| [Oh Story DSH](https://github.com/zenstory-ai/oh-story-dsh) | Extension communautaire open source pour DeepSeek Harness (DSH) v0.2.0 qui ajoute quatre espaces visuels (romans, mini-drames, jeux interactifs, résumés vidéo) à DSH Web : réutilise les agents/sessions/modèles/approbations natifs de DSH, garde les œuvres comme fichiers Markdown/JSON/média dans l'espace local et embarque Oh Story 0.14.0 (14 Skills/7 Roles), Drama Skills 0.14.3 (12 Skills), NovelToGame 0.10.0 (5 Skills) et video-recap-skills 1.1.0 (2 Skills) ; fournit synchronisation éditeur-chat, canevas infini de mini-drame, bac à sable de jeu jouable, aperçu vidéo avec édition de narration par segment et configuration d'API média avec masquage des clés. | Extension visuelle (DeepSeek Harness) | 962 | 61 | 2026-12-26 | 71.4 | MIT |
| [QianBi-Novel](https://github.com/GLFzr/QianBi-Novel) | Atelier local BYOK de co-écriture de romans web combinant bible indexée, garde-fous déterministes par regex et relecture en trois couches. | Atelier de co-écriture à garde-fous (Bureau) | 54 | 28 | 2026-11-23 | 49.7 | MIT |
| [novel-workflow-skills](https://github.com/wind127/novel-workflow-skills) · Attention licence | Six Agent Skills pour l'écriture de romans chinois en série : worldbuilding, planification de scènes, rédaction, révision de continuité, réécriture de style et contrôles d'exportation. | Agent Skills | 2 | 12 | 2026-12-29 | 43.2 | Non vérifié |
| [FuFu](https://github.com/usagifufu/FuFu-Novel-Writing) · Attention licence | Flux d'écriture long format organisant recherche, bible, plan, fils rouges, chapitres et relecture. | Pack de Skills WorkBuddy | 5 | 4 | 2026-10-19 | 26.6 | À vérifier |
| [novel-writing-framework](https://github.com/LAY-lgtm/novel-writing-framework) ★ | Plan, rédaction chapitre par chapitre, auto-contrôle et adaptation aux plateformes, formalisés en méthode d'écriture industrialisée. | Méthodologie / Skill pour agent | 291 | 0 | 2026-05-31 | 22.1 | MIT |
| [long-novel-writer](https://github.com/jiaw-Zh/long-novel-writer) · Attention licence | Gère une série au long cours autour de résumés hiérarchiques et d'un registre des faits du récit. | Skill d'écriture long format | 94 | 0 | 2026-05-15 | 17.8 | À vérifier |
| [Novel Writer Skill](https://github.com/xin-yi33/-novel-writer-skill) | Skill de création de roman web couvrant séquenciers, mémoire long format et aide au blocage, incluant un guide qualité de fiction chinoise en 8 dimensions. | Paquet Skill | 3 | 0 | 2026-09-18 | 12.8 | MIT |

### Extraction de style et modélisation de voix

| Projet | Usage | Forme | Étoiles | Commits 90 j | Dernier commit UTC | Score de maintenance | Licence |
| --- | --- | --- | --- | --- | --- | --- | --- |
| [xin-skills Verrou de Style](https://github.com/oscar-wang-xin/xin-skills) | Extrait des spécifications stylistiques en dix dimensions et des statistiques de prose en Skills prêts à l'emploi, incluant 139 profils de style. | Ensemble de Skills | 64 | 27 | 2026-11-27 | 50.8 | MIT |
| [Writing Voice Skill](https://github.com/shannhk/writing-voice-skill) · Attention licence | Extrait l'ADN d'une voix d'écriture via une analyse cognitive en 6 couches (motifs de surface, architecture psychologique, rythmes, syntaxe) vers JSON et rapport. | Skill | 32 | 1 | 2026-11-20 | 32.3 | À vérifier |
| [WriterDNA](https://github.com/liangjfblue/writer-dna) · Attention licence | Distillateur de style à double voie (voix personnelle et technique) construisant un wiki stylistique traçable et compilant un Skill avec correction en direct. | Outil de distillation de Skill | 123 | 0 | 2026-04-13 | 18.1 | À vérifier |
| [Style Alchemy](https://github.com/snowmays/style-alchemy) | Normalise des corpus de textes et en extrait cinq dimensions universelles vers un rapport, un fichier style_profile.yaml et un Skill write-as dédié. | Paquet Skill | 50 | 0 | 2026-05-15 | 15.6 | MIT |
| [ai-novel-workspace](https://github.com/cminn10/ai-novel-workspace) | Espace de travail agnostique qui extrait des guides stylistiques sur 9 axes généraux et 7 axes propres au chinois, avec hiérarchie de règles à 4 niveaux et vérification de cohérence. | Espace de travail et Skill | 12 | 0 | 2026-02-25 | 9.7 | MIT |
| [style-extract-skill](https://github.com/atifmanzoorali/style-extract-skill) · Attention licence | Extracteur de voix sans corpus préalable reposant sur un entretien éditorial en 5 blocs et 15 questions pour produire règles de ton et liste d'interdits explicite. | Skill | 0 | 0 | 2026-05-13 | 1.9 | À vérifier |

### Révision stylistique, détemplatisation et contrôle qualité

| Projet | Usage | Forme | Étoiles | Commits 90 j | Dernier commit UTC | Score de maintenance | Licence |
| --- | --- | --- | --- | --- | --- | --- | --- |
| [DeepSeek Harness Prose Standard](https://github.com/deepseek-ai/deepseek-harness) | Skill officiel `dsh-prose-standard` de DeepSeek dans le dépôt deepseek-harness : une norme éditoriale et un flux de revue pour la documentation du dépôt, JSDoc/commentaires de code, notes de test, README, Agent Notes, prompts et textes d'interface qui préserve chaque proposition contractuelle en supprimant transcriptions de raisonnement, répétitions et décoration. | Skill d'agent de norme de prose à l'échelle du dépôt | 301,968 | 11,837 | 2026-12-26 | 99.3 | MIT |
| [Humanizer](https://github.com/blader/humanizer) | Contrôle et réécrit le texte à partir des traits d'écriture IA courants. | Skill de lissage en anglais | 85,535 | 74 | 2026-12-28 | 88.6 | MIT |
| [avoid-ai-writing](https://github.com/conorbronsdon/avoid-ai-writing) ★ | Diagnostique et réécrit le style IA template, avec des modes détection seule et édition en place. | Agent Skill / outil de vérification | 7,100 | 333 | 2026-12-29 | 88.4 | MIT |
| [Humanize KR (im-not-ai)](https://github.com/epoko77-ai/im-not-ai) | Skill CLI pour le coréen qui repère et reformule tournures traduites et parallélismes mécaniques sur 10 catégories et 85 sous-motifs sans toucher aux faits ni chiffres. | Skill CLI d'humanisation en coréen | 7,214 | 145 | 2026-12-15 | 80.4 | MIT |
| [SimpleEnglish](https://github.com/AminBlg/SimpleEnglish) | Skill d'agent qui fait écrire aux LLM leur documentation et leurs réponses en anglais contrôlé ASD-STE100 : phrases courtes, voix active, un sens par mot ; simple par défaut, strict sur demande. | Skill d'écriture en anglais contrôlé | 4,950 | 59 | 2026-12-25 | 76.6 | MIT |
| [Sepia](https://github.com/Nanako0129/sepia) ★ | Répare d'abord la structure narrative du roman, puis les phrases ; les règles s'appliquent selon le genre et le contexte. | Agent Skill | 4,164 | 107 | 2026-12-05 | 74.5 | MIT |
| [qu-ai-wei](https://github.com/LifelongLazyLearner/qu-ai-wei) | Skill de réécriture en chinois simplifié qui supprime tics mécaniques et tournures de traduction tout en préservant faits, registre et voix d'origine. | Skill de réécriture en chinois simplifié | 1,236 | 20 | 2026-12-19 | 64.3 | MIT |
| [STE80 Humanizer](https://github.com/Dodaios/ste80-humanizer) | Réécriture en deux passes : d'abord supprimer les 26 tics listés dans Signs of AI writing de Wikipédia, puis reconstruire les phrases vers l'anglais contrôlé ASD-STE100. | Skill de réécriture anglaise | 1,472 | 16 | 2026-12-21 | 64.2 | MIT |
| [Inkmoss AI Reducer](https://github.com/JunZhaoNathan/inkmoss-ai-reducer) | Skill bilingue chinois-anglais pour retirer les tournures d'IA : examine la prose de manuel, l'écriture défensive, les faux contrastes et le style traduit, tout en gardant le jugement et les preuves de l'auteur. | Agent Skill | 0 | 1 | 2026-12-09 | 23.9 | MIT |
| [Humanizer-zh](https://github.com/op7418/Humanizer-zh) | Repère et corrige les tournures IA mécaniques ou vagues grâce à des règles adaptées au chinois. | Skill de lissage en chinois | 25,861 | 0 | 2026-09-23 | 43.8 | MIT |
| [qifeng-writing](https://github.com/Yuriloll/qifeng-writing) ★ | Diagnostique les faits, la structure, la narration et la langue des posts et articles en chinois. | Skill d'écriture en chinois | 42 | 0 | 2026-08-31 | 19.6 | MIT |
| [llmlint](https://github.com/notnotype/llmlint) | Scanne les traces d'écriture par règles afin de fournir à la révision des problèmes localisables. | Vérificateur de règles de texte | 13 | 0 | 2026-08-15 | 14.7 | AGPL-3.0 |

### Scénarios, adaptation en mini-drames et explications de films

| Projet | Usage | Forme | Étoiles | Commits 90 j | Dernier commit UTC | Score de maintenance | Licence |
| --- | --- | --- | --- | --- | --- | --- | --- |
| [Toonflow](https://github.com/HBAI-Ltd/Toonflow-app) | Plateforme ouverte de production de courts métrages et motion comics IA combinant canevas infini, écriture de scénario, storyboards intelligents, gestion des actifs personnages et scènes, et génération d'image et de vidéo, avec déploiement local, modèles apportés par l'utilisateur, MCP et extensions. | Plateforme bureau multiplateforme de création de courts métrages/motion comics IA | 25,718 | 114 | 2026-12-19 | 84.5 | MIT |
| [drama-skills](https://github.com/zenstory-ai/drama-skills) | Pack de Skills de production de short drama/motion comic pour scénaristes et studios (12 Skills, v0.14.3) : analyse de l'œuvre, scénarios par épisode, direction visuelle, prompts d'image et storyboard, prompts vidéo, production après confirmation, montage et relecture ; maintient six documents Markdown (scénario, direction visuelle, storyboard, prompts d'image, prompts vidéo, feuille de montage) et vérifie les verrous de continuité entre plans et les références entre documents. | Pack de Skills de production mini-drames | 6,417 | 133 | 2026-12-26 | 82.3 | MIT |
| [shuohao-skills](https://github.com/eternityspring/shuohao-skills) ★ | Sept skills de production de mini-drames : plans d'adaptation (novel-outline), bibles des personnages (novel-characters), bibles des décors et accessoires (novel-art), scénarios (novel-script), mise en place d'ouverture (novel-staging) et storyboards (novel-storyboard), plus character-refs, autonome, qui génère réellement les images de référence des personnages. | Pack de Skills de production de mini-drames | 8,110 | 35 | 2026-12-29 | 76.4 | Apache-2.0 |
| [Story Architect (starc)](https://github.com/story-apps/starc) | Suite professionnelle C++/Qt de l'équipe KIT Scenarist pour scénarios, romans et théâtre, avec cartes, planification et échanges Fountain et Final Draft. | Application bureau multiplateforme scénario et roman | 449 | 141 | 2026-12-25 | 73.1 | GPL-3.0 |
| [Video Recap Skills](https://github.com/zenstory-ai/video-recap-skills) | Pack de Skills de montage et de résumé vidéo pour agents de programmation (2 Skills, v1.1.0 : video-recap et video-reference) : lit les vidéos/sous-titres locaux et couvre quatre formats (montage rythmique haute énergie 30-60s, coupe rapide avec dialogue original 30-90s, résumé d'intrigue rapide 1-2m et résumé long multi-épisodes 15-40m) avec visionnage, rédaction, coupes serrées, séparation vocale Demucs, alignement rythme/spectre, recadrage horizontal vers vertical, détection de personnes YuNet/YOLOX, mixage voix/musique (-14 LUFS), texte animé Remotion, sous-titres incrustés et page QA locale ; exporte des brouillons multipistes éditables Jianying/CapCut (cadrage vertical, texte animé, audio mixé et pistes silencieuses) et inclut un outil d'analyse de film de référence produisant des notes sans spoilers. | Pack de Skills de montage et résumé vidéo | 738 | 94 | 2026-12-25 | 72.5 | MIT |
| [screenwriting-skills](https://github.com/jtydhr88/screenwriting-skills) | Ensemble de 27 skills au standard agentskills.io dédiées à l'écriture de scénario, séries TV et dramaturgie pour Claude Code et OpenAI Codex. | Agent Skills de scénario et dramaturgie | 2,440 | 7 | 2026-11-24 | 55.8 | MIT |
| [Talking Head Script Skill](https://github.com/anvilreason/talking-head-script-skill) | Agent Skill monofichier (v4.9.0) pour les scripts de talking-head et le texte de voix off de vidéos courtes : utilise les Cinq Questions Essentielles pour cadrer le public et l'angle, sépare les formats 60:30:10 rayonnement/confiance/conversion privée, combine accroches de 3–5 secondes, deux modes de longueur (700–900 ou 1 400–1 800 caractères chinois), règles d'oralité sans saveur IA, CTA isolés par plateforme et garde-fous de contenu Xiaohongshu pour produire un script, puis livre un `.docx` en SimSun uniforme pour téléprompteur ou impression ; compatible Claude Code, Codex, Cursor, Antigravity et agents similaires. | Skill d'agent pour scripts de talking-head | 50 | 17 | 2026-12-25 | 53.9 | MIT |
| [juben / ai-juben](https://github.com/VanGong1999/juben) ★ | Assiste la conception de projets audiovisuels, l'écriture de scénarios et leur évaluation via des workflows d'agents spécialisés. | Plateforme d'agents de scénario | 206 | 9 | 2026-12-16 | 53.1 | MIT |
| [Narrator AI CLI Skill](https://github.com/NarratorAI-Studio/narrator-ai-cli-skill) ★ | Guide l'agent pour piloter un CLI de production d'explications vidéo de films et séries. | Skill d'accompagnement CLI | 3,535 | 0 | 2026-07-05 | 31.9 | MIT |
| [ai-short-drama](https://github.com/Hao0321/ai-short-drama) | Conception d'intrigue et écriture de scénarios pour mini-drames par IA. | Skill de scénarisation | 95 | 0 | 2026-08-13 | 21.3 | MIT |

### Outils d'évaluation de l'écriture créative

| Projet | Usage | Forme | Étoiles | Commits 90 j | Dernier commit UTC | Score de maintenance | Licence |
| --- | --- | --- | --- | --- | --- | --- | --- |
| [Longform Writing Bench](https://github.com/EQ-bench/longform-writing-bench) · Attention licence | Évalue la planification créative, la révision et la génération d'histoires courtes et moyennes des modèles. | Recherche / outil d'évaluation | 51 | 0 | 2025-10-26 | 13.9 | À vérifier |

## Comment choisir

- Vous voulez d'abord ouvrir un logiciel et écrire : voir les ateliers d'écriture de romans, en comparant l'expérience d'édition et de relecture, la configuration des modèles et les modes de sauvegarde.
- Vous voulez faire de l'écriture par chapitres un processus répétable : voir les agents de création et les Skills long format, en vérifiant d'abord la gestion d'état, les fils rouges et les mécanismes de révision.
- Vous avez déjà un texte et devez le retoucher : voir les outils de révision comme Sepia ou avoid-ai-writing ; les règles d'écriture généraliste ne conviennent pas forcément au roman.
- Vous voulez adapter un roman en mini-drame : voir la catégorie scénarios et adaptation ; les explications de films ne sont pas des scénarios originaux.

Limites et sources détaillées dans [le détail des projets](docs/projects.md) ; étapes de création et catégories dans [la taxonomie](docs/taxonomy.md).

## Classement, données et maintenance

- [Classements composite / étoiles / activité / dernier commit](docs/rankings.md)
- [Formule de classement et limites](docs/methodology.md)
- [Processus de recherche, renommages et correspondance des références](docs/research.md)
- [Données JSON](../../data/projects.json) · [Métriques JSON](../../data/metrics.json) · [Classement CSV](../../data/rankings.csv)
- [Guide de contribution](CONTRIBUTING.md)

```sh
python scripts/refresh_metrics.py   # nécessite gh connecté ou GH_TOKEN
python scripts/build.py
python -m unittest discover -s tests -v
python scripts/build.py --check
```

GitHub Actions rafraîchit chaque jour les métriques et les classements des dépôts retenus. Les ajouts de projets, catégories, fonctionnalités et décisions de licence passent par une vérification humaine. Quand une requête API est incomplète, le dernier instantané complet est conservé.

## Licences et remerciements

Le travail éditorial original et les scripts de ce catalogue sont sous [licence MIT](../../LICENSE) ; les projets liés suivent leurs propres licences. Code source visible, affirmations « open source » dans un README et licence identifiée par GitHub doivent se lire avec les conditions supplémentaires éventuelles du projet. Une licence non vérifiée n'est jamais écrite comme MIT par défaut.

L'implémentation du classement et des mises à jour reprend [awesome_bot](https://github.com/ZanePoe/awesome_bot). La découverte s'est appuyée sur [Awesome Novel Tools](https://github.com/yutingzhao1991/awesome-novel-tools) et [Awesome Novel Skills](https://github.com/UnderleveledBuilder/awesome-novel-skills) comme pistes ; chaque description finale est revérifiée sur le dépôt d'origine.

[Le journal des modifications](../../record/) conserve le texte d'origine (en chinois) tel qu'il était au moment de la vérification, afin d'auditer la source et la formulation de chaque décision.
