# Suivi des réparations

## 21/7/2018

Après des mois sans toucher à un Commodore, il était temps de s'y remettre. Avec [@imperatrice](https://github.com/imperatrice), nous avons repris le chantier. 
[@imperatrice](https://github.com/imperatrice) ayant adopté [P5542359](https://github.com/shazz/Repairing-a-C64/wiki/P5542359) (aussi connu sous le nom de @Winky), il était logique de recommencer par celui-ci.

Après avoir montré à [@imperatrice](https://github.com/imperatrice) la carte de piggyback et en gros comment ça marche un C64 (sortie NTSC, joystick, alimentation, lecteur de disquette, clavier), nous avons rebranché [P5542359](https://github.com/shazz/Repairing-a-C64/wiki/P5542359).

Constat, le C64 démarre bien, seul problème, des bugs d'affichage:

* par ligne, les caractères n'arrêtent pas de changer de couleur (sorte de cycling par ligne, pas pas caractère)
* en haut à gauche de l'ècran il semble que certains caractères ne s'affichent pas
* plus le temps passe, plus le problème d'affichage disparaît (de droite vers la gauche) jusqu'à disparaître complètement

## 25/07/2018

Nous travaillong toujours sur le [P5542359](https://github.com/shazz/Repairing-a-C64/wiki/P5542359), qui d'ailleurs a maintenant un surnom !
En regardant de précédents échanges avec Ray, la liste des coupables potentiels (voir http://personalpages.tds.net/~rcarlsen/cbm/c64/c64-ic.txt):

* la Color RAM (U6)
* une RAM 8K (U9 - U12, U21 - U24)
* le PLA (U17, mais déja testé et OK)
* CD4066 (U16)
* 74LS74 LOGIC, DIVIDER (U29) (mais pas vraiment le même symptôme: http://www.breadbox64.com/c64-repair-logs/commodore64/assy-250407-rev-b-3/)

Nous avons donc avec [@imperatrice](https://github.com/imperatrice) apporté le C64 au makerspace local pour pouvoir désouder/resouder quelques puces et voir si le coupable est trouvé... ou non.

Nous avons donc:

- enlever la plaque de masse sous la carte mère et ce n'est déjà pas une mince affaire
- désouder, socketiser et remplacer la Color RAM. Résultat: pas mieux.
- désouder, socketiser et remplacer le CD4066. Résultat: pas mieux.

![Resultat socket](https://github.com/shazz/Reparations-de-Commodore/blob/master/photos/P5542359_CM250425/IMG-3202_TN.JPG)
![Resultat soudure](https://github.com/shazz/Reparations-de-Commodore/blob/master/photos/P5542359_CM250425/IMG-3203_TN.JPG)

- nous avons également enlevé le SID responsable de la génération du son, dans l'idée qu'il pourrait faire interférence. Résulat: pas mieux.
- après avoir porté un regard plus attentif à la carte électronique, nous nous sommes rendus compte que @Winky avait subi plusieurs modifications dans sa (ses?) vie(s) entiérieure(s). C'est pourquoi nous avons regardé au niveau des résistances/capas/diodes si aucun changement majeurs n'avais été fait. Résultat: rien de concluant pour le moment.
- nous nous sommes finalement questionné sur l'aspect étrange du plan de masse (cf photo ci-dessous), sans conclusion pour le moment.

![Resultat soudure](https://github.com/shazz/Reparations-de-Commodore/blob/master/photos/P5542359_CM250425/IMG-3204_TN.JPG)


## 19/9/2018

En attendant de pouvoir continuer de réparer @Winky, nous avons décidé de nous atteler au commodore [P5207404](https://github.com/shazz/Reparations-de-Commodore/wiki/P5207404) alias @BigTrauma.  

Etant donné que @shazz avait déjà étudier ce commodore auparavant nous avions déjà des informations sur les causes potentielles de pannes ainsi que des pistes de réparation.   
Après avoir alimenté et branché @BigTrauma sur la télé, nous avons pu observer exactement la même image que décrite sur sa page. Nous avions alors plusieurs pistes de réparations mais toutes concernant les RAM 8K. Seulement voilà la panne pouvais venir de U12, U24, U9 et U11.... ou U13, ou même de toutes!!  

Vu qu'il fallait bien commencer quelques part nous avons donc décidé de suivre en premier le résultat de la [Cartouche de diagnostique 781220](https://github.com/shazz/Reparations-de-Commodore/wiki/Carte-de-diagnostique-781220). Cette dernière indiquait 2 flashs, donc qu'il fallait changer U24. Comme à notre habitude, muni d'un fer à souder bien chaud, d'une pompe à déssouder et d'un style de flux nous avons commencé à déssouder la RAM 8K. Après plusieurs essais, rajout de flux, de soudure, soudage, déssoudage, nous avons finalement réussi à enlever le plus de soudure que nous pouvions... mais voilà au moment d'enlever le composant avec une pince plates pour le décoller tout doucement, la pince à dérapée et nous avons décollé une piste!...   

Mais pas de panique.. nous avons changer notre casquette d'électronicien pour celle de chirurgien et après quelques soudures et un raccord à l'aide d'une patte de résistance, le test de continuité nous a appris que la piste était bien réparée. Nous avons donc soudé une socket et pluggé une RAM toute neuve dessus.   
Tout content nous branchons notre commodore mais surprise... l'écran reste complètement noir! Nous changeons la RAM avec une autre, pareil. Nous faisons des tests de continuité sur toutes les pattes du composant, en vain. Cependant en étendant nos tests de continuité aux autres composants nous nous rendons compte que le pin 9 (A7) de la RAM n'est pas connecté aux mêmes pins des autres RAM: nous avons sûrement dû couper la piste avec la pince lorsque nous avons déssoudé la RAM. Deuxième intervention chirurgicale, au dos de la carte nous soudons un fil entre les pin 9 de U24 et U23.
Nous alimentons le commodore... écran toujours noir...   

Nous décidons de refaire un test avec la [cartouche de diagnostique 781220](https://github.com/shazz/Reparations-de-Commodore/wiki/Carte-de-diagnostique-781220), cette fois nous n'observons qu'un seul flash! Cela signifie que U12 est à changer, cela tombe bien elle était dans notre liste du début!  
La suite au prochain épisode... :)