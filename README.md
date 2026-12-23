<p align="center"><img src="documentation/captures/logo.png" alt="Relais Perdu" width="180"></p>

# Relais Perdu

**Un jeu de donjon coopératif pour 2 à 4 joueurs, qui se joue par radio sur le réseau [MeshCore](https://github.com/meshcore-dev/MeshCore). Sans internet, sans serveur, sans carte SIM.**

Application Android créée par **Kheops92**.

> 🇬🇧 *Relais Perdu ("Lost Relay") is a co-op, turn-based dungeon crawler for 2 to 4 players that runs entirely over MeshCore LoRa radios: no internet, no server. The game and its documentation are in French.*

Le réseau s'est tu. Descendez à plusieurs dans les profondeurs, rallumez les balises et affrontez ce qui garde les relais.

| Accueil | Choix du monde | Combat | Dans le noir |
|---|---|---|---|
| ![Accueil](documentation/captures/accueil.png) | ![Mondes](documentation/captures/mondes.png) | ![Combat](documentation/captures/combat.png) | ![Dans le noir](documentation/captures/noir.png) |

## Le jeu en bref

- **5 mondes** : catacombes de Paris, Vallée des Rois, sanctuaire de Kyoto, volcan Hekla, cenotes du Yucatán. Chacun a 3 niveaux, 3 mini-boss et un boss final.
- **40 créatures** différentes et **6 héros** : Garde, Rôdeuse, Mage, Soigneuse, Berserker, Voleur.
- **Tours simultanés** : tout le monde choisit son action en même temps, ce qui convient bien à la lenteur de la radio.
- **Progression** : ton héros gagne des niveaux et garde des objets d'une partie à l'autre, sur ton téléphone.
- **Objets rares** à durée limitée, niveaux plongés dans le noir.
- **3 difficultés**, avec des monstres qui suivent le niveau moyen de l'équipe.
- **Compagnons automatiques** pour compléter une équipe, et **mode solo** sans radio.

La liste complète est dans [Héros, mondes et objets](documentation/BESTIAIRE.md).

## Ce qu'il faut

- Un téléphone **Android 8.0 ou plus récent** par joueur.
- Une radio LoRa par joueur, avec le firmware **MeshCore Companion Bluetooth**.
- Des radios réglées sur **la même fréquence et les mêmes paramètres**, à portée les unes des autres ou reliées par des répéteurs.
- Un emplacement de canal libre sur chaque radio.

## Installer

1. Télécharge le fichier `.apk` depuis la page [Releases](../../releases).
2. Ouvre-le sur ton téléphone et autorise l'installation si Android le demande.
3. Au premier lancement, accepte l'accès au Bluetooth.

**Tous les joueurs doivent avoir la même version.**

## Jouer à plusieurs

1. Écris ton nom, choisis ton héros, puis relie ta radio avec **Choisir**.
2. Un joueur touche **Créer une partie** et donne le code à 5 caractères aux autres.
3. Les autres touchent **Rejoindre** et entrent ce code.
4. Le chef de partie choisit le monde et la difficulté, puis touche **Commencer la descente**.

Pour garder l'application MeshCore ouverte en même temps, connecte-la d'abord à la radio, puis choisis la même radio dans Relais Perdu. Ce mode partagé est encore expérimental.

## Règles essentielles

- Touche une case pour t'y rendre, un monstre pour l'attaquer, puis **Valider**. Le tour se joue quand tous les ordres sont arrivés.
- Allumez les **deux balises** et battez le **mini-boss** pour ouvrir l'escalier.
- Les **cases rouges** seront frappées au prochain tour : sors-en.
- Un héros à terre peut être relevé par un allié voisin.
- Dans le **noir**, les monstres éloignés sont invisibles.

Les règles complètes sont dans l'application, bouton **Règles**.

## Essayer sans radio

Touche **Jouer seul** : des compagnons automatiques complètent l'équipe.

## Comment ça marche

Chaque téléphone calcule la même partie de son côté. Seuls les **ordres des joueurs** passent par la radio, soit environ 11 à 40 octets par message pendant le jeu. Une empreinte de la partie est jointe à chaque tour : si un téléphone se décale, les autres lui renvoient l'état complet.

Les messages passent par un canal MeshCore privé, dont la clé est tirée du code de partie. Tous les détails sont dans [Le protocole radio](documentation/PROTOCOLE.md).

Pour l'historique : [Versions](CHANGELOG.md).

## Limites connues

- La synchronisation est testée surtout par simulation, avec jusqu'à 35 % de messages perdus. Les retours de parties sur de vraies radios sont les bienvenus.
- Avec une très mauvaise liaison, le salon peut mettre plus d'une minute à se mettre à jour.
- Une partie occupe du temps d'antenne : évite les canaux chargés et respecte la réglementation radio de ton pays.
- Pas de version iPhone.

## Signaler un problème

Ouvre une [issue](../../issues) avec la version du jeu (en bas des **Règles**), le modèle de radio, la version du firmware et, si possible, une capture de chaque téléphone.

## Crédits

- Création : **Kheops92**
- Merci à l'association **PanaMesh**
- Polices [Alegreya Sans](licences/AlegreyaSans-OFL.txt) et [Grenze Gotisch](licences/GrenzeGotisch-OFL.txt), sous licence SIL Open Font 1.1.

Relais Perdu est un projet indépendant, sans lien officiel avec MeshCore.

## Licence

**© 2026 Kheops92. Tous droits réservés.** Tu peux installer le jeu, y jouer et partager l'application officielle gratuitement. Tu ne peux pas la modifier, ni reprendre son contenu, sans accord écrit. Détails dans la [licence](LICENCE.md).
