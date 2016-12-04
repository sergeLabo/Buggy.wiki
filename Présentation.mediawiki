Ce jeu de voiture a évolué depuis 2010 pour devenir assez complet, avec:
* Blender: link et import, multi scène, mais assez peu de briques logiques
* Les scripts python sont parfois complexes, et si ils sont compliqués, c'est qu'ils sont mal écrits et mal structurés. L'objectif de cette version est de corriger ces défauts.
* La taille du jeu lui donne un niveau quasi pro.


=Un jeu de voiture =
Les voitures sont gérées par le moteur physique de Blender: [http://bulletphysics.org/wordpress/ Bullet] qui comprend un module spécialisé pour les véhicules.


==Contexte==
* Debian Jessie
* Blender 2.72

==Fonctionnalités de cette version==
* Application Andoid pour utiliser un téléphone comme volant, accélérateur, frein et configuration voiture.
* Application créée avec Kivy et buildozer.
* L'application est installable avec un apk dans les sources.
* Le téléphone doit être multi touch.
* Un seul joueur par PC en réseau, sinon 4 maxi avec 2 joysticks.
* Le jeu est contrôlé par un dictateur bienveillant à vie sur un des téléphones.
* Le serveur se lance automatiquement sur le premier PC. Si le jeu est arrêté sur ce PC, ?????

==Extraits==
[[Fichier:Game_05.jpg|400px]]

GUI server

[[Fichier:Car 03.png|400px]]

Wheel

[[File:wheel1.png|400px]]

{{#ev:youtube|iswIEhf45Og}}

=Les fichiers=

=Du python =
[http://www.tutorialsforblender3d.com/GameFunctions/ClassIndex_1.html tutorialsforblender3d.com] Donne toutes les classes du Blender Game Engine Python. Et en particulier [http://www.tutorialsforblender3d.com/GameModule/ClassKX_VechicleWrapper.html Class KX_VehicleWrapper] utilisé par ce jeu.

Les ressources sur ce wiki [[Blender_Game_Bibliographie|Blender_Game_Bibliographie]].

=Principe réseau=
Tous les PC et les téléphones doivent être connectés '''sur un même routeur'''.

==Schéma==
[[Fichier:Reseau shema principe.png|500px]]

==JSON vs OSC==
Tous ce qui est envoyé est converti en JSON, et encodé UTF-8 (json, encode). Le json met tout dans des dictionnaires, le décodage est facile(json, ast sont des modules standard), de même que la récupération des messages triés.

===Tag OSC vs Tag json===

Un message OSC a un tag d'identification. Mes messages json sont construits avec des dictionnaires et des clé qui sont l'équivalent des tags.

===json ast===
<syntaxhighlight lang ="python">
import json
import ast
</syntaxhighlight>

'''Encodage de data'''
<syntaxhighlight lang ="python">
if isinstance(data, dict):
    json_data = json.dumps(data)
</syntaxhighlight>

ou, il faut que je vérifie ça !!!!!!!!!!!!!!!!!!!!!!!!!!!!!

<syntaxhighlight lang ="python">
if isinstance(data, dict):
    json_data = json.dumps(data).encode("utf-8")
</syntaxhighlight>

'''Décodage d'un message'''
<syntaxhighlight lang ="python">
decoded_message = ast.literal_eval(message.decode("utf-8"))
</syntaxhighlight>


Message reçu dans blender:
<syntaxhighlight lang ="python">

data = {'buggygame': {'level': 1, 'start': 1, 'classement': [], 'reset': 0},
        'players': {'192.168.1.4': {'port': 36313, 'position': 1, 'insert': 1406360310, 'car': {'name': 'yy',
                                                                                             'time': 0,
                                                                                             'loc': [30, -15, 10],
                                                                                             'rot': [[1, 0, 0], [0, 1, 0],[0, 0, 1]]}
                                }

                 },
         'phone': {'toto': {'accy': 10, 'accel': 0, 'brake': 0}
}
</syntaxhighlight>

Le message avec le tag "players" est récupéré avec:
<syntaxhighlight lang ="python">
    if "players" in data:
        # Recup de players
        players_dans _data = data["players"]
</syntaxhighlight>

===Exemple===
Tous les nombres sont convertis en entiers, à 1/100 près, pour avoir des messages plus courts, et que le routeur passe le débit.
A vérifier !!!!!!!!!!!!!!

====Aux téléphones====
<syntaxhighlight lang="python">
{"Liste des joueurs": ["toto", "titi"]}
</syntaxhighlight>

=====Messages envoyés par le serveur toutes les secondes en Multicast=====
<syntaxhighlight lang="python">
{'Ip Adress': '192.168.1.5'}
</syntaxhighlight>

===Tous les messages===
<syntaxhighlight lang ="python">


###########################################
# Mesagges reçu et envoyés par le serveur #
###########################################

# Config:
## Nom des joueurs blender ['pc4', 'pc5']
## Nom des téléphones connectés ['pc4', 'pc5']
## Dictateur: pc4

################  RECU  ###################

# Demande_de_players_list =
"Give me players list and dictateur"
# Réponse
{"Dictateur": {"dbv_name": "pc4", "dbv_exist": 1}, "Liste des joueurs": ["pc4", "pc5"]}

# Reçu de server GUI
{"From server GUI": {"reset": 0, "level": 1, "start": 0}}

# Reçu des téléphones
{"phone": {"pc4": { "brake": 0,
                    "accy": -15,
                    "accel": 59,
                    "tuning": { "adherence": 50,
                                "puissance": 50,
                                "raideur": 50,
                                "roulis": 50,
                                "amortissement": 50}}},
                    "Game": {   "reset": 0,
                                "start": 1,
                                "level": 1}}

{"phone": {"pc5": { "brake": 0,
                    "accy": -12,
                    "accel": 0,
                    "tuning": { "adherence": 50,
                                "puissance": 50,
                                "raideur": 50,
                                "roulis": 50,
                                "amortissement": 50}}},
                    "Game": {   "reset": 0,
                                "start": 0,
                                "level": 1}}
# Reçu de blender
{"joueur": {    "time": 0,
                "name": "pc4",
                "loc": [150, -300, 140],
                "rot": [[100, 0, 0], [0, 100, 0], [0, 0, 100]]}}

{"joueur": {    "loc": [-149, -995, 516],
                "rot": [[99, 0, 0], [0, -15, 98], [0, -98, -15]],
                "time": 0,
                "name": "pc5"}}


###############  ENVOYE  ##################

# Server IP en Multicast
{"Ip Adress": "192.168.1.4"}

# Envoi aux blender de
{"buggygame":   {   "level": 1, "start": 1, "reset": 0, "classement": []},
                    "phone": {  "pc4": {    "brake": 0,
                                            "accy": -15,
                                            "insert": 1436799591,
                                            "tuning": { "adherence": 50,
                                                        "puissance": 50,
                                                        "amortissement": 50,
                                                        "roulis": 50,
                                                        "raideur": 50},
                                            "accel": 59},
                                "pc5": {    "brake": 0,
                                            "accy": -12,
                                            "insert": 1436799591,
                                            "tuning": { "adherence": 50,
                                                        "puissance": 50,
                                                        "amortissement": 50,
                                                        "roulis": 50,
                                                        "raideur": 50},
                                            "accel": 0}},
                    "players": {"192.168.1.4": {"insert": 1436799591,
                                                "position": 0,
                                                "car": {"loc": [150, -300, 142],
                                                        "time": 0,
                                                        "rot": [[100, 0, 0],
                                                                [0, 100, 0],
                                                                [0, 0, 100]],
                                                "name": "pc4"},
                                                "port": 39602},
                                "192.168.1.8": {"insert": 1436799591,
                                                "position": 1,
                                                "car": {"loc": [-149, -963, 397],
                                                        "time": 0,
                                                        "rot": [[99, 0, 0],
                                                                [0, -98, 17],
                                                                [0, -17, -98]],
                                                        "name": "pc5"},
                                                        "port": 52537}}}
</syntaxhighlight>

====JSON est plus adapté que OSC====
Avec des messages aussi verbeux, OSC n'est pas du tout adapté.

De plus, dans blender il faut du python 3, et le seul script qui décode est OSC.py pour python 3.

=Lancement du jeu=
==Jeu en réseau avec téléphone==
Il faut lancer le jeu sur un PC, puis l'application sur un téléphone.

Le lien téléphone <--> PC est fait en répondant à "Who are you ?" sur le téléphone.

On peut aussi jouer sans téléphone.

==Jeu sans réseau et sans téléphone mais jusqu'à 4 joueurs sur un seul PC==
Ne pas lancer de serveur.

=Application Android Wheel=
Récupérer le fichier whee.apk sur GitHub et l'installer sur le téléphone.

=Fichiers sur GitHub=
* https://github.com/sergeLabo/Buggy2.74



=Bugs connus=
* Pas d'accent dans les "print" dans les __init__() de kivy !
