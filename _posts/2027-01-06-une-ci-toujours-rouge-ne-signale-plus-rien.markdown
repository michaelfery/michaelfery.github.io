---
layout: post
topics: [Cloud & DevOps]
title:  "Une CI toujours rouge ne signale plus rien"
description: "Un check rouge en permanence apprend à ignorer le rouge. Deux causes que j'ai croisées, et les deux règles que j'en ai tirées."
date:   2027-01-06 00:00:00.000 +01:00
img: posts/ci-toujours-rouge-banner.png
img-alt: "Une suite de commits tous en échec, puis un job de tests vert séparé du job annexe qui publie un commentaire"
tags: [GitHub Actions, CI/CD, Gouvernance, Platform Engineering, Méthode]
---

Il y a une petite croix rouge que tout le monde a appris à ne plus voir. Elle est à côté du dernier commit de la branche principale, sur la liste des pull requests, dans la notification du matin. Elle y est depuis des semaines. « Ah, ça, c'est normal, c'est le check machin, il est toujours rouge. »

Ce jour-là, la CI a cessé de faire son travail. Pas parce qu'elle a cassé, mais parce qu'elle ne dit plus rien : un signal qui est toujours allumé ne porte aucune information. Et le jour où un vrai test casse, la croix rouge a exactement la même tête que celle de la veille.

J'ai croisé ce problème deux fois récemment, une fois sur mes projets perso, une fois à l'échelle d'une organisation GitHub entière. Les deux causes sont différentes, mais le mécanisme est le même : **un échec qui ne concerne pas le code vient se poser au même endroit que les échecs qui le concernent**. Voici les deux cas, et les deux règles que j'en ai tirées.

## Cas 1 : l'étape annexe qui n'a pas le bon droit

Le workflow était classique : compiler, lancer les tests, puis publier un résumé dans la pull request. La dernière étape a besoin d'écrire dans la PR. Elle utilise donc le jeton fourni par GitHub Actions, avec le droit d'écriture sur les pull requests.

Et dans certains cas, ce droit n'existe tout simplement pas. Sur une PR ouverte par **Dependabot** ou depuis un **fork**, GitHub donne au workflow un jeton en lecture seule, quoi que dise le fichier. C'est voulu, et c'est une bonne chose : on ne veut pas qu'un code venu de l'extérieur puisse écrire dans le dépôt. Mais la conséquence est simple : l'étape de commentaire échoue, et comme elle fait partie du même job que les tests, **le job entier passe au rouge**.

Résultat, sur toutes les PR de mise à jour de dépendances, le check était rouge. Que les tests passent ou non. On a fini par fusionner ces PR « malgré le rouge », par habitude. Et une PR de mise à jour qui cassait réellement un test aurait eu exactement la même allure.

### Les options

J'ai envisagé trois façons de m'en sortir :

1. **Mettre `continue-on-error: true` sur l'étape de commentaire.** C'est la plus rapide, et c'est celle qu'on trouve partout. Mais elle cache l'échec au lieu de le traiter : le jour où le commentaire casse pour une autre raison, personne ne le saura.
2. **Ne pas lancer l'étape quand le jeton est en lecture seule**, avec une condition sur l'auteur de la PR ou sur l'origine de la branche. Ça marche, mais la condition devient vite une liste d'exceptions à maintenir.
3. **Séparer les responsabilités : un job qui vérifie, un job qui écrit.**

J'ai retenu la troisième.

### La décision : isoler le droit d'écriture dans un job à part

Le job qui compile et teste n'a besoin que de lire le code. C'est lui, et lui seul, qui porte le check que l'on exige avant de fusionner. Le droit d'écriture est déplacé dans un second job, qui dépend du premier et ne fait que publier.

