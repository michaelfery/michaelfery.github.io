---
layout: prose
title: "Politique de confidentialité de Bookfolio"
description: "Ce que l'application Bookfolio fait de vos données. Réponse courte : pas de serveur Bookfolio ; votre bibliothèque est sur votre téléphone, plus la sauvegarde Android, Google Drive si vous activez la synchronisation, et la télémétrie seulement si vous l'activez."
permalink: /bookfolio/privacy/
redirect_from: /bookfolio/privacy-fr/
translation_key: bookfolio-privacy
---

# Politique de confidentialité de Bookfolio

*Dernière mise à jour : 2 janvier 2027*


Bookfolio est une application de suivi de lecture. Cette page décrit ce
qu'elle fait de vos données. Elle est plus longue que nous ne le voudrions,
parce que l'application parle à Google de plusieurs façons, et que chacune
mérite une phrase claire.

---

## En une phrase

**Il n'existe aucun serveur Bookfolio et aucun compte Bookfolio.** Votre
bibliothèque vit sur votre téléphone. Des copies en sortent dans trois cas :
la sauvegarde d'Android, active par défaut ; la synchronisation Google Drive,
si vous l'activez ; la télémétrie, si vous l'activez, qui ne contient pas vos
livres. Pour trouver un livre, sa fiche et sa couverture, l'application envoie
vos termes de recherche, ou l'ISBN, le titre et l'auteur du livre, à des
catalogues publics : Google Books d'abord, puis ceux listés plus bas. Si vous
lui partagez la page web d'un livre, elle peut aussi lire cette page.

---

## Ce que l'application enregistre, et où

Tout est stocké **localement sur votre appareil**, dans des fichiers que seule
Bookfolio peut lire :

| Donnée | Où |
|---|---|
| Les livres que vous ajoutez : titre, auteurs, éditeur, année, ISBN, catégories, résumé, adresse de la couverture | base de données locale (`bookfolio.db`) |
| Vos lectures : statut (À lire, En cours, Lu, DNF), dates de début et de fin, pages lues, note, notes, wishlist, possédé | même base |
| Vos collections | même base |
| Vos prêts et emprunts : le livre, le nom que vous indiquez (une personne, une médiathèque), les dates de prêt et de retour | même base |
| Votre journal d'activité | même base |
| Vos recherches récentes | même base |
| Vos réglages : thème, couleur d'accent, rappels, objectif annuel, choix de télémétrie | préférences locales (`bookfolio_prefs.xml`) |
| Le jeton d'autorisation Google, si vous avez connecté Google | un espace chiffré, séparé des fichiers ci-dessus |
| Les couvertures, une fois téléchargées | le cache d'images de l'application |

Rien de tout cela n'est transmis à l'auteur de l'application, ni consultable
par lui.

**Le nom d'une autre personne.** Pour un prêt, vous tapez un nom ou vous le
choisissez dans vos contacts. Dans ce second cas, c'est le téléphone qui
affiche la liste : Bookfolio ne lit que le nom du contact choisi, ni son
numéro, ni son adresse, ni les autres contacts. Ce nom est gardé avec le prêt,
y compris dans l'historique une fois le livre rendu. Il suit la base de données
dans les deux sauvegardes décrites plus bas, celle d'Android et l'archive
Google Drive ; l'application ne l'envoie nulle part ailleurs. Il disparaît de
l'application quand vous effacez le prêt ou retirez le livre.

---

## Ce qui sort de l'appareil, et quand

Huit cas. Le premier n'est pas déclenché par vous, c'est pour cette raison
qu'il est en tête.

**La sauvegarde automatique d'Android.** Android copie `bookfolio.db` et
`bookfolio_prefs.xml` sur l'espace de sauvegarde associé à votre compte
Google, comme il le fait pour les autres applications de votre téléphone, et
les emporte lors d'un transfert vers un nouvel appareil. C'est ce qui vous rend
votre bibliothèque quand vous réinstallez l'application ou changez de
téléphone.

- **C'est Android qui la réalise, pas Bookfolio.** L'application déclare
  seulement quels fichiers méritent d'être sauvegardés. Le jeton
  d'autorisation Google n'en fait pas partie.
- **Elle est chiffrée avec le code de verrouillage de votre appareil**,
  depuis Android 9. Google conserve la copie sans pouvoir la lire, et l'auteur
  de Bookfolio n'y a aucun accès.
- **Elle est activée par défaut, et vous pouvez la couper**, dans les réglages
  d'Android, à la rubrique Google puis Sauvegarde, pour tout l'appareil ou
  pour Bookfolio seul. Réglages › Sync et données › « Sauvegarder maintenant »
  demande seulement à Android de lancer la sauvegarde qu'il ferait de toute
  façon.

