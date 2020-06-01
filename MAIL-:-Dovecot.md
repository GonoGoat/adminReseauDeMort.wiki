# Introduction
Voici la configuration de notre serveur mail (lié à Postfix)<br>
Retrouver sa configuration [ici](https://github.com/GonoGoat/adminReseauDeMort/tree/master/mail)

# Manuel d'installation

<p>Il faut juste build et run le Dockerfile en ouvrant les ports 25,110 et 143 , démarrer les services et ajouter les utilisateurs.</p>

# Configuration

<p> Dovecot est configurable dans le fichier dovecot.conf situé dans /etc/dovecot.conf mais plus particulièrement dans le dossier conf.d, il y a dans ce dossier tous les éléments nécessaire à une bonne configuration.  </p>

# Maintenance

<p>Les mails se trouvent dans /home/nom de l'utilisateur/Maildir</p>

# Validation/Monitoring

# Troubleshooting

<p>Les logs se trouvent dans /var/log/dovecot.log </p>

