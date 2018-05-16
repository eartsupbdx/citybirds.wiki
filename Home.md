# Bienvenue sur le wiki Citybirds !

Avant toute chose, créez votre compte sur le site [http://www.citybirds.info/](http://www.citybirds.info/).
Une fois votre inscription terminée, notez bien la clé API qui vous est attribuée, et gardez-la pour vous, elle est confidentielle !


## Assemblage de la mangeoire
TODO : MARION

## Installation
Votre Raspberry Pi doit-être connecté au réseau wifi de votre maison.
Retrouvez son adresse IP (par exemple en vous rendant sur la page d'administration de votre BOX internet ou de votre routeur).
Une fois que vous connaissez l'adresse IP de votre raspberry, connectez-vous en SSH avec le terminal (Mac, Linux) ou [Putty](https://www.putty.org/) (PC).
Par exemple, si votre Raspberry possède l'adresse IP 192.168.0.10, et que vous n'avez pas changé son login/mot de passe par défaut : 
`ssh pi@192.168.0.10`
puis saisissez votre mot de passe.

Vous arrivez dans le répertoire par défaut de votre Raspberry (/home/pi/).

Téléchargez l'archive .zip du projet: 
`wget https://github.com/eartsupbdx/citybirds/archive/master.zip`

Décompressez l'archive: 
`unzip master.zip`

Allez dans le dossier du projet: 
`cd citybirds-master`

Installez les dépendances du projet: 
`npm install`

Pendant cette étape, soyez patient: si vous êtes sur un Raspberry PI Zero, en wifi, cela peut prendre quelques minutes, c'est normal.

Editez le fichier index.js pour y placer votre clé API: 
`sudo nano index.js`

A la première ligne, remplacez VOTRE_CLE_API par la clé qui vous a été attribuée sur le site.
Si vous l'avez oubliée, vous pouvez la retrouver en allant sur votre page profil: [http://www.citybirds.info/profil/](http://www.citybirds.info/profil/)

## Configuration