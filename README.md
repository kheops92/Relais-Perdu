<p align="center"><img src="documentation/captures/logo.png" alt="Relais Perdu" width="180"></p>

# Relais Perdu

**Un jeu Android qui se joue par radio, sur le réseau [MeshCore](https://github.com/meshcore-dev/MeshCore). Sans internet, sans carte SIM.**

- **Le donjon** : une descente coopérative de 2 à 4 joueurs.
- **La Guerre des Relais Perdus** : deux camps, une carte du monde, une guerre permanente. *Nouveau dans la 3.1 : ta base et ta maison*

Application Android créée par **Kheops92**.

> 🇬🇧 *Relais Perdu ("Lost Relay") is an Android game played entirely over MeshCore LoRa radios, with no internet: a co-op, turn-based dungeon crawler for 2 to 4 players and, since 3.0, a persistent war between two teams. The game and its documentation are in French.*

## La Guerre des Relais Perdus

Les **Silencers** éteignent les relais du monde entier. Les **Mesh Guardians** les rallument. La guerre continue jour et nuit, même quand ton téléphone est dans ta poche.

| La carte de ton camp | Combat à Tokyo | Combat à Shirakawa | Combat à Rio |
|---|---|---|---|
| ![Carte de la guerre](documentation/captures/guerre-carte.png) | ![Combat à Tokyo](documentation/captures/guerre-tokyo.png) | ![Combat à Shirakawa](documentation/captures/guerre-shirakawa.png) | ![Combat à Rio](documentation/captures/guerre-rio.png) |

- **16 zones à prendre.** Le premier camp qui en tient 15 gagne la guerre, puis une nouvelle commence.
- **Combats à 4 contre 4** : 2 joueurs au plus par camp, complétés par des bots.
- **Ordres secrets** : tout le monde joue en même temps, et tu ne vois que ce que ton camp voit.
- **Deux objectifs à tenir 20 tours**, l'énergie et le relais : éteints pour les Silencers, allumés pour les Mesh Guardians.
- **18 lieux** inspirés de vrais endroits, avec leur météo, leur heure et leur musique.
- **6 classes et 10 niveaux**, à part de ton héros du donjon.
- **Notifications** : ton téléphone te prévient quand un combat t'attend.
- **Une base par camp, une maison par joueur** : achète un terrain, choisis ta façade et aménage l'intérieur.
- **Entraînement et balade** sans radio, pour essayer tout de suite.

### Ta base et ta maison

*Nouveau dans la 3.1*

| La base des Mesh Guardians | Aménager | Chez toi |
|---|---|---|
| ![Une base](documentation/captures/guerre-base.png) | ![Aménager sa maison](documentation/captures/guerre-amenager.png) | ![L'intérieur d'une maison](documentation/captures/guerre-maison.png) |

- Entre dans la base de ton camp et promène-toi. Elle a **16 terrains**.
- Ta maison est **gratuite pour l'instant** : 12 façades et 6 couleurs au choix.
- Pose jusqu'à **60 objets**, tourne-les et place-les au plus fin : meubles, objets des 18 lieux, statues de créatures et de héros, robots.
- *Nouveau dans la 3.1.1* : **65 meubles** rangés par pièce, et des décors des donjons.
- Ton camp peut venir te voir. Rien ne passe par la radio tant que tu n'enregistres pas, et tout l'intérieur tient dans **un seul message**.

![Les nouveaux meubles](documentation/captures/guerre-meubles.png)

| 6 capitales | 6 villages | 6 forêts |
|---|---|---|
| ![Capitales](documentation/captures/lieux-capitales.png) | ![Villages](documentation/captures/lieux-villages.png) | ![Forêts](documentation/captures/lieux-forets.png) |

Les règles complètes sont dans [La Guerre des Relais Perdus](documentation/GUERRE.md).

> **Le jeu cache des secrets.** À toi de les trouver.

## Le donjon

Le réseau s'est tu. Descendez à plusieurs dans les profondeurs, rallumez les balises et affrontez ce qui garde les relais.

| Accueil | Donjon multi | Choix du monde | Les antennes à rallumer |
|---|---|---|---|
| ![Accueil](documentation/captures/accueil.png) | ![Donjon multi](documentation/captures/donjon-multi.png) | ![Mondes](documentation/captures/mondes.png) | ![Antennes](documentation/captures/antennes.png) |

| Boss du Mexique | Boss du Japon | Boss d'Égypte | Dans le noir |
|---|---|---|---|
| ![Boss du Mexique](documentation/captures/boss-mexique.png) | ![Boss du Japon](documentation/captures/boss-japon.png) | ![Boss d'Égypte](documentation/captures/boss-egypte.png) | ![Dans le noir](documentation/captures/noir.png) |

| Les carrières de Paris | Un tombeau égyptien | Les tunnels du volcan |
|---|---|---|
| ![Paris](documentation/captures/donjon-paris.png) | ![Égypte](documentation/captures/donjon-egypte.png) | ![Islande](documentation/captures/donjon-islande.png) |

### Des héros vus de tous les côtés

*Nouveau dans la 3.1.* Les héros, les monstres et les robots regardent là où ils marchent, puis font face à leur cible.

![Les 6 héros de face, de côté, de dos et en marche](documentation/captures/heros-cotes.png)

### Le donjon en bref

- **5 mondes** : catacombes de Paris, Vallée des Rois, sanctuaire de Kyoto, volcan Hekla, cenotes du Yucatán. Chacun a 3 niveaux, 3 mini-boss et un boss final.
- **Donjon multi** : vois les joueurs à portée de radio et leur région, rejoins une partie ouverte ou invite quelqu'un.
- **40 créatures**, chacune avec sa voix et ses attaques, et **6 héros** : Garde, Rôdeuse, Mage, Soigneuse, Berserker, Voleur.
- **Tours simultanés** : tout le monde choisit son action en même temps, ce qui convient bien à la lenteur de la radio.
- **Un personnage dans chaque repaire de boss** : foudre, fumée, bourrasque, eau bouillante ou balle qui rebondit, pour tout le monde sans distinction.
- **Une musique par monde**, réglable à part des bruitages.
- **Progression** : ton héros gagne des niveaux et garde des objets d'une partie à l'autre, sur ton téléphone.
- **Objets rares** à durée limitée, niveaux plongés dans le noir.
- **3 difficultés**, avec des monstres qui suivent le niveau moyen de l'équipe. En simulation, une équipe gagne environ 80 % des parties en Facile, 69 % en Normale et 40 % en Difficile.
- **Atelier de niveaux** : dessine ton propre niveau au doigt, puis envoie-le à un autre joueur par radio ou avec un code.
- **Compagnons automatiques** pour compléter une équipe, et **mode solo** sans radio.

| Atelier de niveaux | Signaler un problème |
|---|---|
| ![Atelier de niveaux](documentation/captures/atelier.png) | ![Signaler un problème](documentation/captures/rapport.png) |

La liste complète est dans [Héros, mondes et objets](documentation/BESTIAIRE.md).

## Ce qu'il faut

- Un téléphone **Android 8.0 ou plus récent** par joueur.
- Une radio LoRa par joueur, avec le firmware **MeshCore Companion Bluetooth**.
- Des radios réglées sur **la même fréquence et les mêmes paramètres**, à portée les unes des autres ou reliées par des répéteurs.
- De préférence une **région** réglée sur chaque radio, par exemple `#fr-idf` : voir [Régions radio](#régions-radio).
- Trois emplacements de canal libres sur chaque radio : la partie, le Donjon multi et la guerre.
- Pour la guerre, un firmware MeshCore récent, qui sait envoyer des données sur un canal. Le jeu te prévient si le tien est trop ancien.
- Environ **25 Mo** de place : voir [Pourquoi 25 Mo ?](#pourquoi-25-mo-)

## Installer

1. Télécharge le fichier `.apk` depuis la page [Releases](../../releases).
2. Ouvre-le sur ton téléphone et autorise l'installation si Android le demande.
3. Au premier lancement, accepte l'accès au Bluetooth.

**Les joueurs doivent avoir des versions compatibles.** Le plus simple est que tout le monde installe la dernière. Sinon, le jeu refuse l'entrée et indique qui doit se mettre à jour. **Si tu as la 3.1.0, installe la 3.1.1** : elle répare le Donjon multi et les parties par radio. Les versions d'avant la 3.1.0 ne jouent pas avec elle. Installe-la par-dessus l'ancienne : tes héros, tes objets et ta progression sont conservés.

### Vérifier que ton APK est le bon

Relais Perdu parle à ta radio. Une copie modifiée par quelqu'un d'autre pourrait lui faire du tort : **installe seulement l'APK de cette page**, jamais un fichier reçu ailleurs.

Empreinte SHA-256 de `Relais.Perdu.v3.1.1.apk` :

```
41de2cfb3485451c4e02fdeb11463c715d38bfaf567898872fb840779e328018
```

Toutes les versions officielles sont signées avec le même certificat, dont voici l'empreinte SHA-256 :

```
550d0d4e9d3a0ef8f1448d0558ec5a226d7054f7bf70b0e0a5676780f2a6f0bc
```

Pour comparer l'empreinte du fichier : `certutil -hashfile Relais.Perdu.v3.1.1.apk SHA256` sous Windows, ou `sha256sum Relais.Perdu.v3.1.1.apk` sous Linux. Si Android refuse une mise à jour parce que la signature est différente, n'installe pas le fichier.

Pense aussi au code Bluetooth de ta radio : s'il est resté sur `123456`, change-le dans l'application MeshCore.

## Entrer dans la guerre

1. Écris ton nom et relie ta radio avec **Choisir**.
2. Touche **La Guerre des Relais Perdus**, puis **Rejoindre la guerre**. Le serveur te place dans le camp le moins nombreux. Selon la radio, la réponse arrive en quelques secondes ou en une minute.
3. Touche une zone voisine des tiennes pour l'attaquer.

La guerre a besoin d'un arbitre : un serveur relié au réseau MeshCore, tenu par Kheops92. Il faut donc que ta radio puisse l'atteindre, directement ou par des répéteurs. S'il ne répond pas, tu peux toujours t'entraîner, te balader et jouer au donjon.

**Ce que le serveur reçoit de toi** : ton nom de joueur, le nom, l'identifiant public, le modèle, la version, la batterie et la puissance de ta radio, puis tes ordres. Jamais ta position ni tes messages.

## Jouer au donjon à plusieurs

1. Écris ton nom, choisis ton héros, puis relie ta radio avec **Choisir**.
2. **Avec des amis** : un joueur touche **Créer une partie** et donne le code à 5 caractères. Les autres touchent **Rejoindre** et entrent ce code.
3. **Pour trouver des joueurs** : touche **Donjon multi**. Rejoins une partie ouverte, ou ouvre la tienne et invite les joueurs présents. Ton nom, ton héros et ton niveau y sont visibles par tous ceux qui ont le jeu.
4. Le chef de partie choisit le monde et la difficulté, puis touche **Commencer la descente**.

## Avec l'application MeshCore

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

## Règles essentielles du donjon

- Touche une case pour t'y rendre, un monstre pour l'attaquer, puis **Valider**. Le tour se joue quand tous les ordres sont arrivés.
- Rallumez les **deux antennes** et battez le **mini-boss** pour ouvrir l'escalier.
- Les **cases rouges** seront frappées au prochain tour : sors-en.
- Un héros à terre peut être relevé par un allié voisin.
- Dans le **noir**, les monstres éloignés sont invisibles.

Les règles complètes sont dans l'application, bouton **Règles**.

## Réglages conseillés

Deux réglages de ta radio allègent le réseau, pour toi et pour les autres. Le jeu ne les change jamais à ta place, car ils servent aussi à tes autres messages MeshCore.

**La plus petite région utile.** Prends celle qui contient tous les joueurs, pas plus grand.

- Donjon entre voisins : un code plus petit peut suffire, si ta communauté en utilise un. Les répéteurs du coin doivent le connaître, sinon ils ne relaient rien.
- Guerre : garde ta région entière, par exemple `#fr-idf`, pour atteindre le serveur.

**CR5, si ta radio capte bien.** Le CR (*coding rate*) est la part de secours ajoutée à chaque message.

- En CR5, tes messages durent environ un quart à un tiers de moins qu'en CR8.
- En CR8, ils résistent mieux aux parasites. Si tu captes mal ou si des messages se perdent, reste en CR8.
- Tu peux changer le CR seul, les autres radios te comprendront toujours. Ne touche ni à la fréquence, ni à la bande passante, ni au SF.
- Le gain porte sur ce que ta radio envoie. Les répéteurs gardent leur propre réglage.

## Essayer sans radio

- **Donjon** : touche **Jouer seul**, des compagnons automatiques complètent l'équipe.
- **Guerre** : touche **S'entraîner** pour un combat contre des bots, ou **Se balader** pour visiter les 18 lieux.

## Comment ça marche

**Le donjon n'a pas de serveur.** Chaque téléphone calcule la même partie de son côté. Seuls les **ordres des joueurs** passent par la radio, soit environ 11 à 40 octets par message pendant le jeu. Une empreinte de la partie est jointe à chaque tour : si un téléphone se décale, les autres lui renvoient l'état complet.

**La guerre a un serveur**, qui sert d'arbitre. Il calcule les combats et n'envoie à chaque camp que ce que ses héros peuvent voir. Un ordre tient dans 13 octets chiffrés.

**Les chemins radio** ménagent le réseau. D'habitude, ce type de message est répété par tous les répéteurs qui l'entendent. Le jeu écoute par où passent les messages, et quand un chemin de 1 ou 2 répéteurs suffit, il n'emploie que ceux-là. Au-delà, il passe partout : sur de vraies radios, les chemins plus longs perdaient presque tous les messages. Dans la guerre, le jeu attend aussi que les répéteurs aient fini de parler avant d'émettre.

Tous les détails sont dans [Le protocole radio](documentation/PROTOCOLE.md). Pour l'historique : [Versions](CHANGELOG.md).

## Pourquoi 25 Mo ?

La 2.9.1 pesait 0,3 Mo. Depuis la 3.0.0, le jeu en pèse 25. Presque tout vient de la musique de la guerre :

| Contenu | Taille |
|---|---|
| **Musiques de la guerre** | **24,6 Mo** |
| Le donjon entier : 5 mondes, 40 créatures, musiques, bruitages, atelier | 0,3 Mo |
| La guerre sans ses musiques : carte, 18 lieux, héros, robots, ambiances | 0,2 Mo |

- **Dans le donjon**, les musiques et les bruitages sont fabriqués par ton téléphone pendant que tu joues. Il n'y a aucun fichier son.
- **Dans la guerre**, chaque lieu et la carte ont une vraie musique enregistrée : 19 en tout, soit 25 minutes. Chacune existe en deux couches, le thème et une couche plus tendue qui s'ajoute quand un ennemi est en vue. Cela fait 50 minutes de son.
- **Les images** ne prennent presque rien, car les décors et les personnages sont dessinés par le jeu, pixel par pixel.
- **Pourquoi ne pas compresser davantage ?** Une version environ 40 % plus légère a été essayée. Les musiques sont finalement restées dans leur qualité d'origine.
- **Pourquoi ne pas les télécharger plus tard ?** Parce que le jeu doit marcher sans internet, partout, dès l'installation.

Ces 25 Mo restent sur ton téléphone : **ils ne passent jamais par la radio**.

## Limites connues

- **La guerre est encore jeune.** De vrais combats ont été joués par radio avec la 3.1.0, et leurs rapports ont servi à corriger la 3.1.1. Ces corrections ont été testées par simulation : attends-toi encore à des ajustements.
- **Un combat de la guerre sollicite le réseau** : plusieurs centaines de messages par heure en simulation. Elle démarre donc avec peu de joueurs à la fois.
- Des parties de donjon à 2 et 3 joueurs ont été jouées sur de vraies radios avec la version 2.4.5. Les nouveautés depuis, dont l'atelier de niveaux et les chemins radio, ont surtout été testées par simulation. Tes retours sont les bienvenus.
- Avec une très mauvaise liaison, le salon peut mettre plus d'une minute à se mettre à jour.
- Une partie occupe du temps d'antenne : évite les canaux chargés et respecte la réglementation radio de ton pays.
- Pas de version iPhone.

## Signaler un problème

L'application tient un carnet de bord. Touche **Signaler un problème**, à l'accueil, dans le menu de la partie ou dans la guerre (icône du son). Écris ce qui s'est passé, puis envoie le fichier à Kheops92 sur [le Discord](https://discord.gg/RnMPcEEAf).

- **Dedans** : la version, le modèle de téléphone, ta radio et ses réglages, les messages du jeu envoyés et reçus, les tours joués, les erreurs, et les noms des joueurs de ta partie, sur trois jours au plus.
- **Jamais dedans** : tes clés, tes messages, ta position.
- Rien ne part sans toi, et tu peux lire le contenu avant de l'envoyer.

Tu peux aussi ouvrir une [issue](../../issues). Elle est publique : n'y joins pas le rapport si tu ne veux pas montrer les noms des joueurs.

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
- Musiques de la guerre : airs traditionnels ou du domaine public (Grieg, Satie, Joplin…), d'après des partitions CC0 du [projet Mutopia](https://www.mutopiaproject.org/) ou réécrits pour le jeu, et compositions originales. Sons d'instruments : [MuseScore General](licences/MuseScore_General-MIT.txt), licence MIT.
- Chiffrement : [TweetNaCl.js](https://tweetnacl.js.org/), domaine public.
- Polices [Alegreya Sans](licences/AlegreyaSans-OFL.txt) et [Grenze Gotisch](licences/GrenzeGotisch-OFL.txt), sous licence SIL Open Font 1.1.

Relais Perdu est un projet indépendant, sans lien officiel avec MeshCore.

## Licence

**© 2026 Kheops92. Tous droits réservés.** Tu peux installer le jeu, y jouer et partager l'application officielle gratuitement. Tu ne peux pas la modifier, ni reprendre son contenu, sans accord écrit. Détails dans la [licence](LICENCE.md).
