# Introduction

Le firmware du Flipper Zero est mis à jour régulièrement. Nous travaillons pour assurer le bon fonctionnement de l’appareil. Dans de rares cas, les utilisateurs rencontrent des blocages et des bugs lorsqu’ils travaillent avec Flipper Zero. C’est normal. Pour restaurer le fonctionnement de l’appareil, effectuez un redémarrage.

# Redémarrage Normal
La combinaison de touches GAUCHE + RETOUR redémarre le processeur et effectue un redémarrage normal. Même lorsque le système d’exploitation ne répond pas, le redémarrage du matériel fonctionnera toujours. 
<div align=center>

![reboot](https://user-images.githubusercontent.com/36789344/219487111-3378dcba-2070-4867-a332-0fbef6bc2530.gif)

</div>

# Mode de récupération (DFU)
Dans ce mode, Flipper Zero active le bootloader et est détecté dans l’ordinateur en tant que périphérique DFU. Lorsque le firmware est mis à jour, Flipper Zero entre seul en mode de récupération. Pour quitter ce mode, effectuez un redémarrage. 
Vous devrez peut-être activer manuellement ce mode lorsque le firmware principal du Flipper Zero est cassé et que l’appareil ne démarre pas.

## Activation du mode DFU
1. Appuyez sur GAUCHE + RETOUR en même temps comme un redémarrage normal.
2. Relâchez RETOUR mais ne relâchez pas GAUCHE tant que la voyante bleue ne s’allume pas.
3. Vous verrez un message à l’écran indiquant que le mode DFU est activé.
4. Reconstruire le firmware selon les instructions : [Firmware recovery](https://docs.flipperzero.one/basics/firmware-update/firmware-recovery)

<div align=center>

![ezgif com-video-to-gif (1)](https://user-images.githubusercontent.com/36789344/219870708-d2d71463-3413-45fa-9b04-71e3b382c19f.gif)

</div>

# Mode de récupération complète
Si le bootloader est endommagé, le redémarrage en mode de mise à jour ne fonctionnera pas. Il n’y aura pas d’image sur l’écran de Flipper Zero et le voyant d’état ne fonctionnera pas. Dans ce cas, seul le mode de récupération complète aidera à restaurer l’appareil. 

## Activation mode de récupération complète
1. Déconnectez le Flipper Zero de l'USB.
2. Appuyez sur le bouton OK + RETOUR et maintenez-le enfoncé pendant 30 secondes.
3. Connectez l’appareil à votre ordinateur.
4. Restaurez le firmware en suivant les instructions : [Firmware recovery](https://docs.flipperzero.one/basics/firmware-update/firmware-recovery).

<div align=center>

![ezgif com-video-to-gif (2)](https://user-images.githubusercontent.com/36789344/219870904-9a253164-421a-4496-939d-f5053c8bbdba.gif)

</div>

note: Si le bootloader et le firmware principal sont endommagés, vous devrez agir aveuglément. Il n’y aura pas d’image sur l’écran Flipper Zero et le voyant d’état ne s’allumera pas - c’est normal.

# Redémarrer à partir du menu principal
Vous pouvez redémarrer votre Flipper Zero à partir du menu principal, ce qui peut être utile lorsque vous travaillez sur qFlipper. Pour redémarrer votre Flipper Zero à partir du menu principal, procédez comme suit :

1. Aller dans le menu principal → Settings → Power → Reboot.
2. Sélectionne Flipper OS et appuie sur le bouton OK.

<div align=center>

![ezgif com-video-to-gif (3)](https://user-images.githubusercontent.com/36789344/219871120-72a7c2d0-2aed-4843-8304-051fb6a81802.gif)

</div>

# Redémarrer à partir de la console
Flipper Zero peut être redémarré via l’interface de ligne de commande.
Pour effectuer un redémarrage via la console, procédez comme suit :

1. Connectez votre Flipper Zero à votre PC.
2. Ouvrir Putty.
3. Connectez-vous au port COM Flipper Zero à 115200 bauds.
4. Entrez la commande reboot et appuyez sur Entrée.

Après le redémarrage, le message concernant la perte de connexion apparaîtra.
<div align=center>

![ezgif com-video-to-gif (4)](https://user-images.githubusercontent.com/36789344/219871237-841318e0-9b6d-46ce-a582-7df243dbe7eb.gif)

</div>