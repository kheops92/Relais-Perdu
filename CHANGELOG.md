# Versions

## 3.1.1
**Mise à jour importante si tu as la 3.1.0.** Elle répare les parties par radio. Elle joue avec la 3.1.0. Tes héros et ta progression sont conservés.

**Corrections**
- **Donjon multi et parties par radio** : avec la 3.1.0, le jeu n'arrivait plus à créer son canal et répondait « La radio est trop occupée ». C'est réparé, et tes propres canaux restent protégés.
- **Guerre** : rejoindre la guerre pouvait prendre plusieurs minutes, pour la même raison.
- **Guerre, joueurs loin du serveur** : un joueur compté absent ne pouvait plus revenir dans son combat. Le serveur l'attend maintenant dès qu'il donne un ordre, même en retard.

**Radio**
- Au-delà de 2 répéteurs, les messages passent partout au lieu de suivre un chemin choisi. Sur de vraies radios, presque tous se perdaient.
- Guerre : le jeu et le serveur attendent que les répéteurs aient fini de parler avant d'émettre. Un message que personne ne répète est renvoyé.
- Guerre : le téléphone apprend le temps de réponse du serveur et répète plus vite quand il est rapide.

**La Guerre des Relais Perdus**
- 65 nouveaux meubles pour ta maison, rangés par pièce, et des décors des donjons. Un joueur resté en 3.1.0 ne peut pas entrer dans une maison qui en contient.
- Un combat contre un vrai joueur commence au bout de 5 minutes au plus, au lieu de 15.

**Rapports et remerciements**
- Le rapport que tu peux envoyer depuis le jeu est plus précis : il montre ce que tu as demandé, ce qui est arrivé et ce qui s'est perdu en route.
- **Un grand merci à Éric et à Boutil !** Leurs parties et leurs rapports ont permis de trouver et de corriger les problèmes de radio de cette version.

## 3.1.0
**Tout le monde doit mettre à jour** : la 3.1.0 ne joue pas avec les versions précédentes, dans le donjon comme dans la guerre. Tes héros et ta progression sont conservés.

**La Guerre des Relais Perdus**
- Les deux bases se visitent. Chacune a 16 terrains à vendre, gratuits pour l'instant.
- Ta maison : 12 façades, 6 couleurs, et un intérieur à aménager avec 60 objets au plus, à tourner et à placer au plus fin. Ton camp peut venir la voir, et elle reste à toi d'une guerre à l'autre.
- Les 18 lieux sont plus vivants : les voitures roulent du bon côté, les étals et les bancs se tournent vers la rue.
- Après un vote, « Tes capitales » se met à jour dès la réponse du serveur, et le jeu te dit pour qui ton vote compte.
- Alerte si ta radio a perdu sa région, avec un bouton pour la remettre.

**Le donjon**
- Les héros ont les dessins détaillés de la guerre, vus de face, de côté et de dos. Héros, monstres et robots regardent où ils marchent, puis leur cible.
- Des objets de décor dans les salles, différents dans chaque monde. Ils ne bloquent rien et ne cachent jamais un danger.
- Difficulté revue pour chaque monde et chaque taille d'équipe. En simulation : environ 80 % de parties gagnées en Facile, 69 % en Normale, 40 % en Difficile.
- « Salle d'attente » s'appelle maintenant « Donjon multi ».
- Des scènes animées pendant les attentes, et un sablier sur les héros dont on attend l'ordre.
- Les scènes des personnages de boss (fumée, bourrasque, eau bouillante) vont jusqu'au bout.

**Radio et sécurité**
- Guerre : le serveur apprend par où joindre chaque joueur, au lieu de passer par tous les répéteurs.
- Guerre : une action sans réponse repart plus vite quand le serveur est joint en direct.
- Seul le serveur peut écrire une carte, un tour ou une fin de combat, et l'application refuse d'envoyer à ta radio toute commande inutile au jeu.
- Réglages conseillés pour la radio, à côté du bouton « Choisir ».

## 3.0.0
**La Guerre des Relais Perdus**
- Un nouveau mode dans la même application : deux camps, les Silencers et les Mesh Guardians, se disputent 16 zones dans une guerre permanente par radio. Le premier camp à en tenir 15 gagne.
- Tout le monde peut entrer. Le serveur de la guerre place chaque joueur dans le camp le moins nombreux.
- Combats à 4 contre 4 dans 18 lieux du monde, ordres secrets joués en même temps, 6 classes et 10 niveaux propres à la guerre.
- 19 musiques, avec une couche plus tendue quand un ennemi est en vue. L'application passe de 0,3 à 25 Mo, presque uniquement pour elles.
- Même écran fermé, le téléphone prévient quand un combat t'attend.
- Entraînement et balade possibles sans radio.

