Installez la mangeoire près d'une fenêtre, à une distance suffisante de votre BOX internet pour qu'elle puisse capter votre réseau wifi.
A chaque mouvement détecté, votre mangeoire va poster une image sur le profil du site www.citybirds.info.
Pensez à l'installer en dehors de toute zone d'activité humaine: passage de voiture, d'humains, et bien sûr de chats !

Gardez à l'esprit que les oiseaux sont des êtres craintifs: placer la boîte en hauteur, par exemple sous un appentis, ou dans le coin d'une fenêtre les mettra plus en confiance.

Il faudra sans doute plusieurs jours avant qu'ils repèrent votre mangeoire, alors soyez patients, et donnez-leur le temps de s'habituer. Une fois l'habitude prise, ils viendront nombreux se restaurer !

Une fois qu'elle est installée et configurée, lancez le programme en vous connectant en SSH:

`ssh pi@<votre-adresse-ip>`

Puis rendez-vous dans le dossier où vous avez installé le programme: 

`cd /home/pi/citybirds-master/`

Et enfin, lancez le programme: 

`node index.js`

