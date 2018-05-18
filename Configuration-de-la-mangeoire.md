### Branchements et pinouts du Raspberry et du détecteur PIR
![](http://www.citybirds.info/wp-content/uploads/2018/05/PIPINS.jpg)
![](http://www.citybirds.info/wp-content/uploads/2018/05/PIRPINS.jpg)

### Installation et configuration
Votre Raspberry Pi doit-être connecté au réseau wifi de votre maison.
Retrouvez son adresse IP (par exemple en vous rendant sur la page d'administration de votre BOX internet ou de votre routeur).
Une fois que vous connaissez l'adresse IP de votre raspberry, connectez-vous en SSH avec le terminal (Mac, Linux) ou [Putty](https://www.putty.org/) (PC).
Par exemple, si votre Raspberry possède l'adresse IP 192.168.0.10, et que vous n'avez pas changé son login/mot de passe par défaut:

`ssh pi@192.168.0.10`

puis saisissez votre mot de passe.

Vous arrivez dans le répertoire par défaut de votre Raspberry (/home/pi/).

Téléchargez l'archive .zip du projet:

`wget https://github.com/eartsupbdx/citybirds/archive/master.zip`

Décompressez l'archive:

`unzip master.zip`

Allez dans le dossier du projet:

`cd citybirds-master`

Installez l'application NODEJS et ses dépendances:

`npm install`

Pendant cette étape, soyez patient: si vous êtes sur un Raspberry PI Zero, en wifi, cela peut prendre quelques minutes, c'est normal.

Editez le fichier index.js pour y placer votre clé API:

`sudo nano index.js`

A la première ligne, remplacez **VOTRE_CLE_API** par la clé qui vous a été attribuée sur le site.
Si vous l'avez oubliée, vous pouvez la retrouver en allant sur votre page profil: [http://www.citybirds.info/profil/](http://www.citybirds.info/profil/)

La mangeoire est conçue par défaut pour fonctionner avec une webcam USB (nous avons fait la nôtre avec une Logitech C170).
Cependant, vous pouvez si vous le désirez utiliser la caméra du Raspberry !

Si c'est votre cas, allez à la ligne 26, et remplacez: 

`fswebcam -d /dev/video0 -p YUYV -r 640x480 --jpeg 90 -s Sharpness=40% --fps 30 image.jpg`

par

`raspistill -o image.jpg`

Enregistrez et fermez le fichier index.js: ctrl+x puis ctrl+o

C'est tout !
