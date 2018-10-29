### Accéder à internet avec la carte C64Net WiFi

#### Prérequis

- Commodore 64
- Carte C64Net WiFi
- Accès Wifi

#### Configuration

- Connecter la carte C64Net Wifi au port `USER`
- Allumer le C64
- Charger la disquette [c64net_apps](http://coffeemud.net:8080/ctcug/firmware/c64net_apps_latest.d64)
- Lancer le programme `CONFIGURE`
- Sélectionner le réseau Wifi et entrer le nom d'utilisateur/mot de passe

#### Communiquer avec la carte via l'emulation modem

La carte C64Net Wifi émule les commandes AT des modems analogiques. Pour cela, plusieurs interfaces:
- via le `BASIC` et cet terminal minimal:

````
10 open5,2,0,chr$(8):poke665,73-(peek(678)*30)
15 print#5,"at&p1e1":print#5,"at&p1e1":printchr$(14);
20 get#5,a$:ifa$<>""thenprinta$;
30 geta$:ifa$<>""thenprint#5,a$;
40 goto20

save"DUMBTERM.BAS"
````

- via le terminal fourni sur la disquette CBMTERM
    - Charger la disquette [c64net_apps](http://coffeemud.net:8080/ctcug/firmware/c64net_apps_latest.d64)
    - Lancer le programme `CBMTERM`
 

#### Ressources:

 - (Wiki officiel)[http://coffeemud.net:8080/ctcug/index.php/C64Net_Wireless_Internet_(WiFi)_Modem]