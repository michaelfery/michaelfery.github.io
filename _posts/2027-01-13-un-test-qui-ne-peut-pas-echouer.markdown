---
layout: post
topics: [IA]
app: bookfolio
title:  "Un test qui ne peut pas échouer ne protège rien"
description: "Lire un test permet de soupçonner qu'il ne protège rien, le casser exprès le prouve. Le cas d'une migration de base de données : une validation de schéma restée verte face à une migration qui vide une table."
date:   2027-01-13 00:00:00.000 +01:00
tags: [IA, Claude, Méthode, Android, Tests, Bookfolio]
---

Dans [l'article du 16 décembre](/2026/12/specifier-pour-un-agent-ce-qui-prescrit-ce-qui-decrit), j'ai posé une seule question à chaque scénario des user stories de [Bookfolio](/bookfolio/), mon app de suivi de lecture : **quel test échouerait si ce comportement cassait ?** La réponse se lisait dans le corps des tests, pas dans leur nom. Elle a fait apparaître des tests incapables d'échouer : deux sans aucune assertion, un autre qui compare des seuils à leurs propres constantes.

Ces trois-là se voyaient à la lecture. Mais la lecture a une limite : elle dit qu'un test semble vide, ou qu'il semble complet, sans le prouver. [L'article du 6 janvier](/2027/01/ce-que-votre-agent-ne-sait-pas-que-votre-app-fait-deja) le disait à propos de l'inventaire des fonctionnalités : un script prouve qu'un test existe, pas qu'il échouerait.

La preuve tient en un geste : casser exprès le comportement qu'un test nomme, lancer le test, le regarder échouer, puis tout remettre en place. C'est le principe des tests de mutation, appliqué à la main. Cet article raconte le cas où ce geste m'a le plus appris : une migration de base de données, et un test qui la validait, resté vert face à une version d'elle qui vidait une table.

## Une migration que rien n'exécutait

Bookfolio a eu une synchronisation des statuts de lecture avec Google Books. Désactivée en avril, elle était restée dans le code ; je l'ai retirée fin août. Avec elle partaient trois tables de la base locale, supprimées par une migration de la version 19 à la version 20 du schéma :

```kotlin
val MIGRATION_19_20: Migration = object : Migration(19, 20) {
    override fun migrate(db: SupportSQLiteDatabase) {
        db.execSQL("DROP TABLE IF EXISTS `sync_state`")
        db.execSQL("DROP TABLE IF EXISTS `pending_ops`")
        db.execSQL("DROP TABLE IF EXISTS `shelf_mapping`")
    }
}
```

Trois lignes. Elles tournent une fois chez chaque utilisateur qui met à jour, et rien ne permet de revenir en arrière.

Le jour du retrait, la migration a été vérifiée à la main : la nouvelle version installée sur un émulateur par-dessus une vraie base en version 19, les trois tables disparues, les livres, les états de lecture et le journal intacts, l'app ouverte sans plantage. Puis plus rien. Aucun test du dépôt n'exécutait cette migration, ni aucune autre. Entre son commit et son premier test, il s'est écoulé 106 jours, et treize versions ont été taguées.

Ce n'est pas propre à Bookfolio. L'inventaire d'[Almanac](/almanac/), dans l'article du 6 janvier, notait déjà : « La migration de la base a été vérifiée une seule fois, à la main, sur une vraie base. »

Le relevé des stories l'a trouvée. Dans la story de la synchronisation, le scénario de mise à jour portait « aucun » dans sa colonne Test. Le voici tel qu'il est écrit dans le dépôt, sans accents :

```gherkin
Scenario: Mise a jour depuis une version anterieure
  Given une base locale en version 19
  When l'application demarre
  Then la migration retire les tables de la synchronisation Google Books
  And les livres, etats de lecture et journal restent intacts
```

Gardez en tête ses deux dernières lignes. Elles font deux promesses différentes, et toute la suite tient dans cet écart.

## Deux tests : la structure et les données

Le ticket ouvert après le relevé demandait deux scénarios : « Les données survivent à la migration » et « Le schéma obtenu est le schéma 20 ». L'agent a écrit les deux tests dans le même fichier. Ils partent de la même base, construite en version 19 à partir du schéma exporté et remplie d'une petite bibliothèque :

- un livre, et son état de lecture : statut, progression, note, possession, note personnelle ;
- une collection qui le contient ;
- trois entrées de journal, dont une d'un type que l'app n'écrit plus depuis le retrait de la synchronisation ;
- des restes dans les trois tables à supprimer.

Le premier test migre la base avec `MigrationTestHelper`, l'outil de test de migration de Room, et la compare au schéma exporté de la version 20 :

```kotlin
helper.createDatabase(DB_NAME, 19).use { it.insertVersion19Library() }

// Validates every table, column and index against app/schemas/.../20.json, and that the
// tables 20 no longer declares are gone.
helper.runMigrationsAndValidate(
    DB_NAME,
    20,
    true,
    BookfolioDatabaseMigrations.MIGRATION_19_20,
)
```

Chaque table, chaque colonne, chaque index, et l'absence des tables retirées. À la lecture, ce test a l'air de tout couvrir. La colonne Test de la story n'en demandait d'ailleurs pas plus : « test instrumenté avec `MigrationTestHelper` sur `MIGRATION_19_20` et les schémas exportés ». Rien n'y parlait des données.

Le second ouvre la base comme l'app au démarrage, puis relit tout par les mêmes accès que l'app :

```kotlin
// Opened as the app opens it at startup: Room runs the migration, then checks the result
// against the entities compiled into the app.
val database = Room.databaseBuilder(context, BookfolioDatabase::class.java, DB_NAME)
    .addMigrations(BookfolioDatabaseMigrations.MIGRATION_19_20)
    .build()

val state = database.readingStateDao().getByIsbn(ISBN)
assertNotNull(state)
assertEquals(ReadingStatus.READING, state?.status)
assertEquals(42f, state?.progressPercent)
```

Il vérifie de la même façon le livre, la collection, les trois entrées du journal dans l'ordre, et la disparition des trois tables.

Les deux passent sur un téléphone. Deux tests verts : on pourrait s'arrêter là.

## Casser exprès

L'agent ne s'est pas arrêté là. Le ticket ne demandait rien de plus, et mes instructions non plus. Il a pourtant fait une contre-épreuve avant de committer, annoncée en une phrase : une migration qui viderait la table des états de lecture, « schéma correct, données perdues », doit faire échouer le test de données.

La mutation tient en une ligne, ajoutée après le dernier `DROP` :

```diff
             db.execSQL("DROP TABLE IF EXISTS `shelf_mapping`")
+            db.execSQL("DELETE FROM `reading_state`")
```

Une vraie migration qui ferait ça effacerait, chez chaque utilisateur qui met à jour, le statut, la progression, la note et les notes personnelles de chacun de ses livres, sans toucher aux livres eux-mêmes.

L'agent a copié le fichier, ajouté la ligne, lancé les deux tests sur le téléphone, puis remis le fichier d'origine. Résultat :

```
booksStatesCollectionsAndLogSurviveTheMigration FAIL java.lang.AssertionError
theMigratedDatabaseIsTheExportedSchema20 ok
```

Le test de données échoue. La validation de schéma reste verte.

Rien d'étonnant, une fois qu'on l'a vu : elle compare une structure. Une table vidée garde ses colonnes et ses index, et pour elle rien n'a changé. Revenez au scénario : le test de schéma vérifie la ligne `Then`, les tables retirées ont disparu. Il ignore la ligne `And`, les données restent intactes. C'est pourtant la seconde que l'utilisateur remarquerait.

L'aller-retour complet, compilation et exécution sur le téléphone comprises, a pris moins d'une demi-minute. Le message du commit garde la conclusion : « *the schema check alone would miss lost data* ».

## Ce que je n'ai pas vécu, et ce que j'aurais eu

Je n'ai perdu les données de personne. La migration qui vide une table n'a existé que le temps de la contre-épreuve. Et le test de schéma n'a jamais été seul dans le dépôt : il est né dans le même commit que le test de données, parce que le ticket demandait les deux.

Mais la suggestion de la story ne parlait que de l'outil et des schémas exportés. Un test écrit d'après elle seule aurait pu s'arrêter à la validation de schéma. J'aurais eu un test vert, cité en face d'une phrase sur les données qu'il ne vérifie pas, et complet en apparence à la relecture.

C'est toute la différence entre les deux méthodes. La lecture repère les tests visiblement vides. La contre-épreuve trouve aussi ceux qui ont l'air pleins.

## Ce que la contre-épreuve n'a pas cassé

Une mutation prouve qu'un test voit *cette* panne. Elle ne dit rien des autres, et la liste de celles que personne n'a essayées est longue.

- **Une seule mutation.** Vider les collections ou le journal n'a pas été essayé.
- **La liste des migrations.** Le test de données déclare lui-même la migration qu'il lance. Si elle manquait à la liste de l'app, rien ne le verrait. C'est une déduction tirée du code, qu'aucune mutation n'a vérifiée, et la story l'écrit : le scénario est protégé « en partie ». Dans le décompte des stories, il est passé de « sans test » à « en partie » : 89 scénarios sans test au lieu de 90, et toujours 19 entièrement protégés.
- **Une liste tenue à la main.** Deux jours plus tard, deux nouvelles migrations sont arrivées, et il a fallu allonger à chaque fois la liste écrite dans le test. Chacune a reçu sa propre paire de tests, données et schéma. Je ne trouve trace d'une contre-épreuve sur aucune des deux.
- **Hors de la CI.** Ces tests demandent un appareil. Aucun workflow ne les lance ; le script de vérification locale le fait quand un téléphone est branché.

## Du geste au script

Deux jours plus tard, sur une autre fonctionnalité (suggérer un type pour chaque livre : roman, BD, manga…), l'agent a transformé le geste en script. Quinze mutations, chacune remplaçant un bout de code par une version fausse : une limite de pages changée, l'ordre de traitement inversé, une erreur de quota qui classe le livre au lieu de le garder pour un nouvel essai. Pour chacune, le script lance les tests visés et note si l'un d'eux échoue. Les quinze ont été attrapées.

Le même commit livrait une migration de base, de la version 20 à la 21. Aucune des quinze mutations ne la visait.

Un script de mutations ne casse que ce qu'on a pensé à casser. Le choix de la panne reste le vrai travail.

## Les autres tests qui ne pouvaient pas échouer

Les trois tests repérés à la lecture, racontés dans [l'article du 16 décembre](/2026/12/specifier-pour-un-agent-ce-qui-prescrit-ce-qui-decrit), ont été corrigés le même jour. Leur ticket posait le critère en Gherkin :

```gherkin
Scénario: Un test qui peut échouer
  Étant donné un des tests listés
  Quand le comportement qu'il nomme est cassé volontairement
  Alors le test échoue
```

Chaque test corrigé a été lancé contre une implémentation cassée exprès : les seuils déplacés vers le haut et vers le bas, la progression enregistrée sans passer le livre en lecture, la wishlist sans son entrée de journal. Chacun échoue.

En août, le retrait de la synchronisation avait déjà emporté quatre tests, verts à chaque exécution, qui ne couvraient rien de ce que fait l'app.

## Ce que j'en retiens

**Lire un test permet de le soupçonner ; le casser permet de le juger.** La lecture trouve les tests sans assertion. Elle ne trouve pas un test complet qui regarde au mauvais endroit : celui-là a l'air plein.

**La mutation utile est celle qui sépare.** Une panne que tous les tests attrapent ne dit rien. « Schéma correct, données perdues » a été choisie pour passer entre les deux tests, et c'est ce qui a montré lequel protégeait vraiment l'utilisateur.

**Avec un agent, le geste ne coûte presque rien.** Moins d'une demi-minute ici, sans que je le demande. L'agent qui vient d'écrire le test a tout le contexte pour le casser avant de le livrer. Ce qui reste à l'humain, c'est de lire ce que la contre-épreuve n'a pas cassé.

## Pour démarrer

Quatre règles, quel que soit le langage :

1. **Un test ne compte qu'une fois vu échouer.** Casser le comportement qu'il nomme, le lancer, remettre le code en place.
2. **Casser ce que le test douteux ne verrait pas.** La panne qui apprend quelque chose est celle qui sépare deux tests, pas celle que tous attrapent.
3. **Pour une migration, relire les données.** Valider le schéma prouve la structure, pas le contenu.
4. **Écrire la contre-épreuve dans le commit**, avec ce qu'elle n'a pas cassé.

Le relevé du 16 décembre m'avait dit où il manquait un test. La contre-épreuve m'a dit lequel des deux tests écrits ensuite protégeait vraiment les données. Une ligne ajoutée, une demi-minute, une phrase dans un commit : c'est le prix d'un filet qu'on a vu tenir.
