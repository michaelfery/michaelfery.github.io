---
layout: post
topics: [Cloud & DevOps]
title:  "Une CI toujours rouge ne signale plus rien"
description: "Un check rouge en permanence apprend à ignorer le rouge. Deux causes que j'ai croisées, et les deux règles que j'en ai tirées."
date:   2027-01-06 00:00:00.000 +01:00
img: posts/ci-toujours-rouge-banner.png
img-alt: "Une suite de commits tous en échec, puis un job de tests vert séparé du job annexe qui écrit"
tags: [GitHub Actions, CI/CD, Gouvernance, Platform Engineering, Méthode]
---

Il y a une petite croix rouge que tout le monde a appris à ne plus voir. Elle est à côté du dernier commit de la branche principale, sur la liste des pull requests, dans la notification du matin. Elle y est depuis des semaines. « Ah, ça, c'est normal, c'est le check machin, il est toujours rouge. »

Ce jour-là, la CI a cessé de faire son travail. Pas parce qu'elle a cassé, mais parce qu'elle ne dit plus rien : un signal qui est toujours allumé ne porte aucune information. Et le jour où un vrai test casse, la croix rouge a exactement la même tête que celle de la veille.

J'ai croisé ce problème deux fois récemment, une fois sur mes projets perso, une fois à l'échelle d'une organisation GitHub entière. Les deux causes sont différentes, mais le mécanisme est le même : **un échec qui ne concerne pas le code vient se poser au même endroit que les échecs qui le concernent**. Voici les deux cas, et les deux règles que j'en ai tirées.

## Cas 1 : l'étape annexe qui n'a pas le bon droit

Sur [Bookfolio](/bookfolio/), mon app de suivi de lecture, un workflow tourne à chaque push sur `main`. Un seul job, `verify`, enchaîne tout : tests de la logique de build, analyse, lint, tests unitaires, bundle de release. Sa dernière étape envoyait le graphe des dépendances à GitHub, pour que les alertes Dependabot voient aussi les dépendances transitives, celles qu'aucun fichier du projet ne cite.

Cette étape a besoin d'écrire : l'API qui reçoit le graphe demande le droit `contents: write`. Or le workflow déclarait `contents: read` pour tous ses jobs. L'étape échouait donc avec `Resource not accessible by integration`, et comme elle faisait partie du même job que les tests, **le job entier passait au rouge**.

Résultat : depuis sa création, le 27 août, ce workflow n'avait jamais été vert. Neuf exécutions, neuf échecs, jusqu'au 16 novembre. Sur celles que GitHub permet encore de relire, les tests passaient et seule cette dernière étape échouait. Pendant près de trois mois, un test cassé n'aurait rien changé à l'affichage : la croix rouge était déjà là.

Ironie supplémentaire : l'étape qui gardait `main` au rouge devait alimenter les alertes de sécurité, et ni le graphe de dépendances ni les alertes Dependabot n'étaient activés sur le dépôt. Pendant tout ce temps, aucune alerte sur les dépendances ne pouvait arriver.

### Les options

Trois options se présentaient :

1. **Donner `contents: write` à tout le workflow.** Une ligne à changer, mais tout ce qui compile et exécute le code du projet aurait alors reçu un jeton capable d'écrire dans le dépôt.
2. **Retirer l'étape.** C'était le repli prévu si le graphe ne pouvait pas être activé : mieux vaut perdre le graphe que garder `main` rouge.
3. **Sortir l'étape dans un job à part, le seul qui écrit.**

J'ai retenu la troisième.

### La décision : isoler le droit d'écriture dans un job à part

Les droits du jeton se donnent par workflow ou par job, jamais par étape. Une étape qui doit écrire ne peut pas recevoir ce droit seule : il lui faut son propre job. Voici le workflow corrigé, simplifié :

```yaml
permissions:
  contents: read              # par défaut, personne n'écrit

jobs:
  verify:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v5
      # tests, analyse, lint, bundle de release

  dependency-graph:
    needs: verify
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    permissions:
      contents: write         # le seul job qui écrit
    steps:
      - uses: actions/checkout@v5
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '17'
      - uses: gradle/actions/dependency-submission@v4
```

Le même jour, j'ai activé le graphe de dépendances et les alertes sur le dépôt. Le workflow est passé au vert le soir même.

Deux bénéfices au passage :

- **l'échec dit ce qu'il est** : si l'envoi du graphe casse un jour, c'est le job « Submit dependency graph » qui passera au rouge, pas `verify`. On saura tout de suite que le code n'est pas en cause ;
- **le droit d'écriture est confiné** : il ne concerne plus qu'un job, qui ne tourne que sur `main`. Les tests, l'analyse et le bundle gardent un jeton en lecture seule.

