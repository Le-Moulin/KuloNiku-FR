# KuloNiku FR

**Mod de traduction français communautaire pour _KuloNiku: Bowl Up!_**

[Voir KuloNiku: Bowl Up! sur Steam](https://store.steampowered.com/app/3357960/KuloNiku_Bowl_Up/)
· [README English version](README.en.md)

> [!IMPORTANT]
> **Le jeu complet est disponible en français sans patch.** Depuis la [mise à jour officielle du 25 novembre 2026](https://steamcommunity.com/games/3357960/announcements/detail/679641571029681309), il suffit de mettre le jeu à jour sur Steam et de choisir **Français** dans ses paramètres. Le patch communautaire reste disponible pour la démo et les anciennes versions compatibles.

![Tests](https://github.com/Le-Moulin/KuloNiku-FR/actions/workflows/ci.yml/badge.svg)
![macOS testé](https://img.shields.io/badge/macOS-test%C3%A9-2ea44f)
![Windows testé](https://img.shields.io/badge/Windows-test%C3%A9-2ea44f)
![Steam Deck testé](https://img.shields.io/badge/Steam%20Deck-test%C3%A9-2ea44f)

![Accueil de KuloNiku: Bowl Up! traduit en français](docs/assets/kuloniku-fr-home.jpg)

KuloNiku FR est un patch communautaire gratuit pour la démo et les anciennes
versions compatibles du jeu. Il est non officiel et ne contient aucun fichier
complet du jeu.

## Installer le patch communautaire

Téléchargez l’installateur correspondant à votre appareil — Windows, macOS ou
Steam Deck — sur la [page des releases de KuloNiku
FR](https://github.com/Le-Moulin/KuloNiku-FR/releases), puis suivez les
instructions d’installation.

![Installateur macOS prêt à installer la traduction française](docs/assets/kuloniku-fr-installer-macos.png)

Après l’installation, lancez le jeu depuis Steam et choisissez **Français** dans
les paramètres.

Vous souhaitez examiner ou modifier le code ? Consultez
[l’installation depuis les sources](docs/INSTALL_FROM_SOURCE.md).

## Une installation facile à annuler

Avant de modifier le jeu, l’application effectue une simulation et crée une
sauvegarde vérifiée. Le bouton **Restaurer** permet de revenir au fichier
d’origine.

Le patch est reconstruit à partir de votre propre installation : aucun fichier
complet du jeu n’est téléchargé ou distribué.

---

## Une adaptation, pas une traduction mot à mot

Chaque ligne est comparée aux langues fournies avec le jeu, puis adaptée au
contexte et à la place disponible à l’écran. Une attention particulière est
portée aux plats indonésiens et aux voix des personnages. Toutes les traductions
sont arbitrées ; certains dépassements de longueur restent à contrôler
visuellement en jeu.

<p>
  <img src="docs/assets/kuloniku-fr-settings.jpg" width="49%" alt="Langue française sélectionnée dans les paramètres">
  <img src="docs/assets/kuloniku-fr-gameplay.jpg" width="49%" alt="Recette et tutoriel traduits en français">
</p>

## Participer

Pas besoin de savoir programmer. L’**espace de relecture local** affiche les
langues disponibles du jeu, les clés voisines et le français actuel. Il repère aussi
automatiquement les traductions manquantes après une mise à jour du jeu.

Dans l’application Windows ou macOS, sélectionnez le jeu, ouvrez **Options avancées** puis
choisissez **Réviser et corriger les traductions**. L’espace s’ouvre dans votre
navigateur, sans modifier le jeu et sans envoyer ses textes sur Internet.
Les propositions exportées peuvent ensuite être installées temporairement avec
**Importer mon fichier de correction** afin de les contrôler directement en jeu.

[Découvrir l’espace de relecture et suivre le tutoriel](docs/REVIEW_WORKSPACE.md)

<a href="docs/REVIEW_WORKSPACE.md">
  <img src="docs/assets/kuloniku-fr-review-workspace.png" alt="Espace de relecture KuloNiku FR avec filtres, langues comparées et outils de contribution">
</a>

Vous pouvez également :

- [transmettre une relecture préparée](https://github.com/Le-Moulin/KuloNiku-FR/issues/new?template=review.yml) ;
- [proposer une correction française](https://github.com/Le-Moulin/KuloNiku-FR/issues/new?template=translation.yml) ;
- [signaler un problème d’installation](https://github.com/Le-Moulin/KuloNiku-FR/issues/new?template=installation.yml) ;
- joindre une capture pour montrer le contexte ou un texte trop long.

Ne joignez jamais un fichier du jeu ou une extraction complète. Pour contribuer
avec Git, Codex, Claude ou un autre agent, consultez le
[guide de contribution](CONTRIBUTING.md).

## Pourquoi ce projet ?

Je voulais découvrir KuloNiku, mais la quantité d’ingrédients, de recettes et de
termes culinaires en anglais freinait réellement mon expérience. J’ai commencé
par chercher une manière prudente de traduire la démo. Le résultat m’a convaincu
d’acheter le jeu complet au lieu d’abandonner. Cela montre aussi combien une
localisation peut aider de nouveaux joueurs à découvrir et soutenir un jeu.

J’ai construit ce projet avec Codex en gardant une règle simple : pouvoir
comprendre, vérifier et annuler chaque modification. Le patch ne se contente pas
d’injecter une traduction automatique. Chaque ligne a été reprise avec les
langues fournies par le jeu, sa place à l’écran et, lorsque c’était possible, le
contexte de la scène.

L’indonésien a été particulièrement précieux pour respecter l’origine du studio,
les plats et l’intention de certains dialogues. Les formulations françaises
cherchent à rester naturelles et assez courtes pour l’interface.

## Documentation

La [documentation du projet](docs/README.md) rassemble la FAQ, la compatibilité,
la qualité de la traduction et les informations techniques.

## Soutenir le projet

KuloNiku FR reste entièrement gratuit. Si vous souhaitez soutenir le temps
consacré à ce projet et les activités de mon club informatique, vous pouvez
faire un don libre à l’association Le Moulin Computer Club :
[soutenir mon travail](https://www.helloasso.com/associations/le-moulin-computer-club/formulaires/3) 

<a href='https://ko-fi.com/Q8D325RXIE' target='_blank'><img height='36' style='border:0px;height:36px;' src='https://storage.ko-fi.com/cdn/kofi6.png?v=6' border='0' alt='Buy Me a Coffee at ko-fi.com' /></a>


[![Ko-fi](https://shields.io/badge/Ko_fi-Soutenir_sur_Ko_fi-FF5E5B?style=for-the-badge&logo=kofi&logoColor=white
)](https://ko-fi.com/Q8D325RXIE)

[![Ko-fi](https://shields.io/badge/HelloAsso-Don_à_l'association-0066cc?style=for-the-badge&logo=handshake&logoColor=white)](https://moulin.club/don)


---

## Projet non officiel

_KuloNiku: Bowl Up!_, ses textes, visuels et marques appartiennent à leurs ayants
droit, notamment Gambir Studio et Raw Fury. Ce projet n’est ni affilié ni
approuvé par eux. Il sera retiré ou archivé à leur demande.

## Autres traductions communautaires

D’autres communautés proposent leur propre traduction de KuloNiku :

- [patch coréen non officiel](https://github.com/killterm/Localization-KuloNikuBowlUp) ;
- [outil de traduction japonaise](https://steamcommunity.com/app/3357960/discussions/0/807974496347632869/) ;
- [traduction russe assistée par IA](https://boosty.to/ketsuneko/posts/5acd1b69-3ade-4a08-9319-95373059a4a6), proposée selon les conditions de son auteur.

KuloNiku FR a été réalisé indépendamment et n’a utilisé aucun fichier ni aucune
traduction provenant de ces projets. Ces liens sont proposés pour aider les
joueurs à trouver la communauté correspondant à leur langue.
