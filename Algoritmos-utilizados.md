Durante el desarollo de la solución del problema, se implementaron diferentes algorimos, a continuación se describen los más importantes:

### Generacion de las fases:


### Generación del tablero:


### Representación gráfica del tablero:
![drawTable()](https://user-images.githubusercontent.com/49073376/84532789-1418b900-aca4-11ea-850e-443622df828e.png)
Para la representación gráfica del tablero se decidió realizar un bosquejo inicial en Excel, en un principio solo se utilizó como una ayuda para comprender el funcionamiento del juego, sin embargo luego pasó a representar una referencia del tablero generado dentro del juego, esto debido a que se decidió implementar la variable excelId en la clase Box a partir de los numeros que poseían las casillas en el documento de Excel.
A partir de la creación de este excelId se indexaron las casillas a la hora de dibujarlas en la ventana de juego según el orden dictado por el documento de Excel. 
Luego de esto fue un simple pero minucioso trabajo de calculos de los ejes X y Y del canvas de la ventana para lograr la correcta representación gráfica del tablero (código en la imagen anterior).

### Busqueda de posibles caminos en el tablero:


### Metodología de minijuegos:


