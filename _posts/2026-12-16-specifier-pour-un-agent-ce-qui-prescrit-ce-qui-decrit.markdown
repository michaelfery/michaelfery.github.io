---
layout: post
topics: [IA]
title:  "Spécifier pour un agent de code : ce qui prescrit, ce qui décrit"
description: "Cinq projets perso menés avec Claude Code, quatre façons de les spécifier. Ce qui a tenu, ce qui a dérivé, et la question qui a tout révélé."
date:   2026-12-16 00:00:00.000 +01:00
tags: [IA, Claude, Méthode, Android, Tests]
---

Le spec-drivent-development ou développement piloté par les specs revient en force avec les agents de code : on écrit la spec, on la donne à l'agent, il code. Sur le papier, c'est simple. En pratique, « spec » recouvre des documents qui n'ont presque rien en commun.

En neuf mois, j'ai travaillé sur cinq projets perso avec Claude Code : trois apps Android publiées, [Bookfolio](/bookfolio/), [Almanac](/almanac/) et [Luciole](/luciole/), une app Android TV que je n'utilise que chez moi, et un prototype de balades à défis. Je n'avais aucun plan d'ensemble sur la façon de les spécifier. Après coup, j'en compte quatre, très différentes. Chacune a bien marché sur un projet et dérivé sur un autre.

Cet article les compare. Il se termine par une question toute simple, posée à chaque scénario d'une app en production, qui a révélé en une passe des specs périmées, deux bugs et des tests incapables d'échouer.

## Deux questions pour ranger une spec

