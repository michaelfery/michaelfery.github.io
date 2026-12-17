---
layout: post
topics: [IA]
app: almanac
title:  "Un agent de code sans mémoire a besoin d'une carte"
description: "Un agent de code ouvre chaque session sans mémoire. L'inventaire des fonctionnalités est la carte que je lui donne, et c'est lui qui la tient à jour."
date:   2026-12-23 00:00:00.000 +01:00
tags: [IA, Claude, Méthode, Android, Tests, Almanac]
---

Un agent de code ouvre chaque session sans mémoire du projet. Il lit le code autour de la tâche qu'on lui confie, pas l'application entière. Trois erreurs en découlent, et je les ai toutes vues :

- **refaire** : il réimplémente ce qui existe déjà ailleurs, faute de l'avoir vu ;
- **casser** : il modifie un comportement qu'aucun test ne protège, et rien ne le signale ;
- **croire un document périmé** : la feuille de route d'[Almanac](/almanac/) décrivait encore un changement d'icône du lanceur qui n'existait plus dans le code. Un agent qui la lit le tient pour présent.

Aucun des documents habituels ne répond à la question qui l'intéresse : *qu'est-ce que l'app fait aujourd'hui, où est-ce dans le code, et qu'est-ce qui casserait si j'y touchais ?* Depuis la mi-novembre, deux de mes apps ont un fichier pour ça : l'**inventaire des fonctionnalités**, la carte qui manquait à l'agent. Il complète [l'article du 16 décembre](/2026/12/specifier-pour-un-agent-ce-qui-prescrit-ce-qui-decrit) sur les specs.

## Le trou entre le backlog et le code

Chaque document a déjà son rôle, et aucun n'est celui-là :

- **le backlog** dit ce qui reste à faire ;
- **la feuille de route** dit ce qu'on voulait faire, et elle se périme ;
- **les tickets fermés** gardent l'histoire, pas l'état final ;
- **le fichier d'instructions de l'agent** dit pourquoi les choses existent et ce qui a été constaté, et il grossit vite ;
- **le code** dit ce qui existe, mais pas ce qui le protège.

L'inventaire dit ce qui est là. Son en-tête, dans mon app Android TV, pose le partage en deux phrases :

> L'inventaire de ce qui existe, pour ne rien refaire, oublier ou casser. `AGENTS.md` dit pourquoi chaque chose existe et ce qui a été constaté sur les TV ; les issues GitHub disent ce qui reste à faire ; ce fichier dit ce qui est là.

## Le format : une ligne, un fichier, un test

Une ligne par fonctionnalité, rangée par écran ou par domaine. Quatre colonnes : ce qu'elle fait, le fichier à ouvrir en premier, le test qui échouerait si elle cassait, le ticket qui l'a créée. Un extrait de l'inventaire de l'app TV, colonne Code raccourcie :

| Fonctionnalité | Code | Test | Origine |
|---|---|---|---|
| « Commencer à regarder » : séries de la liste de suivi sans épisode vu, en S1E1 | `trakt/NextUpRules.kt` (`toStart`) | `NextUpRulesTest` | #41 |
| Filtre « Par service » : une rangée par service, dans l'ordre de « Mes services » | `ui/HomeScreen.kt` | aucun | #55 |
| Rafraîchissement du jeton à moins d'un jour de l'expiration, avant chaque appel et après un 401 | `trakt/TraktSession.kt` (`validToken`, `refresh`) | `TokenRulesTest` | #9 |

Le mot important est **aucun**. Une fonctionnalité sans test n'est pas passée sous silence : elle porte « aucun » en toutes lettres, et elle est reprise dans un tableau « Sans test » en tête du fichier, avec la raison pour laquelle ça compte. C'est la liste à réduire. Pour un agent, c'est surtout un avertissement avant de toucher au code : ici, rien ne vous rattrapera.

Un détail que j'aime bien : quand une fonctionnalité n'a pas de test mais a été vérifiée à la main, la colonne Test le dit, avec la date et l'appareil (« aucun ; vu sur la Philips le 2026-12-06 »). Ce n'est pas un test. C'est mieux que le silence.

## L'écrire sans inventer

Je fais écrire l'inventaire par l'agent, à partir des sources et des noms des tests. C'est rapide, et c'est risqué : un agent peut citer un chemin plausible mais faux, ou un test qui n'existe pas. Deux garde-fous :

- **un script contrôle**, une fois l'inventaire écrit, que chaque fichier et chaque test cités existent ;
- **l'en-tête dit ce qui n'a pas été vérifié**. Celui de l'app TV : « Le corps de chaque fonction n'a pas été relu ligne à ligne, l'app n'a pas été compilée ce jour-là pour cet inventaire et rien n'a été revu sur une TV. »

Le second garde-fou compte autant que le premier. Un document qui ne dit pas ce qu'il n'a pas vérifié sera lu comme prouvé, par le prochain humain comme par le prochain agent.

## Ce que l'écriture a révélé

L'inventaire n'était pas pensé comme un audit. C'en a été un.

**Dans Almanac**, le tableau « Sans test » contient une quinzaine de lignes, et certaines font froid dans le dos. Le vrai client de paiement n'est pas testé : tout ce qui est au-dessus tourne contre un faux. La migration de la base a été vérifiée une seule fois, à la main, sur une vraie base. La reprogrammation des rappels après un redémarrage aussi, et par rien depuis. Le test du PDF existe, mais il demande un appareil, et aucun workflow de CI n'en fournit. Et en comparant la feuille de route au code, l'inventaire a relevé deux écarts : le changement d'icône du lanceur, et un test cité sous un nom qu'il ne porte plus.

**Dans l'app TV**, le constat était plus simple : 93 fonctionnalités, et pas un seul test. Le tableau « Sans test » est devenu la liste de travail. Trois semaines plus tard sont arrivés les premiers tests JVM : les règles de décision sont sorties des composants liés au système, et ce que j'avais constaté à la main sur les télés est rejoué comme cas de test. Ils couvrent aujourd'hui l'essentiel de la logique qui ne dépend pas d'un écran ; restent sans test la lecture d'un site web et les écrans.

## La règle qui le garde vrai

Un inventaire n'a de valeur que s'il est juste. Sa règle d'entretien est écrite en tête du fichier, et reprise dans les instructions de l'agent :

> Il se met à jour dans le même commit que tout changement visible : une fonctionnalité ajoutée, modifiée ou retirée voit sa ligne ajoutée, corrigée ou supprimée ici.

Je ne l'ai pas inventée : elle existait déjà dans Almanac pour la note de version. L'inventaire l'a reprise telle quelle.

Ce qui rend cette règle tenable, c'est **qui** l'applique. Pour un humain, toucher un document de plus à chaque commit est la corvée qu'on abandonne au bout de quelques semaines. Pour l'agent qui vient de faire le changement, et qui en a tout le contexte, ce sont quelques lignes de plus dans le même commit. L'agent est à la fois le lecteur principal de l'inventaire et celui qui le tient à jour.

Dans l'app TV, 55 des 64 commits qui ont suivi la création de l'inventaire le touchent. Dans Almanac, il n'y a eu aucun commit depuis : la règle n'y a pas encore été mise à l'épreuve.

## Ce n'est pas une spec

On pourrait y voir une spec écrite à l'envers. La première écriture y ressemble, puisqu'on reconstitue ce que fait le code. Mais l'inventaire s'en sépare sur trois points.

- **Une spec dit ce que le code doit faire ; l'inventaire dit ce qu'il fait.** En cas d'écart, une spec donne tort au code. L'inventaire, lui, se corrige. Quand la feuille de route décrivait une icône qui n'existait plus, l'inventaire a donné raison au code.
- **Une rétro-spec est ponctuelle**, souvent écrite avant une réécriture. L'inventaire vit au rythme des commits.
- **L'inventaire n'est pas une spec du tout : c'est un index.** La spec exécutable, ce sont les tests vers lesquels il pointe.

La posture est celle des tests de caractérisation de Michael Feathers, dans *Working Effectively with Legacy Code* : décrire ce que le code fait réellement, sans prétendre que c'est correct, pour pouvoir le changer sans le casser.

## Le pont avec les user stories

[Bookfolio](/bookfolio/), mon app de suivi de lecture, n'avait pas d'inventaire mais des user stories qui décrivent le comportement livré, en Gherkin, tenues à jour par un agent. Elles disaient ce que fait l'app, sans dire ce qui le protège.

Je leur ai ajouté la colonne qui leur manquait : pour chaque scénario, le test qui échouerait s'il cassait, ou « aucun ». Un script vérifie en CI qu'aucun scénario n'est oublié et que chaque test cité existe. Le résultat est dans [l'article précédent](/2026/12/specifier-pour-un-agent-ce-qui-prescrit-ce-qui-decrit) : sur 203 scénarios, 19 entièrement protégés, et des stories qui avaient dérivé surtout là où rien ne les vérifiait.

