# Introduction
Voici la configuration de notre serveur mail (lié à Dovecot)<br>
Retrouver sa configuration [ici](https://github.com/GonoGoat/adminReseauDeMort/tree/master/mail)

# Manuel d'installation
<p>il faut juste build et run le Dockerfile en ouvrant les ports 25,110 et 143 , démarrer les services et ajouter les utilisateurs.</p>

# Configuration
<p>la configuration de postfix se situe dans /etc/postfix/main.cf et master.cf</p>
<p>
les alias se trouvent dans le fichier /etc/aliases ainsi que dans /etc/postfix/alias,</p><p>
la secrétaire est joignable via contact@wt1-9.ephec-ti.be
et la production est joignable via b2b@wt1-9.ephec-ti.be
</p>


# Maintenance

<p>Les mails se trouvent dans /home/nom de l'utilisateur/Maildir</p>

# Validation/Monitoring

# Troubleshooting
<p>logs de postfix : /var/log/mail.log
</p><p>postconf -n pour afficher la configuration de postfix</p>