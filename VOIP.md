# Introduction
Voici la configuration de notre serveur VoIP<br>
Retrouver sa configuration [ici](https://github.com/GonoGoat/adminReseauDeMort/tree/master/asterisk)
# Manuel d'installation
<p>L'installation d'asterisk nécessite quelques étapes:</p></br>
<p>-premièrement il faut build l'image docker et la run en ouvrant les ports nécessaires</p><p>
-ensuite il faut se rendre dans le dossier /contrib/scripts se trouvant dans asterisk.17.4 lors du dockerfile</p><p>
- ./install_prereq install</p><p>
- cd  ../..</p><p>
- ./configure</p><p>
- maake && make install</p><p>
- make samples </p><p>
- make config</p><p>
- make install-logrotate</p><p>
-ensuite il faut aller remplacer extensions-sip-voicemail.conf par les fichiers correspondants </p><p>
-lancer asterisk et fail2ban</p>

# Configuration
<p>créer un utilisateur dans sip.conf et l'envoyer vers le contexte correspondant, et ensuite créer le dialplan de se contexte dans extensions.conf (et ajouter son voicemail dans voicemail.conf si besoin).</p>

# Maintenance

<p></p>

# Validation/Monitoring

<p></p>

# Troubleshooting
<p>- commandes utiles au troubleshooting:</p><p>- asterisk -rvvv :</p><p>
- sip show peers(module load chan_sip.so) , console dial numero@extension , sip set debug on</p><p>
-sinon aller voir dans /var/log/asterisk/messages </p>