# Périmètre et catégories

## Ce qui entre au catalogue

Sont retenus les outils qui aident directement la conception romanesque, la création des personnages et de l'univers, la génération long format par chapitres, le suivi de l'état du récit, la révision et l'adaptation en scénario. Les projets adjacents fournis par l'utilisateur sont conservés avec leurs frontières signalées, par exemple la révision d'articles généraux ou les explications de films.

Un faible nombre d'étoiles n'est jamais un motif d'exclusion. Chaque entrée dispose au minimum d'un dépôt localisable, d'une source vérifiable pour l'usage et d'une catégorie claire. Les simples pages de promotion, les lecteurs purs, les sites de téléchargement de romans, les CMS de fiction ordinaires et les API de modèles générales sans lien avec l'écriture n'entrent pas dans le catalogue principal. Un dépôt sans licence déclarée peut rester comme indice, mais n'est jamais présumé sous licence ouverte.

## Les sept catégories principales

| Catégorie principale | Critère de décision | Entrées et sorties typiques |
| --- | --- | --- |
| Logiciels et ateliers d'écriture de romans | L'entrée principale est un éditeur ou un espace de projet ; l'humain participe en continu à l'écriture et à la relecture | Inspiration/manuscrit → bible, plans, chapitres candidats, versions révisées |
| Agents d'écriture automatisés et moteurs de création | La valeur principale est un flux exécutable de génération, de relecture, de suivi d'état ou d'opérations sur fichiers | Objectif/plan → exécutions multi-étapes et produits par chapitre |
| Skills et cadres méthodologiques pour le long format | Le livrable principal est un Skill, des prompts, des règles ou des documents de processus destinés à un agent externe | Matériaux de l'utilisateur + agent hôte → un processus d'écriture exécuté selon la méthode |
| Extraction de style et modélisation de voix | Le travail principal consiste à distiller des règles stylistiques structurées, des repères statistiques ou des Skills de voix à partir d'extraits ou d'entretiens | Corpus d'auteur ou entretiens → profil de style structuré et Skill d'écriture réutilisable |
| Révision stylistique et contrôle qualité | Le travail principal consiste à diagnostiquer ou réécrire un texte existant | Manuscrit → localisation des problèmes, suggestions de réécriture ou versions révisées |
| Scénarios, adaptation en mini-drames et explications de films | Les sorties s'orientent scénario, structure d'épisode, scènes, storyboard ou commentaire | Roman/récit/film → scénario ou matériel de production de commentaires |
| Outils d'évaluation de l'écriture créative | L'objectif principal est d'évaluer des modèles ou des méthodes, pas de fournir un éditeur quotidien aux auteurs | Modèles et tâches → livrables d'évaluation |

Chaque entrée n'a qu'une seule catégorie principale, pour éviter les doubles comptages ; le champ « forme » précise ensuite application de bureau, atelier web, CLI, Skill, méthodologie ou cadre d'évaluation. Un projet multifonctions est classé selon son entrée et ses produits principaux, sans que cela signifie qu'il ne couvre qu'une étape.

## Frontières à distinguer

- Un Skill est une ressource qui fait travailler un hôte selon un processus, pas un logiciel autonome avec modèle intégré.
- Mémoire de long terme, RAG, tables d'état des personnages et registres de fils rouges suivent des informations différentes ; la présence de ces mots ne signifie pas que les contradictions ont disparu.
- « Peut générer beaucoup de chapitres » et « ces chapitres atteignent une qualité publiable » ne sont pas la même conclusion.
- Détemplatisation, réparation de la structure narrative, lissage grammatical et direction littéraire ont chacun leurs objectifs ; le déclenchement d'une règle ne prouve pas qu'un texte est écrit par une IA.
- L'extraction de style modélise le point de vue, le rythme des phrases et les dialogues ; imiter une cadence d'écriture n'équivaut pas à copier l'intrigue ou l'univers d'une œuvre source.
- Sauvegarder ses textes en local n'équivaut pas à l'absence totale d'envoi du manuscrit quand on appelle un modèle distant.
- L'adaptation en mini-drame, le scénario original et l'explication de films ne sont pas la même tâche d'écriture ; les fiches conservent la distinction.
- Une nouvelle branche en développement, une version d'aperçu ou une roadmap n'héritent pas automatiquement de toutes les capacités des versions ou vidéos de démonstration antérieures.

## Correspondance des références de cette passe

Tous les projets de référence dédupliqués sont couverts. `Denova` correspond à `alfredxw/denova`, `easy-writing` correspond à `yilujian/easy-writing` et l'utilisateur a confirmé qu'`ai-juben` correspond à `VanGong1999/juben`. Le doublon `Nanako0129/sepia -g` est traité comme un seul projet : `-g` ne fait pas partie du nom du dépôt et ne déclenche aucune installation.

Références d'origine et résultats de positionnement dans [seed-references.json](../../../data/seed-references.json). Preuves fonctionnelles et remarques de licence dans [le détail des projets](projects.md).
