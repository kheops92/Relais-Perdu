<p align="center"><img src="documentation/captures/logo.png" alt="Relais Perdu" width="180"></p>

# Relais Perdu

**Un jeu de donjon coopératif pour 2 à 4 joueurs, qui se joue par radio sur le réseau [MeshCore](https://github.com/meshcore-dev/MeshCore). Sans internet, sans serveur, sans carte SIM.**

Application Android créée par **Kheops92**.

> 🇬🇧 *Relais Perdu ("Lost Relay") is a co-op, turn-based dungeon crawler for 2 to 4 players that runs entirely over MeshCore LoRa radios: no internet, no server. The game and its documentation are in French.*

Le réseau s'est tu. Descendez à plusieurs dans les profondeurs, rallumez les balises et affrontez ce qui garde les relais.

| Accueil | Salle d'attente | Choix du monde | Les antennes à rallumer |
|---|---|---|---|
| ![Accueil](documentation/captures/accueil.png) | ![Salle d'attente](documentation/captures/salle-attente.png) | ![Mondes](documentation/captures/mondes.png) | ![Antennes](documentation/captures/antennes.png) |

| Boss du Mexique | Boss du Japon | Boss d'Égypte | Dans le noir |
|---|---|---|---|
| ![Boss du Mexique](documentation/captures/boss-mexique.png) | ![Boss du Japon](documentation/captures/boss-japon.png) | ![Boss d'Égypte](documentation/captures/boss-egypte.png) | ![Dans le noir](documentation/captures/noir.png) |

## Le jeu en bref

- **5 mondes** : catacombes de Paris, Vallée des Rois, sanctuaire de Kyoto, volcan Hekla, cenotes du Yucatán. Chacun a 3 niveaux, 3 mini-boss et un boss final.
- **Salle d'attente** : vois les joueurs à portée de radio et leur région, rejoins une partie ouverte ou invite quelqu'un.
- **40 créatures**, chacune avec sa voix et ses attaques, et **6 héros** : Garde, Rôdeuse, Mage, Soigneuse, Berserker, Voleur.
- **Tours simultanés** : tout le monde choisit son action en même temps, ce qui convient bien à la lenteur de la radio.
- **Un personnage dans chaque repaire de boss** : foudre, fumée, bourrasque, eau bouillante ou balle qui rebondit, pour tout le monde sans distinction.
- **Une musique par monde**, réglable à part des bruitages.
- **Progression** : ton héros gagne des niveaux et garde des objets d'une partie à l'autre, sur ton téléphone.
- **Objets rares** à durée limitée, niveaux plongés dans le noir.
- **3 difficultés**, avec des monstres qui suivent le niveau moyen de l'équipe.
- **Compagnons automatiques** pour compléter une équipe, et **mode solo** sans radio.

La liste complète est dans [Héros, mondes et objets](documentation/BESTIAIRE.md).

## Ce qu'il faut

- Un téléphone **Android 8.0 ou plus récent** par joueur.
- Une radio LoRa par joueur, avec le firmware **MeshCore Companion Bluetooth**.
- Des radios réglées sur **la même fréquence et les mêmes paramètres**, à portée les unes des autres ou reliées par des répéteurs.
- De préférence une **région** réglée sur chaque radio, par exemple `#fr-idf` : voir [Régions radio](#régions-radio).
- Deux emplacements de canal libres sur chaque radio : un pour la partie, un pour la salle d'attente.

## Installer

1. Télécharge le fichier `.apk` depuis la page [Releases](../../releases).
2. Ouvre-le sur ton téléphone et autorise l'installation si Android le demande.
3. Au premier lancement, accepte l'accès au Bluetooth.

**Les joueurs doivent avoir des versions compatibles.** Le plus simple est que tout le monde installe la dernière. Sinon, le jeu refuse l'entrée et indique qui doit se mettre à jour. La 2.9.0 et la 2.9.1 jouent ensemble, mais pas avec les versions précédentes.

## Jouer à plusieurs

1. Écris ton nom, choisis ton héros, puis relie ta radio avec **Choisir**.
2. **Avec des amis** : un joueur touche **Créer une partie** et donne le code à 5 caractères. Les autres touchent **Rejoindre** et entrent ce code.
3. **Pour trouver des joueurs** : touche **Salle d'attente**. Rejoins une partie ouverte, ou ouvre la tienne et invite les joueurs présents. Ton nom, ton héros et ton niveau y sont visibles par tous ceux qui ont le jeu.
4. Le chef de partie choisit le monde et la difficulté, puis touche **Commencer la descente**.

Pour garder l'application MeshCore ouverte en même temps, connecte-la d'abord à la radio, puis choisis la même radio dans Relais Perdu. Ce mode partagé est encore expérimental.

## Régions radio

Sur MeshCore, la région limite jusqu'où les répéteurs relaient un message. Un répéteur ne relaie que les régions qu'il connaît.

- Le jeu utilise la région de ta radio. Il ne la change jamais tout seul.
- Si ta radio n'en a pas, il te prévient et te propose de la choisir dans une liste. Elle est alors enregistrée dans ta radio et sert aussi à tes autres messages MeshCore.
- Pour jouer à travers des répéteurs, prenez tous la même région. Deux radios qui s'entendent directement peuvent jouer ensemble, quelles que soient leurs régions.
- La radio d'un joueur n'a qu'une seule région par défaut. Les répéteurs peuvent en avoir plusieurs.

| Région | Code | Région | Code |
|---|---|---|---|
| Auvergne-Rhône-Alpes | `#fr-ara` | Île-de-France | `#fr-idf` |
| Bourgogne-Franche-Comté | `#fr-bfc` | Normandie | `#fr-nor` |
| Bretagne | `#fr-bre` | Nouvelle-Aquitaine | `#fr-naq` |
| Centre-Val de Loire | `#fr-cvl` | Occitanie | `#fr-occ` |
| Corse | `#fr-20r` ou `#fr-cor` | Pays de la Loire | `#fr-pdl` |
| Grand Est | `#fr-ges` | Provence-Alpes-Côte d'Azur | `#fr-pac` |
| Hauts-de-France | `#fr-hdf` | Outre-mer | `#fr-971` à `#fr-974`, `#fr-976` |

Ces codes sont ceux en usage dans la communauté. Demande autour de toi lequel connaissent tes répéteurs.

[Voir le schéma complet](documentation/captures/regions.png)

## Règles essentielles

- Touche une case pour t'y rendre, un monstre pour l'attaquer, puis **Valider**. Le tour se joue quand tous les ordres sont arrivés.
- Rallumez les **deux antennes** et battez le **mini-boss** pour ouvrir l'escalier.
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

- Des parties à 2 et 3 joueurs ont été jouées sur de vraies radios avec la version 2.4.5. Les nouveautés depuis, dont la salle d'attente et les régions, ont été testées par simulation, avec des messages perdus. Tes retours sont les bienvenus.
- Avec une très mauvaise liaison, le salon peut mettre plus d'une minute à se mettre à jour.
- Une partie occupe du temps d'antenne : évite les canaux chargés et respecte la réglementation radio de ton pays.
- Pas de version iPhone.

## Signaler un problème

Ouvre une [issue](../../issues) avec la version du jeu (en bas des **Règles**), le modèle de radio, la version du firmware et, si possible, une capture de chaque téléphone.

## Rejoindre la communauté

**Discord** : pour trouver des joueurs, poser tes questions et donner ton avis, viens sur [le Discord](https://discord.gg/RnMPcEEAf).

### L'association PanaMesh

[PanaMesh](https://panamesh.fr/) est une association loi 1901 qui fait connaître et développe les réseaux radio maillés en Île-de-France : des communications libres et décentralisées, ouvertes aux curieux comme aux passionnés.

**Pour adhérer :**

1. Va sur la page [Adhérer à PanaMesh](https://panamesh.fr/association.html#adherer), ou directement sur [le formulaire HelloAsso](https://www.helloasso.com/associations/panamesh/adhesions/adhesion-2027).
2. Remplis le formulaire et règle la cotisation en ligne : 10 € par an.

L'adhésion donne accès aux ateliers, au matériel de prêt et au vote en assemblée générale. Elle n'est pas nécessaire pour jouer : Relais Perdu est gratuit.

## Crédits

- Création : **Kheops92**
- Merci à l'association [**PanaMesh**](https://panamesh.fr/)
- Polices [Alegreya Sans](licences/AlegreyaSans-OFL.txt) et [Grenze Gotisch](licences/GrenzeGotisch-OFL.txt), sous licence SIL Open Font 1.1.

Relais Perdu est un projet indépendant, sans lien officiel avec MeshCore.

## Licence

**© 2026 Kheops92. Tous droits réservés.** Tu peux installer le jeu, y jouer et partager l'application officielle gratuitement. Tu ne peux pas la modifier, ni reprendre son contenu, sans accord écrit. Détails dans la [licence](LICENCE.md).