**La recherche d'un livre.** Quand vous tapez un titre, un auteur ou un ISBN,
ou que vous scannez un code-barres, l'application envoie les termes de
recherche à l'**API Google Books**, et l'ISBN à **Open Library** quand Google
Books ne renvoie rien. Si la fiche trouvée est incomplète, l'ISBN est aussi
envoyé à Open Library et au catalogue de la **Bibliothèque nationale de
France** (BnF). Les requêtes vers Google Books portent le nom de paquet et le
certificat de signature de l'application, ce qui permet à Google de
restreindre la clé d'API à cette application ; elles ne portent rien sur vous.
Les couvertures sont ensuite téléchargées depuis Google Books ou, quand il
n'en a pas, cherchées par ISBN chez Open Library, la BnF, le serveur d'images
d'un groupe d'éditeurs de bande dessinée (`bdi.dlpdomain.com`) et
**inventaire.io**. La lecture du code-barres se fait sur l'appareil : aucune
image ni vidéo n'en sort.

- **Une partie de ces demandes se fait en arrière-plan**, sans action de votre
  part : l'application cherche ainsi la couverture ou le type (roman, bande
  dessinée, etc.) des livres que vous avez déjà, par leur ISBN.
- **Après un import**, le fichier que vous choisissez est lu sur l'appareil et
  n'est envoyé nulle part. L'application complète ensuite les livres importés
  auprès des mêmes catalogues, par ISBN, ou par titre et auteur quand le
  fichier ne donne pas d'ISBN.
- **Ces services reçoivent votre adresse IP**, comme tout site que vous
  consultez. L'application ne leur envoie ni votre nom, ni vos notes, ni vos
  dates, ni votre avis sur un livre.

**La page d'un livre que vous partagez vers Bookfolio.** Depuis un navigateur
ou une autre application, vous pouvez partager vers Bookfolio la page d'un
livre, pour l'ajouter à votre wishlist. Si le texte partagé contient une seule
adresse web sécurisée, l'application ouvre cette page pour y lire l'ISBN, le
titre, les auteurs, l'éditeur, la date de parution et le nombre de pages.

- **Le site reçoit votre adresse IP**, comme si vous ouvriez la page, ainsi que
  le nom et la version de l'application. Aucun cookie n'est envoyé ni gardé.
- **Seule cette page est lue**, au moment du partage : les liens qu'elle
  contient ne sont pas suivis, sauf si le site redirige vers une autre adresse.
  La page et son adresse ne sont pas conservées.
- **Les pages d'Amazon, d'Audible et de Goodreads ne sont jamais ouvertes.**
  L'application se sert alors seulement du texte partagé.
- **Si aucun ISBN n'est trouvé**, le titre du texte partagé, et l'auteur s'il y
  figure, sont cherchés dans Google Books, comme une recherche que vous auriez
  tapée.

**La synchronisation Google Drive.** Si vous connectez Google, l'application
demande exactement une autorisation : `drive.appdata`, le dossier privé que
Google Drive réserve à chaque application. Cette autorisation ne donne à
Bookfolio aucun accès au reste de votre Drive, et aucune donnée d'identité :
ni votre nom, ni votre adresse e-mail, ni votre photo de profil. Deux choses
sont écrites dans ce dossier :

- une archive complète de votre bibliothèque et de vos réglages
  (`bookfolio.db` et `bookfolio_prefs.xml`), pour qu'un nouvel appareil puisse
  la restaurer ;
- un fichier de synchronisation par livre : ISBN, statut, dates, progression,
  note, wishlist, possédé, notes, type, genres et format, plus le titre, les
  auteurs et l'adresse de la couverture pour qu'un autre appareil reconnaisse
  le livre. Il est fusionné dans les deux sens entre vos appareils. Les prêts
  n'y figurent pas : ils sont seulement dans l'archive complète.

Le jeton qui autorise tout cela est stocké chiffré sur l'appareil.
Réglages › « Déconnecter le compte Google » supprime ce jeton de cet
appareil ; cela ne supprime pas ce qui est déjà dans votre Drive. Pour cela,
ouvrez les paramètres de Google Drive, Gérer les applications, et supprimez
les données d'application masquées de Bookfolio.

Bookfolio n'écrit plus dans vos étagères Google Books. Cette synchronisation a
été retirée en avril 2026.

**La télémétrie, si vous l'activez.** Bookfolio embarque deux bibliothèques
Google, **Firebase Analytics** (quels écrans sont ouverts, quelles fonctions
sont utilisées, quelle version tourne) et **Firebase Crashlytics** (diagnostics
de plantage). Les deux sont **désactivées par défaut** : l'application est
livrée avec la collecte coupée, et rien ne part tant que vous ne les activez
pas, à l'onboarding ou dans Réglages › Sync et données. Vous pouvez les couper
à tout moment.

- **Ce que l'application envoie** : les écrans ouverts, les actions faites
  (livre ajouté, statut changé, liste partagée, import terminé, prêt noté ou
  rendu, etc.), et des ordres de grandeur, comme la tranche de taille de votre
  wishlist. Jamais un titre, un auteur, un ISBN, une note, une recherche, ni le
  nom d'une personne à qui vous prêtez ou empruntez.
