El nostre grup ha realitzat un videojoc web amb phaser3 sobre un gat anomenat Carnal que ha de recollir herba gatera a diferents escenaris d'una presó en la que es troba. El joc consta de 5 parts:
* L'inici: on al jugador se li presenta el seu objectiu en el joc.
* Primer nivell: a través dels passadissos de la presó.
* Segon nivell: pel sistema de ventilació.
* Tercer nivell: en el pati de la presó.
* La llibertat comprada.

Per fer que totes les parts del joc siguin coherents, tot l'art ha sigut creat per nosaltres i tots els detalls del joc són originals. Primer vam dibuixar tres fons per a cada nivell del joc i després les decoracions com caixes i tuberies, que no només tenen funció decorativa sinó que també tenen col·lisions per fer el nivell de joc més difícil i interessant.

Per a cada nivell del joc hem dibuixat la porta metàl·lica que és interactuable i condueix al nivell següent o anterior. Les indicacions dels controls del joc, com ara Pausa i Interacció, també estan dibuixades a mà.

La part més important de la secció artística del joc són les animacions del personatge i dels enemics. El personatge amb més animacions és Carnal que és el controlat pel jugador i requereix molts de moviments distints. El Carnal té animacions per caminar, saltar, ajupir-se, atacar, atacar mentre es troba ajupit, rebre dany i morir. Totes aquestes animacions també tenen la seva versió reflectida per donar llibertat al jugador per moure's. Els enemics (rates) també tenen una animació en execució que consta només de 2 fotogrames. L'únic personatge sense animació és una gata anomenada Paloma que es manté immòbil, que és el personatge que et presenta l'objectiu del joc, i que en cas de completar-lo amb èxit et prèmia amb la llibertat. Perquè el joc sigui d'un sol estil i coherent per al jugador, tots els fotogrames de les animacions també són originals i fets per nosaltres.

Seguint el tema del joc, vam crear un **logo** que representa una silueta del cap d'un gat amb els ulls grocs brillants. S'ha realitzat fer amb codi svg i es va integrar a la pàgina del menú principal del joc. També té una **animació** que es reprodueix quan un ratolí passa per sobre: les parpelles s'obren i es tanquen creant la il·lusió d'un gat parpellejant. A la mateixa pàgina del menú principal, el fons també és la nostra obra d'art original.

Quant a la implementació d'aquestes animacions, hem creat una màquina d'estats dins dels player controler, amb la que es regulen totes aquestes sota imputs com de les tecles A, S, W, D i altres circumstancies dins del joc com rebre mal o caure d'una plataforma.

![CarnalStateMachine-Pagina-2](https://github.com/Carnal-Joc-en-Grup/carnal/assets/118073369/38f37250-ec8d-4ac5-abd1-372fa4c95a48)

Per construir els distints escenaris ens hem fet ús dels programes Gimp i Tiled, amb els que hem pogut construir els recorreguts dels diferents nivells, afeigin-t'hi les colisions i àrees corresponents a tots els objectes i zones.

Fora de l'àrea jugable del joc, s'han creat un menú principal des d'on es pot carregar una partida guardada, jugar una partida nova i sortir del joc. Aquí es on podem observar el logo animat del joc.

També hem creat una pantalla de pausa, a la que es pot accedir a voluntat mentre's un es troba en partida on es pot guardar la partida actual, abandonar-la o obviament retornar al joc.

També hem programat una pantalla de game over, en cas de perdre totes les vides durant una partida. Des d'aquesta es tornar directament al menú principal.

Per acabar, explicar la forma de guardar del joc. En el moment que des del menú pausa es guarda una partida, aquesta es pot reprendre des del menú principal. Únicament ens guardem una partida, guardant la informació següent: nivell del joc, quantitat de vides, rates mortes i d'herba gatera recolectada fins a l'últim nivell completat. Els nivells incomplets no es recopilen. Es retorna a l'estat en que el jugador ha començat el nivell on ha guardat partida.

Les instruccions per completar el joc són senzilles: utilitzant A i D pet desplaçar-se cap a la dreta o cap a l'esquerra la W per saltar, la S per ajupir-se, la Q per interaccionar amb elements (s'indica ingame amb quins) i la E per atacar tant si un es troba quiet, com caminant, com ajupit; caldrà recolectar a través dels tres escenaris, 15 unitats d'herba gatera, mentres s'esquiven i derroten els enemics, les rates.

Martí Duran Femenies

Natalya Golembyovska
