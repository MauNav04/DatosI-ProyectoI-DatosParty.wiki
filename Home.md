**Breve descripción:**

Se busca crear un juego del estilo multijugador familiar, el cual contará con un mínimo de dos jugadores y un máximo de 4. El juego constará de un tablero, y dados para que al lanzarlos cada jugador pueda moverse a traves del tablero, el cual estará dividido en caminos o en zonas que se caracterizan por el uso de distintas estructuras de datos las cuales cambiarán la manera en la que se moverán los jugadores y estas a su vez se dividen en casillas de distintos colores y funciones.

Seguidamente se especificará la función de las casillas y caminos:

**Casillas**

El tablero va a contar con 5 tipos de casillas:

● Verdes: Le dan monedas al jugador

● Rojas: Le quitan monedas al jugador

● Azules: Son casillas Neutrales

● Amarillas: Son casillas que activan eventos. Aparecen con menos frecuencia.

**Caminos**

● Fase A: Usa una Lista Simple, es una simple desviación con otras casillas.

● Fase B: Usa una Lista simple, es igual que el primero pero con la diferencia de que van a tener
solo casillas de eventos.

● Fase C: Este Camino usa una Lista Doble Enlazada, por lo tanto se puede recorrer en ambos
sentidos.

● Fase D: Este Camino usa una Lista Circular Doblemente Enlazada. La única manera de llegar a
este camino es teletransportandose, este camino va a tener la cualidad de que va a estar lleno
de Eventos. Al ser doblemente enlazada, la trayectoria de este camino va a ser doble.

El Objetivo central del juego será el de recolectar monedas para poder comprar estrellas y luego de una cantidad determinada de rondas el jugador con mayor cantidad de estrellas y monedas será el ganador.
Una ronda finalizará una vez que todos los jugadores hayan lanzado los dados, luego de la primera ronda aparecerá de manera aleatoria una estrella en alguna de las casillas del mapa y los jugadores tendrán que ir obteniendo monedas con la ayuda de algunas casillas o eventos y además ganando los minijuegos que irán apareciendo conforme todos vayan avanzando.

