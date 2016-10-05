
## Definición de las clases.
![clases](https://cloud.githubusercontent.com/assets/4543177/19096728/3ef013c8-8a64-11e6-85a6-6d99dfdca2f6.png)
## Donde se colocan las estrategias.
Las estrategias se de cada Jugador y equipo se ubican en la carpeta de estrategias separadas para cada Equipo 

**`/furosimspark/rcssserver3d/rcssagent3d/estrategias/leftFuroBlue`**

Para el Arquero:  `sbarquerol.cpp`  `sbarquerol.h`

Para el Defensa:  `sbdefensal.cpp`  `sbdefensal.h`

Para el Delantero: `sbdelanterol.cpp` `sbdelanterol.h`

**`/furosimspark/rcssserver3d/rcssagent3d/estrategias/rightFuroRed`**

Para el Arquero:  `sbarqueror.cpp``sbarqueror.h`

Para el Defensa:  `sbdefensar.cpp` `sbdefensar.h`

Para el Delantero: `sbdelanteror.cpp` `sbdelanteror.h`




## Donde se obtiene la información de los robos y el ambiente.
de la Clase SoccerPerceptor de la cual se puede obtener la ubicacion de cada objeto Ejemplo:

`  Vector3f b = soccerPerceptor.GetDriveVec(VO_BALL);`

`  Vector3f g2 = soccerPerceptor.GetDriveVec(G2L);`

`  Vector3f myPos = soccerPerceptor.getMyPos();`

## Ejemplo de estrategia.

## Parámetros mas relevantes 