**Radio**
- Les messages de la guerre gardent le même chemin de répéteurs tant qu'il marche, avec un chemin de secours. Après plusieurs échecs, ils repassent partout.
- Le serveur confirme les ordres, et un allié renvoie automatiquement le tour que l'autre a raté.
- La radio se relie à nouveau toute seule après un échec de connexion.

**Signaler un problème**
- L'application tient un carnet de bord. Un bouton en prépare une copie à envoyer. Rien ne part tout seul ; ni clés, ni messages, ni position dedans.

**Compatibilité** : dans le donjon, tout le monde doit quitter la 2.9. La 3.0.0 regroupe aussi les nouveautés de la 2.10.0 et de la 2.11.0, qui n'avaient pas été publiées.

## 2.11.0
- Chemins radio : pendant la partie, le jeu apprend par quels relais passent les autres joueurs, puis n'emploie plus que ceux-là au lieu de solliciter tout le secteur. Sans réponse, il revient à la diffusion.
- Simulation (12 à 60 relais) : 64 à 81 % de temps d'antenne en moins à 2 joueurs, 51 à 79 % à 3, 26 à 76 % à 4. À confirmer sur de vraies radios.
- Le menu de la partie montre le chemin employé vers chaque joueur.
- Compatible avec la 2.10.0. Le gain est complet quand tout le monde a la 2.11.0.

## 2.10.0
- Atelier de niveaux : dessine ton propre niveau au doigt (murs, portes, antennes, coffres, pièges, monstres), dans les 5 mondes, éclairé ou dans le noir.
- Le jeu vérifie que le niveau est jouable et montre ce qu'il faut corriger.
- Un niveau réussi peut être envoyé à un autre joueur par radio, ou partagé avec un code à copier.
- À plusieurs : dans le salon, choisis un niveau créé, il est envoyé à toute l'équipe.
- Ces niveaux ne rapportent ni expérience ni objets, et la réserve de chacun reste intacte.
- La soigneuse automatique soigne aussi les petites blessures quand tout est calme, dans toutes les parties. En combat, elle garde son pouvoir pour les blessures de 4 vies ou plus.
- Tout le monde doit avoir la 2.10.0 : elle ne joue pas avec les versions précédentes.

