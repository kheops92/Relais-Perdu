# Le protocole radio

Cette page décrit surtout le **donjon**. La guerre a sa propre partie, [à la fin](#la-guerre-des-relais-perdus).

## Principe

Le donjon n'a pas de serveur. Le moteur du jeu est déterministe et n'utilise que des entiers : avec le même départ et les mêmes ordres, tous les téléphones obtiennent la même partie. On n'échange donc que les ordres.

## Liaison

- **Téléphone et radio** : Bluetooth LE, protocole « companion » de MeshCore.
- **Canal** : « RelaisPerdu », créé sur un emplacement libre de la radio et effacé quand on quitte le salon.
- **Clé du canal** : les 16 premiers octets de `SHA-256("relais-perdu/" + CODE)`, où `CODE` est le code de partie à 5 caractères. Toute personne qui connaît le code peut lire la partie : ce n'est pas un moyen d'échanger des secrets.
- **Format binaire** : datagrammes de canal, type `0xFF52`. Ce numéro fait partie de la plage que MeshCore réserve aux essais. Un numéro définitif reste à demander.
- **Format texte** : si un firmware ne connaît pas les datagrammes, le même paquet part en message texte, sous la forme `RP1:` suivi du paquet en base64.
- **Région** : les paquets partent avec la région par défaut de la radio (`CMD_GET_DEFAULT_FLOOD_SCOPE`). Le jeu ne l'écrit (`CMD_SET_DEFAULT_FLOOD_SCOPE`) qu'à la demande du joueur, puis la relit pour vérifier.

## Paquets

Premier octet : type dans les 4 bits bas, version des règles (16, modulo 16) dans les 4 bits hauts. Les nombres sur plusieurs octets commencent par l'octet de poids faible.

| Type | Nom | Rôle |
|---|---|---|
| 1 | HELLO | Un joueur demande à entrer, ou confirme la liste reçue |
| 2 | LOBBY | Le chef annonce le salon, puis le départ |
| 3 | TURN | Les ordres du tour en cours et du précédent |
| 4 | SNAPREQ | Demande de l'état complet |
| 5 | SNAP | État complet, en morceaux de 80 octets au plus |
| 6 | CHAT | Phrase rapide ou message court |
| 7 | LEAVE | Un invité quitte le salon : sa place se libère |
| 8 | NOPE | Le chef refuse un joueur dont la version est incompatible |
| 9 | NIV | Un niveau créé, en morceaux de 84 octets au plus |

### HELLO

`type · joueur (4) · classe · fiche (4) · longueur du nom · nom · version du salon · version du jeu (2)`

La fiche contient la classe, le niveau et les deux objets emportés. La version du salon vaut 0 tant que le joueur n'a rien reçu.

### LOBBY

`type · partie · départ (0/1) · graine (4) · monde et difficulté · nombre de joueurs · joueurs… · version du salon · version du jeu (2)`

Chaque joueur : `identifiant (4) · fiche (4) · longueur du nom · nom`.

La version du salon augmente à chaque changement. Chaque invité la renvoie dans un HELLO. Tant qu'une confirmation manque, le chef répète l'annonce, de plus en plus espacée. Une annonce plus ancienne que la dernière reçue est ignorée.

### TURN

`type · partie · joueur · tour (2) · époque · empreinte (2) · empreinte précédente (2) · masques · ordres…`

Les masques indiquent quels joueurs ont un ordre dans le paquet : tour en cours dans les 4 bits bas, tour précédent dans les 4 bits hauts. Un ordre tient sur 3 octets : case d'arrivée, action, cible.

Chaque paquet reprend **tous les ordres connus**, pas seulement ceux de l'expéditeur. N'importe quel joueur peut ainsi réparer un message perdu.

### CHAT

`type · partie · joueur · numéro du message · phrase rapide · texte`

## Versions compatibles

Deux jeux qui n'ont pas les mêmes règles ne calculeraient pas la même partie. Chaque version des règles a donc un numéro, présent dans tous les paquets. HELLO et LOBBY portent aussi la version du jeu, et gardent la même forme d'une version à l'autre : chaque joueur peut ainsi savoir qui doit se mettre à jour. Les mises à jour qui ne touchent ni aux règles ni aux paquets restent compatibles entre elles.

## Donjon multi (la salle d'attente)

- Il utilise un second canal, « RelaisPerdu Salle », commun à tous les joueurs. L'application le crée en entrant et l'efface en sortant.
- Chaque joueur y annonce son nom, son héros, son niveau, sa version, sa région radio et, s'il le veut, sa partie ouverte. La région est ajoutée en fin de paquet, sur 14 octets au plus : la 2.9.0 l'ignore.
- Pour ménager la radio : une annonce toutes les 4 minutes environ (2 minutes 30 pour une partie ouverte), plus espacée quand il y a du monde. Quand un joueur arrive, un seul des présents lui envoie la liste pour tous. Elle indique le nombre de joueurs : s'il en manque, le nouveau venu la redemande, 4 fois au plus.
- Une invitation est répétée jusqu'à 3 fois tant que le téléphone invité n'a pas confirmé sa réception.
- L'application quitte la salle quand la partie commence, ou après 45 minutes sans activité.

## Pertes et désaccords

- Les radios et répéteurs MeshCore ignorent un paquet identique à l'un des 160 derniers. Les paquets HELLO, LOBBY, TURN et SNAPREQ se terminent donc par un numéro qui change à chaque envoi.
- Quand un ordre manque, un des joueurs en attente pose la question après environ 18 secondes : un TURN sans ordre, avec le bit 5 de l'octet « joueur » et la liste des ordres connus. Le joueur attendu répond qu'il réfléchit, ou renvoie son ordre. Sans réponse, les demandes suivantes contiennent tous les ordres connus, puis s'espacent jusqu'à 2 minutes.
- Si deux empreintes diffèrent, tous les téléphones appliquent le même classement pour choisir la bonne version. Celui qui est en retard demande un SNAP.
- Un joueur absent peut être passé, puis revenir en cours de partie.

## Chemins

- Une diffusion est répétée par tous les répéteurs du secteur. En écoutant les copies de ses propres messages et de ceux des autres (trames `0x88` de la radio), le jeu apprend par quels répéteurs on se joint.
- Un message qui peut suivre un chemin connu part avec la liste de ses répéteurs, si le chemin compte 2 répéteurs au plus et coûte moins cher qu'une diffusion. Sinon, il est diffusé. La limite vient de vraies parties : par 3 répéteurs choisis ou plus, 6 messages sur 55 sont arrivés ; en diffusant, 10 sur 15 pour l'un de ces joueurs.
- **Donjon** : sans réponse, on essaie un autre chemin, puis on diffuse.
- **Guerre** : le chemin habituel ne change pas tant qu'il marche. Un message perdu repart par un chemin qui évite les mêmes répéteurs. Au troisième échec de suite, il est diffusé, et trois échecs de suite du chemin habituel le font changer.

Mesures faites avant cette limite, avec des chemins de toutes longueurs :

| Moyenne de 40 combats simulés, 66 répéteurs | Diffusion | Chemins |
|---|---|---|
| Émissions par message | 48 | 11 |
| Temps de radio par tour, tous répéteurs confondus | 219 s | 71 s |
| Émission du répéteur le plus chargé | 6,9 % | 4,6 % |

## La Guerre des Relais Perdus

- **Canal** : « Guerre Relais », commun à tous les joueurs, créé en rejoignant la guerre. Datagrammes de type `0xFF53`, dans la plage que MeshCore réserve aux essais.
- **Serveur** : une radio reliée à l'arbitre. Les téléphones ne calculent rien d'officiel : ils envoient des demandes et affichent ce qu'ils reçoivent.
- **Inscription** (156 octets au plus) : la radio du joueur la signe avec sa clé Ed25519. Le serveur répond par le camp et la clé de ce camp.
- **Chiffrement** : chaque message est chiffré et authentifié avec une clé propre au joueur, ou au camp. Les numéros déjà vus sont refusés.
- **Tailles** : un ordre fait 13 octets, la vue d'un tour une trentaine à une quarantaine.
- **Pertes** : le serveur confirme les ordres quand il attend encore d'autres joueurs. Un téléphone sans nouvelles redemande, de plus en plus rarement. Un allié peut renvoyer le tour qu'un autre a raté.
- **Maisons** : un achat ou une façade tient dans un message très court. Un intérieur complet, 60 objets avec leur place et leur côté, tient dans un seul message de 158 octets au plus. Il ne part que si un joueur l'enregistre ou entre dans la maison, et pas du tout si le visiteur a déjà la dernière version. Ces messages passent après les combats et la carte.
- **Réponses** : le serveur apprend par quels répéteurs joindre chaque joueur. Si une action reste sans réponse, le téléphone la renvoie après 10 secondes quand le serveur est joint en direct, 12 à 25 sinon, selon le temps de réponse mesuré.
- **Écouter avant de parler** : une diffusion attend que les répéteurs se taisent depuis environ 3 secondes, 8 secondes au plus. Si aucune copie n'est entendue 5 secondes après, elle est renvoyée. En direct avec le serveur, rien n'attend.
- **Temps d'antenne** : le serveur s'arrête d'émettre avant 9 % d'une heure, pour rester sous la limite de 10 %. Les tours s'espacent alors.
