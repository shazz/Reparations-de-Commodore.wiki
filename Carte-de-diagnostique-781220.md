TODO: A traduire !

### Tests des puces RAM 8K

Si une erreur liée à la mémoire est détectée lors du test au lancement de la cartouche (20 secondes), l'écran se mettra à flasher (noir et blanc) avec une pause entre chaque série. Le nombre de flash indique quelle puce est non fonctionnelle.

Le tableau ci-dessous indique pour la [révision de la carte mère](https://github.com/shazz/Reparations-de-Commodore/wiki/Cartes-M%C3%A8res-du-C64), quelle puce est défectueuse pour quel nombre de flash.

|Flash|C64 Rev A/B|C64 Rev B-3|C64 Rev E (C64C)|C128|C128D|Bit de données|
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
|**Nb RAMs**|**8**|**2**|**2**|**16**|**4**|**-**|
|1|U12|U9|U11|U45 / U53|U39 / U41|7|
|2|U24|U9|U11|U44 / U52|U39 / U41|6|
|3|U11|U9|U11|U43 / U51|U39 / U41|5|
|4|U23|U9|U11|U42 / U50|U39 / U41|4|
|5|U10|U10|U10|U41 / U49|U38 / U40|3|
|6|U22|U10|U10|U40 / U48|U38 / U40|2|
|7|U9|U10|U10|U39 / U47|U38 / U40|1|
|8|U21|U10|U10|U38 / U46|U38 / U40|0|

Si plus d'une puce est défectueuse, le test exécutera la séquence pour la 1er problème détecté. Une fois la puce remplacée, la séquence sera celle de la prochaine puce défectueuse. Et cela continuera jusqu'à temps que toutes les puces défectueuses soient remplacées.

Ce test initial fonctionne même si la majorité des puces sont enlevées de la carte mère à l'exception du MPU, PLA et VIC. Ceci permet d’éliminer ces puces non obligatoires comme sources du problème.

If the Dead Test executes a Flash Code Sequence and RAM replacement or Socketed IC Removal **does not correct the problem**, use a **scope to verify the defective Data Line**. Once this is accomplished it may be necessary to begin clipping IC pins associated with the Data Line.

1. Clip the pin as close to the PCB as possible and lift the pin away from the PCB
2. ReTest System with the Dead Test
3. If result is the same, resolder the pin and continue to the next Associated IC
4. Continue with these steps until the Dead Test executes properly
5. If the Dead Test operates properly, Replace the IC associated with the clipped pin and retest

### Test de la page RAM zéro

### Test de la page RAM de la pile

### Test de la RAM graphique

### Test de la RAM couleur

### Test de la RAM

### Test du son

