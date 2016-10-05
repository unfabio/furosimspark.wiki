
## Definición de las clases.
![clases](https://cloud.githubusercontent.com/assets/4543177/19096728/3ef013c8-8a64-11e6-85a6-6d99dfdca2f6.png)
## Donde se colocan las estrategias.
Las estrategias se de cada Jugador y equipo se ubican en la [carpeta de estrategias](../tree/master/rcssserver3d/rcssagent3d/estrategias) separadas para cada Equipo 


**`/furosimspark/rcssserver3d/rcssagent3d/estrategias/leftFuroBlue`**

Ejempo el Arquero:  `sbarquerol.cpp`  `sbarquerol.h`

Ejempo el Defensa:  `sbdefensal.cpp`  `sbdefensal.h`

Ejempo el Delantero: `sbdelanterol.cpp` `sbdelanterol.h`

**`/furosimspark/rcssserver3d/rcssagent3d/estrategias/rightFuroRed`**

Ejempo el Arquero:  `sbarqueror.cpp``sbarqueror.h`

Ejempo el Defensa:  `sbdefensar.cpp` `sbdefensar.h`

Ejempo el Delantero: `sbdelanteror.cpp` `sbdelanteror.h`




## Donde se obtiene la información de los robos y el ambiente.
La informacíon de los robots y del ambiente se pueden obtener de la Clase SoccerPerceptor de la cual se puede obtener la ubicacion de cada objeto Ejemplo:

Obtiene la ubicacón de la Bola

`  Vector3f b = soccerPerceptor.GetDriveVec(VO_BALL);`

Obtiene la Ubicacion del palo derecho de la arco rival

`  Vector3f g2 = soccerPerceptor.GetDriveVec(G2R);`

Obtiene mi Ubicacion en la cancha

`  Vector3f myPos = soccerPerceptor.getMyPos();`

Obtiene el estado actual del Juego Ejemplo  "BeforeKickOff",  "KickOff_Left",  "PlayOn", "KickIn_Right".
el listado completo esta [aqui](../tree/master/rcssserver3d/plugin/soccer/soccertypes.h)

`string estado = soccerPerceptor.getEstado();`

Obtiene el equipo al cual pertenece "left", "right".

`string team = soccerPerceptor.getTeam();`


## Ejemplo de estrategia.
Este puede ser un Ejemplo para que el delantero Siga el balón:

    #include "sbdelanterol.h"

    using namespace salt;

    string SBDelanteroL::Accion()

    {

        Vector3f b = soccerPerceptor.GetDriveVec(VO_BALL);

        return Ir(b);

    }

Se puede ver mas completo en el archivo [sbdelanterol.cpp](../tree/master/rcssserver3d/rcssagent3d/estrategias/leftFuroBlue/sbdelanterol.cpp)




## Parámetros mas relevantes 
