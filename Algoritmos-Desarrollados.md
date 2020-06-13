**LanzarDados():**

Se encarga de obtener dos valores aleatorios entre 1 y 6 y los suma como la cantidad total de movimientos que tendra que realizar el jugador que lanzó los dados.

**movimiento(cantidadMovimientos):**

Esta función llama a LanzarDados para así determinar la cantidad de movimientos y así colocar la ficha en su nueva posición dentro de la lista de tablero.

**turno():**

La función turno se activará cada vez que el jugador presiona el botón de lanzar dados. Esta función a su vez se ecargará de determinar si ya la ronda ha finalizado o no para comenzar un minijuego. En caso de que no haya finalizado la ronda, se llamará a la función de movimiento.

**crearCasillas():**
Este algoritmo es el encargado de crear las casillas del tablero y colocarlas en la lista de tablero, cada casilla tiene un tipo y una función además de un ID para cada instancia.