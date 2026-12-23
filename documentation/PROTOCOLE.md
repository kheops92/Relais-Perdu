# Le protocole radio

## Principe

Il n'y a pas de serveur. Le moteur du jeu est déterministe et n'utilise que des entiers : avec le même départ et les mêmes ordres, tous les téléphones obtiennent la même partie. On n'échange donc que les ordres.

## Liaison

- **Téléphone et radio** : Bluetooth LE, protocole « companion » de MeshCore.
- **Canal** : « RelaisPerdu », créé sur un emplacement libre de la radio et effacé quand on quitte le salon.
- **Clé du canal** : les 16 premiers octets de `SHA-256("relais-perdu/" + CODE)`, où `CODE` est le code de partie à 5 caractères. Toute personne qui connaît le code peut lire la partie : ce n'est pas un moyen d'échanger des secrets.
- **Format binaire** : datagrammes de canal, type `0xFF52`. Ce numéro fait partie de la plage que MeshCore réserve aux essais. Un numéro définitif reste à demander.
- **Format texte** : si un firmware ne connaît pas les datagrammes, le même paquet part en message texte, sous la forme `RP1:` suivi du paquet en base64.

## Paquets

Premier octet : type dans les 4 bits bas, version du protocole (12) dans les 4 bits hauts. Les nombres sur plusieurs octets commencent par l'octet de poids faible.

| Type | Nom | Rôle |
|---|---|---|
| 1 | HELLO | Un joueur demande à entrer, ou confirme la liste reçue |
| 2 | LOBBY | Le chef annonce le salon, puis le départ |
| 3 | TURN | Les ordres du tour en cours et du précédent |
| 4 | SNAPREQ | Demande de l'état complet |
| 5 | SNAP | État complet, en morceaux de 80 octets au plus |
| 6 | CHAT | Phrase rapide ou message court |

### HELLO

`type · joueur (4) · classe · fiche (4) · longueur du nom · nom · version du salon`

La fiche contient la classe, le niveau et les deux objets emportés. La version du salon vaut 0 tant que le joueur n'a rien reçu.

### LOBBY

`type · partie · départ (0/1) · graine (4) · monde et difficulté · nombre de joueurs · joueurs… · version du salon`

Chaque joueur : `identifiant (4) · fiche (4) · longueur du nom · nom`.

La version du salon augmente à chaque changement. Chaque invité la renvoie dans un HELLO. Tant qu'une confirmation manque, le chef répète l'annonce, de plus en plus espacée. Une annonce plus ancienne que la dernière reçue est ignorée.

### TURN

`type · partie · joueur · tour (2) · époque · empreinte (2) · empreinte précédente (2) · masques · ordres…`

Les masques indiquent quels joueurs ont un ordre dans le paquet : tour en cours dans les 4 bits bas, tour précédent dans les 4 bits hauts. Un ordre tient sur 3 octets : case d'arrivée, action, cible.

Chaque paquet reprend **tous les ordres connus**, pas seulement ceux de l'expéditeur. N'importe quel joueur peut ainsi réparer un message perdu.

### CHAT

`type · partie · joueur · numéro du message · phrase rapide · texte`

## Pertes et désaccords

- Un ordre sans réponse est renvoyé après environ 15, 25, 40, 60, 90 puis 120 secondes.
- Si deux empreintes diffèrent, tous les téléphones appliquent le même classement pour choisir la bonne version. Celui qui est en retard demande un SNAP.
- Un joueur absent peut être passé, puis revenir en cours de partie.
