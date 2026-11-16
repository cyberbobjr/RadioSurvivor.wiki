*English: [Installation and configuration](https://github.com/cyberbobjr/RadioSurvivor/wiki/EN-02-installation-and-configuration)*

# Installation et configuration

Quatre étapes mènent du Workshop à une partie où les voix et les survivants parlent. Chaque étape a sa page.

## 1. Installer les mods

Abonnez-vous à l'objet Radio Survivor (il contient trois mods : Radio Survivor, Living Knox et le Core qu'ils
partagent) et aux mods requis (Belt Walkie-Talkie, TooltipLib, Signal Smoke). Cochez Radio Survivor, Living Knox ou
les deux, activez-les dans le bon ordre et redémarrez le jeu : [Installation](https://github.com/cyberbobjr/RadioSurvivor/wiki/FR-04-installation).

## 2. Lancer le pont

Le pont est un petit programme Python qui porte les demandes du jeu à l'IA et en rapporte les réponses. C'est le même
programme quels que soient les mods activés. Il tourne sur la machine du serveur : votre PC en solo ou dans une partie hébergée depuis le menu, la machine du serveur pour un
serveur dédié.

- Solo et partie hébergée : [Le pont en solo](https://github.com/cyberbobjr/RadioSurvivor/wiki/FR-05-pont-en-solo).
- Serveur dédié (Windows, Linux, Docker) : [Le pont sur un serveur dédié](https://github.com/cyberbobjr/RadioSurvivor/wiki/FR-06-pont-sur-serveur-dedie).

Sans le pont, le jeu reste jouable : les voix répondent par des parasites et les PNJ restent muets.

## 3. Choisir le fournisseur d'IA

Tout service doté d'une API compatible OpenAI convient (trois réglages : adresse, modèle, clé). Choix, coût et quotas :
[Fournisseur d'IA](https://github.com/cyberbobjr/RadioSurvivor/wiki/FR-08-fournisseur-ia).

## 4. Régler les options sandbox

Les réglages sandbox d'une nouvelle partie ont une page pour chacun des deux mods activés, **Radio Survivor** et
**Living Knox** : voix, limites de
messages, notes de fréquence, nombre et nature des groupes de survivants, leur comportement. Chaque option est décrite
dans [Options sandbox](https://github.com/cyberbobjr/RadioSurvivor/wiki/FR-09-options-sandbox).

![Page sandbox Radio Survivor](https://raw.githubusercontent.com/cyberbobjr/RadioSurvivor/main/docs/images/screenshots/fr-sandbox-rs.png)

![Page sandbox Living Knox](https://raw.githubusercontent.com/cyberbobjr/RadioSurvivor/main/docs/images/screenshots/fr-sandbox-lk.png)

## Vérifier en jeu

Une fois dans le monde :

1. avec Radio Survivor : prenez un talkie-walkie en main, réglez-le sur la fréquence de Walt (note trouvée dans le
   butin) et écrivez une phrase dans la section **Émettre** : Walt répond en quelques secondes ;
2. avec Living Knox : appuyez sur **Ctrl+G** près d'un survivant et écrivez sur la ligne **Dire** du carnet, dites une
   phrase dans le chat local près de lui, ou utilisez **Parler** dans le menu du clic droit : une bulle répond ;
3. le bouton **Carnet** de la barre de gauche ouvre le carnet.

![Section Émettre et réponse de Walt](https://raw.githubusercontent.com/cyberbobjr/RadioSurvivor/main/docs/images/screenshots/fr-radio-transmit.png)

Rien ne répond ? Voir [Dépannage](https://github.com/cyberbobjr/RadioSurvivor/wiki/FR-11-depannage). Ensuite : le guide du joueur, [Utilisation](https://github.com/cyberbobjr/RadioSurvivor/wiki/FR-03-utilisation).

## Aller plus loin : vos propres voix

Chaque voix est une fiche texte sur la machine du serveur, que vous pouvez modifier, ou copier pour créer une nouvelle
voix, sans redémarrer : [Créer une voix radio](https://github.com/cyberbobjr/RadioSurvivor/wiki/FR-10-creer-une-voix-radio).