```yaml
permissions:
  contents: read            # par défaut, personne n'écrit

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: ./build.sh && ./test.sh
      # le résumé est produit ici, mais pas publié
      - uses: actions/upload-artifact@v4
        with:
          name: resume
          path: resume.md

  publier-resume:
    needs: test
    if: always()
    runs-on: ubuntu-latest
    permissions:
      pull-requests: write  # le seul job qui écrit
    steps:
      - uses: actions/download-artifact@v4
        with:
          name: resume
      - run: gh pr comment "$PR" --body-file resume.md
        env:
          GH_TOKEN: {% raw %}${{ github.token }}{% endraw %}
          PR: {% raw %}${{ github.event.pull_request.html_url }}{% endraw %}
```

Pour les PR venues d'un fork, où même un job séparé ne reçoit pas le droit d'écriture, la même idée se prolonge avec un workflow distinct déclenché par `workflow_run`, qui s'exécute dans le contexte du dépôt et publie le résumé une fois les tests terminés.

Désormais, sur une PR de Dependabot, le job `test` dit la vérité sur le code. Le job `publier-resume` peut échouer faute de droit, mais il n'est pas exigé pour fusionner, et son échec dit bien ce qu'il est : « je n'ai pas pu commenter », pas « le code est cassé ».

Il y a un bénéfice de sécurité au passage : le droit d'écriture n'est plus accordé au job qui exécute le code de la PR, mais à un job qui se contente de publier un fichier.

## Cas 2 : les workflows imposés à toute l'organisation

Le second cas est à l'échelle d'une organisation. Avec les **rulesets d'organisation**, GitHub permet d'exiger qu'un workflow passe sur tous les dépôts avant toute fusion. Le workflow est écrit une seule fois, dans un dépôt central, et appliqué partout. C'est exactement ce qu'on cherche quand on veut une règle commune sans demander à chaque équipe de copier un fichier.

Certaines vérifications ne devraient pas dépendre de la bonne volonté de chaque équipe : des contrôles de sécurité, de conformité ou de conventions de dépôt, que l'on veut identiques partout.

Le piège est venu d'un endroit inattendu : **le dépôt central lui-même**. Il fait partie de l'organisation, donc du périmètre de la règle. Les workflows obligatoires s'y déclenchent aussi. Or ce dépôt ne contient pas ce qu'ils vérifient : il contient les workflows, pas une application. Ils échouaient donc systématiquement, sur chaque PR du dépôt qui les héberge.

Le dépôt où l'on fait évoluer les règles de CI était donc justement celui où la CI était toujours rouge. Difficile de faire plus mauvais exemple.

### Les options

1. **Exclure le dépôt central de la règle**, dans la cible du ruleset. Simple, mais c'est une exception de plus à maintenir, et elle ne couvre que ce dépôt-là.
2. **Ne pas déclencher le workflow sur ce dépôt**, avec un filtre de chemins ou d'événements. Les déclencheurs ne savent pas exprimer « partout sauf ici » de façon fiable.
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
- **Un check exigé ne doit échouer que pour une raison qui concerne le code.** Tout ce qui est annexe (publier, commenter, notifier) va dans un job à part, non exigé, avec ses propres droits.
- **Le droit d'écriture est une responsabilité à part.** L'isoler dans un job dédié rend la CI plus lisible et plus sûre en même temps.
- **Une règle imposée partout doit savoir dire « je n'ai rien à faire ici ».** C'est au workflow de le décider, d'après ce que contient le dépôt, pas à une liste d'exceptions tenue à la main.
- **Le dépôt qui porte la règle est aussi soumis à la règle.** C'est le premier endroit à vérifier quand on déploie quelque chose à l'échelle d'une organisation.

Côté équipe plateforme, j'en ai tiré une habitude simple : un check rouge qui dure n'est pas un bruit de fond, c'est un incident. Il a un propriétaire, un ticket et une échéance, comme n'importe quelle panne. Parce que ce qu'il casse n'est pas un build, c'est la confiance des équipes dans le signal que la plateforme leur donne.
