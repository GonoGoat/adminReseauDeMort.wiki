# Introduction
Voici la configuration de notre réseau utilisateur<br>
Retrouver sa configuration [ici](https://github.com/GonoGoat/adminReseauDeMort/tree/master/Init/R%C3%A9seau%20user%20et%20interne)
# Manuel d'installation
Le réseau utilisateur ne se créée que via Docker-compose. Veuillez lire [l'article](https://github.com/GonoGoat/adminReseauDeMort/wiki/D%C3%A9ploiement-avec-Docker-Compose) à ce sujet.
# Configuration
Le Dockerfile est le seul élément pouvant être modifié.<br>
**A effectuer pour chaque user :** <br>
* `docker exec -it <nomContainer> bash`
* `cat /home/resolv.conf > /etc/resolv.conf`
# Maintenance
Il est possible d'éditer le fichier docker-compose afin d'y ajouter des utilisateurs. Faites toutefois attention à respecter les plages d'adresses IP octroyées à chaque service
# Validation/Monitoring
* DNS : dig
* Web : curl
* Mail : alpine