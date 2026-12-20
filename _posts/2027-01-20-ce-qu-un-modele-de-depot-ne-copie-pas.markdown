---
layout: post
topics: [Cloud & DevOps]
title:  "Ce qu'un modèle de dépôt ne copie pas"
description: "Un modèle de dépôt GitHub transmet des fichiers, pas des réglages. Ce qui manque à l'arrivée, et comment je l'ai remis au bon endroit."
date:   2027-01-20 00:00:00.000 +01:00
img: posts/modele-de-depot-banner.png
img-alt: "Un dépôt modèle avec ses fichiers, un cadenas, une roue crantée et un check, et le nouveau dépôt qui n'en reçoit que les fichiers"
tags: [GitHub, Gouvernance, Platform Engineering, Golden path]
---

Sur une plateforme, le **dépôt modèle** est l'un des premiers outils qu'on met en place. On prépare un dépôt de référence avec la bonne arborescence, les workflows de CI, le fichier de configuration de l'application, un README à compléter, et on le marque comme modèle. Les équipes cliquent sur « Use this template », et elles partent d'un dépôt propre et conforme.

C'est du moins ce qu'on croit. Un modèle de dépôt copie **des fichiers**, pas **des réglages**. Et une bonne partie de ce qui fait qu'un dépôt est « conforme » n'est pas dans ses fichiers.

Je l'ai appris de la façon habituelle : un dépôt tout neuf, créé depuis le modèle, sur lequel aucune pull request ne pouvait être fusionnée.

## Ce qui part, et ce qui reste

Quand on crée un dépôt depuis un modèle, GitHub copie le contenu de la branche par défaut (ou de toutes les branches, si on le demande), avec un historique repris de zéro. C'est tout. Voici ce qui reste derrière :

| Ce qu'on croit hériter | Ce qui se passe réellement |
|---|---|
| Les protections de branche et les rulesets du dépôt | Non copiés : la branche principale du nouveau dépôt n'est protégée par rien |
| Les checks obligatoires avant fusion | Non copiés, puisqu'ils font partie des protections |
| Les accès des équipes et des collaborateurs | Non copiés : seuls comptent le créateur et les accès que l'organisation donne à tous ses dépôts |
| Les secrets, variables et environnements | Non copiés : les workflows sont là, mais ce dont ils ont besoin pour tourner ne l'est pas |
| Les applications GitHub installées | Non copiées si l'application est installée dépôt par dépôt |
| Les webhooks et les clés de déploiement | Non copiés |
| Les options de fusion, les étiquettes, la description, les sujets | Non copiés : on retrouve les valeurs par défaut |

Le modèle transmet donc le *contenu* d'un dépôt conforme, mais aucune des *règles* qui le rendaient conforme. Les workflows de CI arrivent bien, mais rien n'oblige à ce qu'ils passent avant de fusionner. Les fichiers qui décrivent l'application arrivent bien, mais l'équipe qui doit y travailler n'a pas ses accès.

## Le cas qui bloque tout

L'oubli le plus visible n'est pas celui qui laisse passer quelque chose. C'est celui qui **bloque tout**.

Une partie des règles ne vit pas dans le dépôt, mais au niveau de l'organisation. Un ruleset d'organisation peut exiger, sur tous les dépôts, qu'un check donné soit vert avant toute fusion. Ce check est souvent fourni par une **application** : un outil d'analyse de code, de sécurité ou de qualité, qui publie son résultat sur chaque pull request.

Or si cette application est installée dépôt par dépôt, le nouveau dépôt ne l'a pas. La règle, elle, s'applique dès sa création. Résultat : chaque pull request attend un check que personne ne viendra jamais publier. Pas de rouge, pas de message d'erreur explicite : le check reste marqué « Expected », avec la mention « Waiting for status to be reported », et rien ne vient jamais. Et une équipe qui conclut, assez logiquement, que la plateforme est cassée.

C'est la version silencieuse du problème que je décrivais dans [l'article sur la CI toujours rouge](/2027/01/une-ci-toujours-rouge-ne-signale-plus-rien) : un check qui ne dit rien sur le code. Sauf qu'ici, au lieu d'apprendre à l'ignorer, on ne peut plus rien fusionner du tout.

## Les options

J'ai vu trois façons de traiter le problème.

1. **Une liste de vérifications à suivre après la création.** Protéger la branche, ajouter les équipes, installer les applications, créer les secrets. C'est ce qu'on fait spontanément, et c'est ce qui ne tient pas : chaque étape oubliée produit un dépôt différent, et la liste vieillit plus vite que le modèle.
2. **Un script qui applique les réglages après coup**, par l'API. C'est mieux : les réglages sont écrits quelque part, et versionnés. Mais il faut que quelqu'un pense à le lancer, et il recopie dans chaque dépôt des règles qui sont, au fond, les mêmes partout.
3. **Remonter tout ce qui peut l'être au niveau de l'organisation**, et ne garder dans le modèle que ce qui est propre à un dépôt : ses fichiers.

J'ai retenu la troisième, complétée par la deuxième pour ce qui ne peut vraiment pas monter.

## La décision : le modèle porte les fichiers, l'organisation porte les règles

Le principe est simple : **une règle qui doit s'appliquer à tous les dépôts ne doit pas dépendre de la façon dont un dépôt a été créé**.

- **Les protections passent en rulesets d'organisation.** Un dépôt créé depuis le modèle, depuis zéro ou par import est protégé de la même façon dès sa première seconde.
- **Le ciblage passe par des propriétés personnalisées** plutôt que par une liste de noms de dépôts. Une règle s'applique aux dépôts qui déclarent tel type ou tel niveau de criticité, et un nouveau dépôt rejoint la bonne catégorie en remplissant une propriété, pas en attendant qu'on modifie la règle. Pour qu'aucun dépôt neuf n'y échappe, la propriété est obligatoire et a une valeur par défaut.
- **Les applications dont dépend un check obligatoire sont installées sur tous les dépôts**, pas sur une sélection. Une règle qui exige le check d'une application doit avoir la garantie que cette application est présente partout où la règle s'applique. Sinon, la règle et l'installation doivent cibler exactement le même périmètre.
- **Les accès passent par les équipes et les rôles de l'organisation**, avec un accès de base défini au niveau de l'organisation, plutôt que par des ajouts dépôt par dépôt.
- **Ce qui reste propre à un dépôt** (les secrets de l'application, ses environnements de déploiement) est créé par l'automatisation qui crée le dépôt, au même moment, et pas par une étape manuelle qui suit.

Le modèle redevient alors ce qu'il sait faire : un point de départ de fichiers. Il ne porte plus aucune promesse de conformité, parce que ce n'est plus lui qui la tient.

## Ce que j'en retiens

- **Un modèle de dépôt copie un contenu, pas une configuration.** Avant de le présenter comme un golden path, il faut lister tout ce qu'un dépôt conforme a en plus de ses fichiers.
- **Une règle de l'organisation ne doit pas dépendre du chemin de création.** Si un dépôt créé à la main échappe à la règle, la règle est au mauvais endroit.
- **Un check exigé suppose que son émetteur est présent.** Sans quoi on ne crée pas une protection, on crée un blocage, et un blocage silencieux.
- **Cibler par propriétés plutôt que par noms.** C'est ce qui permet à un dépôt neuf d'être couvert sans que personne ne touche à la règle.
- **Tester le parcours comme une équipe le vivra.** Créer un dépôt depuis le modèle, ouvrir une pull request, essayer de la fusionner. C'est le test le plus simple, et c'est celui qu'on oublie, parce qu'on a construit le modèle depuis un dépôt où tout était déjà réglé.
