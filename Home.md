Bienvenido a la wiki de furosimspark!

![10000201000003250000020bab8b710b](https://cloud.githubusercontent.com/assets/4543177/20611084/b881d5c0-b271-11e6-82f0-00840cc77bc5.png)

FuroSimSpark es un ambiente simulado, que permite la coordinación y sincronía del comportamiento de un conjunto de robots futbolistas antes, durante y después de la competencia. El fútbol de robots es el campo de la robótica colaborativa que permite la experimentación de diversos comportamientos en sistemas multi-agentes (Robots). Estos comportamientos se programan en dichos robots, para que actúen de forma independiente y grupal, aprendan del juego, solucionen problemas y creen estrategias que les permitan encontrar y llevar el balón a la meta rival para hacer goles y evitar que el equipo oponente cumpla este objetivo.

Ampliar definicion.

FuroSimspark es una ampliación del codigo original de [SimSpark](http://simspark.sourceforge.net/wiki/index.php/About_SimSpark).

##   **Instalación**


### Instalar dependencias


`sudo apt-get update`

`sudo apt-get install g++ subversion cmake libfreetype6-dev libode-dev libsdl-dev ruby ruby-dev libdevil-dev libboost-dev libboost-thread-dev libboost-regex-dev libboost-system-dev qt4-default libglu1-mesa-dev freeglut3-dev mesa-common-dev libqt4-opengl-dev`

### Descargar la aplicacion:

`git clone https://github.com/unfabio/furosimspark.git`

### Compilar e instalar Simspark

    `cd furosimspark/spark`
    `mkdir build`
    `cd build`
    `cmake ..`
    `make`
    `sudo make install`
    `sudo ldconfig`

### Compilar e instalar Rcssserver3D
 
     `cd furosimspark/rcssserver3d`
     `mkdir build`
     `cd build`
     `cmake ..`
     `make`
     `sudo make install`
     `sudo ldconfig`

### Iniciar

     `cd furosimspark/rcssserver3d`
     `./start.sh`

Si tiene inconvenientes puede validar en:
[Manual de instalación Simspark](http://simspark.sourceforge.net/wiki/index.php/Installation_on_Linux)

