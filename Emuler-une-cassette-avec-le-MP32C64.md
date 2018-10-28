### Fini le lecteur de cassette, vive le MP32C64

#### Pre-requis

- Commodore 64 ou 64C
- Un téléphone, un pc ou lecteur MP3 (testé avec un iPhone 6S)
- Un lecteur audio supportant MP3 et WAV (testé Videolan VLC)
- des conversions de jeux TAP en MP3 ou WAV (testé avec H.E.R.O., E.T, Commando/Novalogic)
- MP32C64
- un cable stereo male-male avec jack 3"5 

### Photos

![MP3C64](https://raw.githubusercontent.com/shazz/Reparations-de-Commodore/master/docs/MP32C64-0.jpg)
![MP3C64](https://raw.githubusercontent.com/shazz/Reparations-de-Commodore/master/docs/MP32C64-1.jpg)
![MP3C64](https://raw.githubusercontent.com/shazz/Reparations-de-Commodore/master/docs/MP32C64-2.jpg)

#### Configuration

- Mettre l'interrupteur MP32C64 en position basse (lecture auto).
- Mettre le jumper en position "Normal".
- Connecter le MP32C64 et le telephone/PC/lecteur avec le cable male-male.
- Télécharger quelques MP3 de tests sur le lecteur audio.
- Positionner le volume aux 3/4.
- Désactiver tous filtres, equalizers,...

#### Test

1. Sur le C64 taper `LOAD` (ou faire `SHIFT+RUN/STOP`).
2. Le message `PRESS PLAY ON TAPE` ne doit pas apparaître (si l'interrupteur est en positon basse, sinon, appuyer dessus) mais directement l’écran bleu de recherche de porteuse.
3. Lancer la lecture du MP3 sur le lecteur audio.
3. Au bout de 10s le message `FOUND` suivi du titre doit apparaître.
   - Si aucun titre n'est trouvé, réessayer en augmentant/diminuant le volume.
   - Si le titre a certains caractères corrompus, réessayer en augmentant/diminuant le volume.
   - Si le titre est illisible ou le message `MEMORY ERROR` apparaît, modifier le jumper en position INVERSÉ et réessayer.
4. Une fois le (bon) titre trouvé, appuyer rapidement sur la touche `C=` (Commodore).
5. Le logiciel doit maintenant se charger.
