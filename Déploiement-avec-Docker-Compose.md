# Introduction
Il existe plusieurs moyen de déployer nos services. Tous sont installables un par un avec docker run (fourni sur le DockerHub et sur la page du service en question). Toutefois, il est plus aisé de le construire à l'aide d'un Docker-Compose.
## Installation
### Prérequis
* Cloner le repository GitHub : `git clone https://github.com/GonoGoat/adminReseauDeMort`
* Installer docker-compose : `apt-get install docker-compose`
* (Etre avec un user étant sudoer)
### Réseau interne
Une fois sur le repository cloné :
* `cd "Init/Réseau user et interne"`
* `docker-compose up -d`
### Réseau externe
Une fois sur le repository cloné :
* `cd "Init/Réseau externe"`
* `docker-compose up -d`
### Remarque
VoIP n'étant pas installé sous Docker, il n'est pas installé à l'aide du Docker-compose. Rendez-vous sur [son manuel d'installation](https://github.com/GonoGoat/adminReseauDeMort/wiki/VOIP#manuel-dinstallation) pour plus d'informations.<br>
Le réseau utilisateur n'est réalisable qu'à l'aide du Docker-compose du réseau interne.