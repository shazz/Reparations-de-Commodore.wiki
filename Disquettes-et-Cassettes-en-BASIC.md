### Disquettes

Le Commodore 64 n'a pas de mécanisme type autoboot.

#### Disquette avec un seul programme

Dans la plupart des cas, la commande `LOAD “*”,8,1` suffit. Sinon essayer `LOAD “0:*”,8,1`

#### Disquette avec plusieurs programmes

 - Pour lister le contenu: `LOAD “$”,8` puis `LIST`
 - Pour charger un programme `LOAD “filename”,8` puis RUN. Si ca ne fonctionne pas: `LOAD “filename”,8,1`
 - Parfois `RUN` ne fonctionne pas, essayer `SYS 49152`

### Cassettes

To load a tape, simply insert the tape, rewind it, then type `LOAD` and hit return, or hit the shift-Run/Stop key combination.

If a tape has more than one game on it, rewind it, type `LOAD “7”,1` and hit return. As the computer finds files, it will print the names. To load a specific title, type `LOAD “filename”,1` and hit return, then type `RUN`.

Source: [Commandes usuelles](https://dfarq.homeip.net/commodore-64-commands/)