Bienvenido a la wiki de furosimspark!

Ampliar definicion.

FuroSimspark es una ampliación del codigo original de [SimSpark](http://simspark.sourceforge.net/wiki/index.php/About_SimSpark).

##   **Instalación**


### Instalar dependencias

`sudo apt-get install g++ subversion cmake libfreetype6-dev libode-dev libsdl-dev ruby ruby-dev libdevil-dev libboost-dev libboost-thread-dev libboost-regex-dev libboost-system-dev qt4-defaul`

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

Si tiene inconvenientes puede validar en:
[Manual de instalación Simspark](http://simspark.sourceforge.net/wiki/index.php/Installation_on_Linux)