Et le graphe, enfin envoyé, a servi. Il a remonté 58 alertes, dont 55 concernaient des outils de build et de test, rien de ce qu'un utilisateur installe. Dans ce qui part vraiment dans l'application, il y avait une version ancienne de Guava, amenée par Firebase Analytics, et ses trois failles connues. Aucune ne touchait l'app, mais la mise à jour ne coûtait rien : elle a été faite le 20 novembre, et le graphe envoyé ne porte plus que ce qui part en production.

## Cas 2 : les workflows imposés à toute l'organisation

Le second cas est à l'échelle d'une organisation. Avec les **rulesets d'organisation**, GitHub permet d'exiger qu'un workflow passe sur tous les dépôts avant toute fusion. Le workflow est écrit une seule fois, dans un dépôt central, et appliqué partout. C'est exactement ce qu'on cherche quand on veut une règle commune sans demander à chaque équipe de copier un fichier.

Certaines vérifications ne devraient pas dépendre de la bonne volonté de chaque équipe : des contrôles de sécurité, de conformité ou de conventions de dépôt, que l'on veut identiques partout.

Le piège est venu d'un endroit inattendu : **le dépôt central lui-même**. Il fait partie de l'organisation, donc du périmètre de la règle. Les workflows obligatoires s'y déclenchent aussi. Or ce dépôt ne contient pas ce qu'ils vérifient : il contient les workflows, pas une application. Ils échouaient donc systématiquement, sur chaque PR du dépôt qui les héberge.

Le dépôt où l'on fait évoluer les règles de CI était donc justement celui où la CI était toujours rouge. Difficile de faire plus mauvais exemple.

### Les options

1. **Exclure le dépôt central de la règle**, dans la cible du ruleset. Simple, mais c'est une exception de plus à maintenir, et elle ne couvre que ce dépôt-là.
2. **Ne pas déclencher le workflow sur ce dépôt**, avec un filtre de chemins ou d'événements. Les déclencheurs ne savent pas exprimer « partout sauf ici » de façon fiable.
3. **Faire vérifier au workflow qu'il est à sa place avant de faire quoi que ce soit.**

J'ai retenu la troisième, encore une fois parce qu'elle met la règle au bon endroit : c'est le workflow qui sait ce qu'il vérifie, donc c'est lui qui sait s'il a quelque chose à vérifier.

### La décision : chaque workflow vérifie qu'il est à sa place

Un premier job, très court, regarde si le dépôt contient ce que le workflow est censé contrôler. Les jobs suivants ne s'exécutent que si la réponse est oui.

```yaml
jobs:
  a-sa-place:
    runs-on: ubuntu-latest
    outputs:
      applicable: {% raw %}${{ steps.check.outputs.applicable }}{% endraw %}
    steps:
      - uses: actions/checkout@v4
      - id: check
        run: |
          if [ -f "fichier-attendu.yml" ]; then
            echo "applicable=true" >> "$GITHUB_OUTPUT"
          else
            echo "applicable=false" >> "$GITHUB_OUTPUT"
            echo "::notice::Rien à vérifier dans ce dépôt, contrôle ignoré."
          fi

  verifier:
    needs: a-sa-place
    if: needs.a-sa-place.outputs.applicable == 'true'
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: ./verifier.sh
```

Un détail rend ce schéma utilisable avec des checks exigés : **un job ignoré par une condition `if` est compté comme réussi**. Il ne bloque pas la fusion. Le dépôt central repasse au vert, et le jour où quelqu'un y ajoute par erreur ce que le workflow contrôle, la vérification s'y applique d'elle-même.

J'ai préféré tester ce que contient le dépôt plutôt que son nom. Un nom de dépôt en dur dans un workflow, c'est une exception qui casse au premier renommage, et elle ne dit pas *pourquoi* le dépôt est exclu.

## Ce que j'en retiens

- **Un check rouge en permanence est pire qu'un check absent.** Absent, on sait qu'on n'est pas protégé. Rouge en permanence, on croit l'être, et on a appris à ignorer exactement le signal qui devrait nous arrêter.
- **Un check ne doit échouer que pour une raison qui concerne le code.** Tout ce qui est annexe (envoyer un graphe, publier, notifier) va dans un job à part, avec ses propres droits.
- **Les droits se donnent par job, pas par étape.** Une étape qui doit écrire mérite son propre job : la CI devient plus lisible et plus sûre en même temps.
- **Une règle imposée partout doit savoir dire « je n'ai rien à faire ici ».** C'est au workflow de le décider, d'après ce que contient le dépôt, pas à une liste d'exceptions tenue à la main.
- **Le dépôt qui porte la règle est aussi soumis à la règle.** C'est le premier endroit à vérifier quand on déploie quelque chose à l'échelle d'une organisation.

Côté équipe plateforme, j'en ai tiré une habitude simple : un check rouge qui dure n'est pas un bruit de fond, c'est un incident. Il a un propriétaire, un ticket et une échéance, comme n'importe quelle panne. Parce que ce qu'il casse n'est pas un build, c'est la confiance des équipes dans le signal que la plateforme leur donne.