- **Ce que Firebase ajoute de lui-même** : un identifiant propre à cette
  installation, qui n'est relié ni à votre nom ni à votre compte ; le modèle
  de l'appareil et la version d'Android ; les achats faits dans l'application
  (produit et prix) ; et une zone géographique approximative, déduite de
  l'adresse IP masquée. L'application ne demande jamais votre position.
- **Qui les voit** : l'auteur de l'application, sous forme de statistiques et
  de rapports de plantage, pour savoir quoi améliorer et quoi corriger.

Ce que Firebase en fait, et combien de temps il les conserve, relève de la
politique de confidentialité Firebase de Google. L'identifiant publicitaire
est retiré de l'application dans tous les cas, quel que soit votre choix.

**Un pourboire ou le badge supporter.** Le paiement est traité par Google
Play, pas par Bookfolio. Vous communiquez vos informations de paiement à
Google ; l'application ne les voit jamais. Bookfolio reçoit uniquement la
confirmation que l'achat a abouti, et relit votre statut de supporter depuis
Google Play. Ce que Google collecte à cette occasion relève de la politique de
confidentialité de Google.

**Un partage ou un export que vous lancez.** Quand vous partagez un livre ou
une liste, ou exportez vos livres, l'application prépare le texte ou le
fichier sur l'appareil, puis Android le remet à l'application ou à
l'emplacement que vous choisissez. Une liste partagée ne contient que les
titres, les auteurs, les ISBN et les couvertures. L'export CSV contient aussi
vos notes et vos dates, mais pas vos prêts. Pour un livre prêté, « Envoyer un
petit rappel » prépare un message avec le titre et la date de retour prévue ;
c'est vous qui choisissez l'application et le destinataire, et rien ne part
sans vous.

**Un avis sur le Play Store.** Au bout d'un moment, l'application peut
proposer une fois de la noter. L'échange se fait entre votre appareil et
Google Play.

---

## Les autorisations, et pourquoi elles existent

Celles que vous verriez en inspectant l'application :

| Autorisation | Raison |
|---|---|
| Caméra | Scanner des codes-barres, seulement pendant que le scanner est ouvert. Facultative : saisir l'ISBN trouve le même livre, et un appareil sans caméra peut installer l'application. |
| Notifications | Les rappels de lecture (le livre en cours, la wishlist, un bilan hebdomadaire), coupés tant que vous ne les activez pas, et le rappel de retour d'un prêt, quand vous avez noté une date de retour. Ce dernier affiche le titre et le nom indiqué ; il se coupe dans Réglages. Tous sont préparés sur l'appareil. |
| Internet, état du réseau | La recherche de livres, les couvertures, la page d'un livre que vous partagez, la synchronisation Google Drive, les achats et la télémétrie si vous l'activez. |
| Vibration | Une courte vibration quand un code-barres est lu. |
| Achats Google Play | Les pourboires et le badge supporter. |

L'autorisation d'identifiant publicitaire que Firebase ajouterait normalement
est explicitement retirée de l'application.

---

## Ce que Bookfolio ne fait pas

- Pas de publicité, pas de régie, pas d'identifiant publicitaire.
- Pas de revente de données, et aucun envoi à des tiers en dehors des cas
  décrits plus haut.
- Pas de compte Bookfolio, pas d'adresse e-mail demandée.
- Pas d'accès à la position de l'appareil ni à vos photos, et pas
  d'autorisation de lire vos contacts : seul le nom du contact que vous
  choisissez pour un prêt lui est transmis par le téléphone. La
  caméra n'affiche qu'un aperçu en direct et n'enregistre rien. Seule la
  télémétrie, si vous l'activez, déduit une zone approximative de l'adresse IP.
- Pas de télémétrie sans votre activation.

---

## Enfants

Bookfolio ne s'adresse pas aux enfants de moins de 13 ans et ne collecte
sciemment aucune donnée les concernant.

---

## Vos droits

Vos données sont sur votre appareil et, si vous l'avez choisi, dans votre
propre compte Google. Vous en avez le contrôle direct :

- **Accès et rectification** : tout est visible et modifiable dans
  l'application.
- **Effacement sur l'appareil** : désinstaller l'application supprime la base
  de données, les préférences et le cache. Si la sauvegarde Android est
  active, une copie antérieure peut subsister le temps que la prochaine
  sauvegarde la remplace.
- **Effacement dans Google Drive** : depuis les paramètres de Drive, Gérer les
  applications, supprimer les données d'application masquées de Bookfolio.
- **Télémétrie** : la couper dans Réglages ; les demandes concernant des
  données déjà envoyées à Firebase passent par Google.

En dehors de cette télémétrie, il n'y a rien à nous demander, puisque nous
n'avons rien.

---

## Modifications

Cette politique change quand l'application change. La date en haut de page
fait foi ; l'historique complet est dans le dépôt du projet.

## Contact

Écrivez à [mferyapps@gmail.com](mailto:mferyapps@gmail.com).
