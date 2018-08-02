TODO: A traduire !

### Tests des puces RAM 8K

If a RAM Error id Detected the screen will begin flashing in a series of flash codes with a pause
between each series.

Defective RAM ICs are indicated by the Number of Flash Codes in the series and may be interpreted

|Flash|C64 Rev A/B|C64 Rev B-3|C64 Rev E|C128|C128D|Bit de données|
|---|---|---|---|---|---|---|
|1|U12|U9|U11|U45/U53|U39/U41|7|
|2|U24|U9|U11|U44/U52|U39/U41|6|
|3|U11|U9|U11|U43/U51|U39/U41|5|
|4|U23|U9|U11|U42/U50|U39/U41|4|
|5|U10|U10|U10|U41/U49|U38/U40|3|
|6|U22|U10|U10|U40/U48|U38/U40|2|
|7|U9|U10|U10|U39/U47|U38/U40|1|
|8|U21|U10|U10|U38/U46|U38/U40|0|

If more than one RAM IC is defective, the Dead Test will execute the Flash Code Sequence for the first RAM detected.

When this RAM IC is replaced, a Flash Code Sequence for the next RAM IC will be executed. This will continue until all Defective ICs have been replaced.

The Dead Test Diagnostic will execute the Power-Up RAM Test with all Major ICs removed from the PCB with the exception of
the MPU , PLA and VIC Chip, thus allowing all Socketed ICs to be removed eliminating them as the Possible Defective Component.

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