C'est là que les deux formes se rejoignent. La story garde le détail du comportement, scénario par scénario. L'inventaire peut devenir son index : une ligne par fonctionnalité, qui renvoie à la story et au test.

## Ce que je n'ai pas encore prouvé

- **Le cas qui justifie tout.** Je n'ai pas encore observé de session où l'agent a évité de refaire ou de casser quelque chose *grâce* à l'inventaire. C'est la promesse centrale, et elle reste à démontrer. Ce que j'ai, c'est l'effet d'audit et la liste de travail.
- **Un contrôle qui n'a tourné qu'une fois.** Le script a vérifié l'inventaire le jour de son écriture. Depuis, rien ne vérifie qu'une ligne cite encore un fichier qui existe : seules les stories de Bookfolio ont ce contrôle en CI.
- **Exister n'est pas protéger.** Le script prouve qu'un test existe, pas qu'il échouerait. Sur Bookfolio, le même exercice a trouvé des tests sans aucune assertion.
- **La ligne qui devient un roman.** Dans l'app TV, la plupart des lignes font une centaine de caractères, mais la plus longue en dépasse 1 500 : elle décrit tout un écran d'accueil, animations comprises. À ce stade, l'inventaire glisse vers le journal des modifications. Il lui faut une règle de taille.
- **La taille du fichier.** Il grandit avec l'app, et chaque lecture coûte du contexte à l'agent.
- **Hors des apps.** « Une fonctionnalité » et « un changement visible » vont de soi quand il y a des écrans. Pour une bibliothèque, l'équivalent serait l'API publique ; pour un service, ses points d'entrée. Je ne l'ai pas essayé.