## 2.9.1
- Région radio : le jeu affiche celle de ta radio et ne la change jamais tout seul. S'il n'y en a aucune, il prévient et propose de la choisir dans une liste (régions françaises, ou un autre code) pour l'enregistrer dans la radio.
- Un bouton permet de remplacer la région, après confirmation, puis de remettre l'ancienne.
- Salle d'attente : la région des joueurs est affichée, avec un avertissement si elle risque d'empêcher la partie. Deux régions l'une dans l'autre (#fr et #fr-idf) ont un message à part.
- Salle d'attente : quand la liste des joueurs arrive incomplète, le jeu le remarque et la redemande.
- Avec un firmware ancien, une longue liste de joueurs ne peut plus arriver coupée.
- Compatible en multijoueur avec la 2.9.0.

## 2.9.0
- Un personnage par monde dans la salle du boss final : le Cataphile (Paris), la Gardienne des torii (Japon), le Scalde du Hekla (Islande) et le Joueur de balle (Mexique) rejoignent Khéops92.
- Chacun agit tous les 5 tours, annoncé un tour avant, et touche les héros comme les monstres.
- Règles modifiées : tous les joueurs doivent avoir au moins la 2.9.0.

## 2.8.1
- Deux nouvelles antennes à rallumer, le Pylône et le Relais solaire, avec une animation d'allumage.

## 2.8.0
- Musique d'ambiance : un thème par monde, plus tendu en combat et devant les boss.
- Menu : la musique (coupée, discrète, plus forte) et les bruitages se règlent séparément.
- Compatible en multijoueur depuis la 2.6.2.

## 2.7.0
- Les 40 créatures ont chacune leur voix, leur attaque et leur disparition.
- Les boss crient à leur réveil, et leur grand coup a son propre son et son propre visuel.
- Bestiaire : touche « Écouter » pour entendre une créature déjà rencontrée.
- Compatible en multijoueur avec la 2.6.2.

## 2.6.2
- Multijoueur : seuls des jeux à la même version, ou à une version compatible, peuvent jouer ensemble. Sinon l'entrée est refusée et chacun voit qui doit mettre à jour.
- Les versions 2.4.7 et antérieures ne peuvent pas jouer avec la 2.6.2.

## 2.6.1
- Nouvelle illustration animée à l'accueil : la balise, les six héros, les cinq mondes et leurs boss.

## 2.6.0
- Salle d'attente : un canal commun à tous les joueurs pour voir qui est là, rejoindre une partie ouverte ou inviter quelqu'un.
- Le chef choisit si sa partie est annoncée dans la salle ou reste privée.
- Un joueur qui quitte un salon libère sa place aussitôt chez le chef de partie.

## 2.5.5
- Le Mexique a son vrai décor : jungle et ruines mayas, jeu de balle, cenote turquoise, temple du serpent à plumes. Les cinq mondes sont maintenant redessinés.

## 2.5.4
- Salle du trône : tous les 5 tours, Khéops92 fait tomber la foudre sur 6 cases, annoncées un tour avant.
- Cette version ne joue pas avec les précédentes.

## 2.5.3
- L'Égypte a son vrai décor : murs peints de hiéroglyphes, colonnes papyrus, plafond étoilé, salle d'or ensablée.
- Le sable mouvant forme un entonnoir animé, facile à repérer.
- Khéops92 siège dans la salle du trône.

## 2.5.2
- L'Islande a son vrai décor : orgues de basalte, grotte de glace, landes à geysers, chambre de magma.
- Bouches volcaniques redessinées : fumée quand elles dorment, lave et cadre rouge quand elles brûlent.

## 2.5.1
- Kyoto a son vrai décor : allée de torii, jardin zen, pavillon aux cloisons de papier, sanctuaire de brume.
- Les torii de passage brillent, pour ne pas les confondre avec le décor.

## 2.5.0
- Les Catacombes de Paris ont leur vrai décor : galeries de calcaire, murs d'ossements, piliers noirs et blancs.
- Nouveaux noms des niveaux de Paris.

## 2.4.9
- Chaque héros a ses propres visuels d'attaque, de pouvoir et de défense.

## 2.4.8
- Chaque héros a ses propres sons d'attaque, de pouvoir et de défense.

## 2.4.7
- Quand un ordre se perd, les téléphones se le redemandent et le récupèrent seuls, sans utiliser plus de radio.
- On voit si un joueur attendu réfléchit ou si son téléphone ne répond pas.
- Un dernier appel est lancé avant de passer un joueur, et un joueur passé reprend sa place tout seul.

## 2.4.6
- Rejoindre une partie est beaucoup plus fiable, surtout par répéteurs ou quand on quitte puis revient.
- Les relances du salon et des tours ne sont plus ignorées par les radios et les répéteurs.
- L'écran de recherche indique où en est la demande et permet de la relancer.

## 2.4.5
- Règles simplifiées.

## 2.4.4
- Le nom du créateur, Kheops92, et le numéro de version figurent en bas des règles.

## 2.4.3
- Salon synchronisé : chaque téléphone confirme la liste reçue, le chef la renvoie si besoin.
- Un joueur retiré ne revient plus tout seul.
- Les invités voient la difficulté choisie.

## 2.4.2
- Dans le noir, les monstres à plus de 3 cases d'un héros sont vraiment invisibles.

## 2.4.1
- Difficulté renforcée quand l'équipe a des compagnons automatiques.

## 2.4.0
- Deux nouveaux héros : le Berserker et le Voleur.

## 2.3.0
- Améliorations diverses.

## 2.2.0
- Améliorations des objets.

## 2.1.0
- Mode partagé : l'application MeshCore peut rester ouverte sur la même radio.

## 2.0.x
- 5 mondes au choix, 40 créatures, mini-boss et boss finaux.
- Objets rares à durée limitée, monstres au niveau de l'équipe.
- Équilibrage des difficultés, potions plus rares, nouveau logo.

## 1.1.x
- Nouveaux lieux et monstres, héros qui progressent d'une partie à l'autre.
- On peut échanger sa place avec un compagnon pour ne plus rester coincé.

## 1.0.0
- Première version jouable à 2, 3 ou 4 par radio MeshCore.
