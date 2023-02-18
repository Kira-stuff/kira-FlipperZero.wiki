# Premier pas
## Allumage
Une fois reçu, le Flipper Zero est en mode transport. Dans ce mode, seule l'horloge interne du microcontrôleur est alimentée. Pour allumer le Flipper Zero, appuyez sur le bouton RETOUR et maintenez-le enfoncé pendant trois secondes.

<div align=center>

![flipper_power_on](https://user-images.githubusercontent.com/36789344/219485856-da87f813-e145-4529-ae4d-89e419f302d9.gif)

</div>




## Reboot
Le Firmware du Flipper Zero est toujours en développement et certaines de ses fonctionnalités peuvent être instables. L'appareil peut se bloquer pendant l'utilisation - redémarrez votre Flipper Zero en appuyant et en maintenant enfoncés les boutons GAUCHE et RETOUR.

<div align=center>

![reboot](https://user-images.githubusercontent.com/36789344/219487111-3378dcba-2070-4867-a332-0fbef6bc2530.gif)

</div>

## Installation de la carte microSD
La carte microSD stocke toutes sortes de données - clés, cartes, télécommandes, bases de données, etc. La carte microSD est requise pour la mise à jour du firmware, il est donc important d’installer la carte microSD AVANT de mettre à jour votre appareil.
Flipper Zero prend en charge les cartes microSD d’une capacité allant jusqu’à 128 Go, cependant, nous vous recommandons d’utiliser des cartes microSD d’une capacité de 16 Go ou 32 Go.

<div align=center>

![ezgif com-video-to-gif](https://user-images.githubusercontent.com/36789344/219869396-64cef57f-c803-4990-a1c3-97a7fae86174.gif)


</div>

Note importante : Tous les smartphones et ordinateurs modernes communiquent avec la carte microSD via une interface SDIO haut débit, mais Flipper Zero utilise une interface SPI lente et économe en énergie. Dans les cartes microSD bon marché et de mauvaise qualité, le mode SPI peut être mal implémenté ou ne pas être pris en charge du tout. Par conséquent, il est important d’utiliser des cartes microSD de marque de haute qualité telles que SanDisk, Kingston, etc.

### Si la carte microSD ne fonctionne pas
Après l’installation de la carte microSD, un message d’erreur de montage peut apparaître sur l’écran de l’appareil :

<div align=center>

![sd](https://user-images.githubusercontent.com/36789344/219869607-17fb06ab-0739-4011-99bf-9b868bfe0666.png)

</div>

Cette erreur peut se produire pour les raisons suivantes :
* La carte microSD possède un système de fichiers autre que FAT32 ou exFAT.
* Il n’y a pas de système de fichiers sur la carte microSD.
* La carte microSD est endommagée.

Pour résoudre le problème :
1. Formatez la carte mémoire selon les instructions: Voir Annexe sur MicroSD. Toutes les données de la carte mémoire seront supprimées.
2. Sur l’écran d’accueil de l’appareil, appuyez sur 
![Capture](https://user-images.githubusercontent.com/36789344/219869969-7c5691a6-8182-4023-aebe-257c2ab55fb7.PNG) pour fermer le message.
3. Si le message d’erreur persiste, remplacez la carte microSD par une autre carte.

Note: Vous avez besoin de la carte microSD pour mettre à jour le firmware
La mise à jour du micrologiciel ne fonctionnera pas si la carte mémoire n’est pas présente ou ne fonctionne pas correctement.