Birgitta Böckeler a proposé en octobre 2025, sur le site de Martin Fowler, une typologie qui sert de référence : [*Understanding Spec-Driven-Development*](https://www.martinfowler.com/articles/exploring-gen-ai/sdd-3-tools.html). Elle distingue trois niveaux :

- **spec-first** : la spec est écrite avant le code, pour la tâche en cours ;
- **spec-anchored** : la spec est gardée après la tâche, et modifiée quand la fonctionnalité évolue ;
- **spec-as-source** : seule la spec est modifiée par l'humain, qui ne touche plus jamais au code.

Elle note que toutes les approches qu'elle a trouvées sont *spec-first*, et que la façon d'entretenir la spec dans le temps reste « *often left vague or totally open* ».

C'est précisément là que mes projets divergent. Pour les ranger, j'ai eu besoin de deux questions :

1. **Quand** la spec est-elle écrite : avant le code, après, ou en continu ?
2. **Que dit-elle** : ce que le code *doit* faire, ou ce qu'il *fait* ?

La seconde question, la typologie ne la pose pas. C'est pourtant elle qui fait la différence.

## Luciole : cadrer avant le code, et ne jamais réécrire une décision

Luciole est une app d'histoires du soir lues à voix haute par un parent, où l'enfant fait des choix. Le projet a des contraintes fortes : un public d'enfants, aucun serveur, aucune donnée collectée, un fonctionnement entièrement hors ligne. C'est le projet le plus spécifié des cinq.

La première section du `CLAUDE.md` du dépôt est un interdit :

> Tu ne commences pas à coder tant que l'interview de cadrage n'est pas faite.

L'agent lit un dossier de cadrage (brief produit, contraintes, périmètre du prototype), puis **me pose les questions de cadrage lui-même**, par lots de trois au plus, avec pour chacune une option par défaut argumentée. La consigne la plus importante tient en une phrase :

> Tu ne substitues jamais ton hypothèse à une décision produit non prise.

Chaque réponse devient une décision courte (contexte, décision, conséquence) dans `docs/DECISIONS.md`. Une décision n'est jamais réécrite : une décision revue en crée une nouvelle, qui remplace l'ancienne. Le fichier en compte aujourd'hui 97. J'ai décrit le même principe, sous une autre forme, dans l'article [« Tranché, Hypothèse, Ouvert »](/2026/12/journal-de-decisions-tranche-hypothese-ouvert).

L'élément le plus intéressant est ailleurs : le tableau des contraintes non négociables a une colonne de plus que d'habitude.

| # | Contrainte | Test de conformité |
|---|---|---|
| C1 | Aucun backend. Rien à héberger, rien à opérer, aucun secret côté client. | Aucun appel réseau dans le code applicatif. |
| C3 | Aucune donnée personnelle collectée, aucune analytics, aucun SDK tiers de tracking. | Aucune dépendance analytics dans les `build.gradle`. |
| C5 | Coût marginal nul par histoire lue. | Pas d'appel API payant, ni au build ni au runtime de l'app. |

Trois de ces contraintes sont devenues des vérifications qui font échouer le build, dès le squelette du projet, avant la première fonctionnalité : aucune permission réseau dans le manifeste fusionné (une seule exception, tranchée plus tard et vérifiée elle aussi), aucune bibliothèque d'analytics ni client HTTP dans l'arbre des dépendances, un APK sous son budget de poids. Pas toutes : le fonctionnement en mode avion reste un test manuel scripté.

**Ce qui s'est passé ensuite** est instructif. Le brief produit n'a connu qu'un seul commit. Le plan de lotissement a cessé d'évoluer début octobre, deux semaines après le début du projet. Le journal de décisions, lui, est de loin le fichier le plus modifié du dépôt : près de trois fois plus que le suivant. Et la seule partie de la spec initiale qui est restée vraie sans effort, c'est celle qu'un test vérifie.

## L'app TV : les essais d'abord, et le cahier des charges quand même dépassé

Le deuxième projet est un compagnon de visionnage pour Android TV : il répond à « je lance quoi ce soir ? », ouvre l'épisode dans le bon service et le marque comme vu.

L'idée de départ était un suivi entièrement automatique : l'app devinerait ce qui passe à l'écran. Elle n'a pas survécu aux premiers essais : on ne peut pas compter sur les services pour dire au système quel épisode ils lisent, et rien d'autre n'est lisible sans root. Ça ne se devine pas : ça se mesure, selon le modèle de télé, selon les services.

Le produit a donc pivoté avant la première ligne de code de l'app : c'est elle qui lance l'épisode, elle sait donc ce qui est regardé. J'ai écrit le cahier des charges à ce moment-là, après les essais, avec le statut « brouillon à valider ».

Il a pourtant été dépassé à son tour, et la première fois le jour même : un nouvel essai a montré que trois services publient bien quelque chose de l'épisode lu. Ensuite, chaque essai changeait un détail : un service publie l'épisode lu, un autre un identifiant sans durée, un troisième rien du tout. Ces résultats sont allés dans un **journal de constats**, dans le fichier d'instructions de l'agent, chacun daté, avec la télé et le service concernés. Moins d'un mois plus tard, le cahier des charges a été réécrit en grande partie, avec un nouvel en-tête :

> Statut : décrit le produit tel qu'il est, en usage personnel.

Le document n'a pas été abandonné : il a changé de nature. Il prescrivait, il décrit.

## Le prototype : pas de spec du tout

Le troisième projet, un prototype de balades à défis générés depuis la carte, n'a aucun document de spécification. Il a avancé autrement :

- des **scripts d'essai** en Python ont validé l'idée (générer des défis à partir de vraies données cartographiques) avant toute ligne de code Android ;
- un **plan en huit étapes**, chacune montrée sur le téléphone et validée avant la suivante, avec un commit par étape validée ;
- un fichier de contexte où chaque décision et chaque mesure est datée, et où « non vu » et « non vérifié » sont écrits en toutes lettres.

Pour un prototype dont la question est « est-ce que ça vaut le coup ? », c'était la bonne forme. Une spec aurait figé des réponses que seuls les essais pouvaient donner.

## Bookfolio et Almanac : décrire ce qui existe

Bookfolio, mon app de suivi de lecture, a pris le chemin inverse de Luciole. Le code a commencé deux jours avant les user stories. Les premières stories ont donc été écrites à partir du code existant, avec une section au nom révélateur : « Portée observée ». C'est une rétro-spec.

Puis une règle est venue, écrite dans le dépôt quand le backlog est passé dans les issues GitHub :

> Une issue pour ce qu'on voudrait faire, une user story pour ce que l'application fait.

Les stories décrivent le comportement livré, en Gherkin. Un agent dédié, « Story Alignment », passe après la QA et met à jour les stories touchées ; une tâche ne peut pas être close si la documentation n'est pas alignée. Les stories ont vécu : celle de l'ajout par ISBN en est à sa dixième version.

Almanac, mon app d'entretien du logement, a suivi le même mouvement sous une autre forme : un **inventaire des fonctionnalités**, une ligne par fonctionnalité avec le fichier à ouvrir et le test qui la protège. J'y consacre le prochain article, début janvier.

## Les quatre formes côte à côte

| Forme | Quand | Ce qu'elle dit | Qui la tient à jour | Ce qui la vérifie |
|---|---|---|---|---|
| Cadrage et décisions | avant le code | ce qui doit être | personne, on ajoute | les tests de conformité |
| Cahier des charges anticipé | avant le code | ce qui doit être | personne : il se périme | rien |
| Essais et constats | en continu | ce qui a été vu | l'agent, en datant | l'humain, sur l'appareil |
| Stories ou inventaire | après le code | ce qui est | l'agent, au fil des commits | ? |

La dernière case est restée vide pendant des mois. C'est elle qui a fini par poser problème.

## La question qui a tout révélé

Les stories de Bookfolio décrivaient le comportement livré, et un agent les tenait à jour. Mais leur Gherkin n'est pas exécuté, et presque aucune ne citait de test. Rien ne disait si une story était encore vraie.

J'ai donc posé une seule question à chaque scénario : **quel test échouerait si ce comportement cassait ?** Pas le test dont le nom ressemble, celui qui échouerait vraiment, lu dans son corps. Plusieurs agents ont fait le relevé en parallèle, story par story, avec un abonnement Claude qui prend cher, et un petit script vérifie le format : une ligne par scénario, un test cité qui existe, le bon type.

Sur 203 scénarios :

- **19** sont entièrement protégés ;
- **94** le sont en partie (la règle métier est testée, pas ce que l'écran affiche, par exemple) ;
- **90** n'ont aucun test.

Le relevé a fait apparaître trois choses d'un coup.

**Des stories périmées.** Seize stories sur vingt-quatre décrivent au moins un comportement retiré ou modifié : une synchronisation supprimée en août encore décrite, une refonte de la fiche détail jamais reportée dans son Gherkin, un scan censé ajouter le livre qui n'ouvre en fait qu'un aperçu. Presque tous ces écarts portent sur des scénarios sans test ou protégés en partie. Les rares scénarios entièrement protégés qui ont dérivé l'ont fait autrement : le test garde la règle, la phrase garde un déclencheur ou un contexte qui a changé.

**Des bugs.** En mettant la phrase de la story en face du code, deux bugs sont apparus. Le premier est simple : une carte d'objectif annuel affichée même quand l'objectif est désactivé. La story avait raison, le code avait tort. Le second est plus instructif. La story dit qu'un livre supprimé depuis sa fiche quitte toutes ses collections, et un test le vérifie. Mais on peut aussi retirer un livre depuis la liste de la bibliothèque, et ce chemin-là, ni décrit ni testé, le laisse dans ses collections.

**Des tests qui ne peuvent pas échouer.** Deux tests sans aucune assertion, restes d'une fonctionnalité supprimée. Un test qui compare les seuils d'une règle à leurs propres constantes : changer la valeur ne casse rien.

Une spec qui décrit, même tenue à jour par un agent, dérive donc elle aussi. Et elle dérive en silence, précisément là où rien ne la vérifie. Chaque story porte maintenant une section « Tests », et la CI vérifie que chaque scénario y a sa ligne.

## Ce que j'en retiens

**Le type d'incertitude choisit la forme de la spec.**

- Quand l'incertitude porte sur le **produit** et que les contraintes sont fortes, cadrer avant le code se justifie. À condition de faire mener l'entretien par l'agent sans le laisser répondre à ma place, et de donner un test à chaque contrainte.
- Quand l'incertitude est **technique** (ce que la plateforme laisse faire), une spec écrite d'avance ne survit pas, même écrite après les premiers essais. On essaie, on note ce qu'on constate, et on écrit le document après, pour décrire.
- Quand le produit est **livré**, le besoin devient de décrire l'existant et de le tenir à jour. C'est là que l'agent change l'équation : il fait la mise à jour dans le même commit que le changement, ce qu'un humain abandonne au bout de quelques semaines.

Par rapport à la typologie de Böckeler, mes projets sont *spec-first* au départ, mes stories sont *spec-anchored*, et rien n'est *spec-as-source*. Mais le cas qui m'a le plus appris n'y figure pas : **la spec conservée qui passe de prescrire à décrire**. Elle ne dit plus ce que le code doit faire, elle dit ce qu'il fait. Et elle a alors besoin d'autre chose qu'une relecture pour rester vraie.

## Pour démarrer

Quatre règles, valables quelle que soit la forme choisie :

1. **Chaque document a un seul rôle.** Pourquoi (les décisions), ce qui reste à faire (les issues), ce qui existe (la description), ce qu'on a constaté (le journal). Un document qui mélange deux rôles finit par mentir sur l'un des deux.
2. **Une contrainte n'est spécifiée que si un test échoue quand on ne la respecte pas.** Le reste est une intention.
3. **Un document écrit avant le code dit quand il cesse d'être vrai.** Un statut, une date, un « remplacé par ». Sinon l'agent le lira comme actuel.
4. **Une description dit quel test la protège**, et écrit « aucun » quand il n'y en a pas.

Cinq projets perso, un seul développeur, surtout des apps Android : c'est une hypothèse tirée de peu de cas, pas une loi. Mais la quatrième règle, je l'applique désormais partout. Elle coûte une colonne, et c'est la seule qui m'ait montré, en une passe, où mes specs avaient cessé de dire vrai.