## Pour démarrer

Le gabarit tient en quelques lignes :

```markdown
# Ce que fait <app> aujourd'hui

L'inventaire de ce qui existe, pour ne rien refaire, oublier ou casser.
Il change dans le même commit que tout changement visible.

Écrit le <date> à partir du code au commit <sha>.
Non vérifié : <tests non lancés, rien vu sur l'appareil…>

## Sans test

| Quoi | Pourquoi ça compte | Où |
|---|---|---|

## <Écran ou domaine>

| Fonctionnalité | Code | Test | Origine |
|---|---|---|---|
```

Et quatre règles pour le tenir :

1. **Une ligne par fonctionnalité, avec son test**, ou « aucun » en toutes lettres.
2. **Un script vérifie** que tout ce qui est cité existe, et il tourne en CI, pas seulement le premier jour.
3. **Le même commit que tout changement visible**, et la règle écrite dans les instructions de l'agent, pour que ce soit lui qui l'applique.
4. **L'en-tête dit ce qui n'a pas été vérifié.**

Un agent de code a besoin d'instructions, mais aussi d'une carte de ce qui existe : ce qui est là, où, et ce qui le protège. La carte n'a pas besoin d'être belle. Elle a besoin d'être vraie, et c'est l'agent lui-même qui peut la garder vraie.
