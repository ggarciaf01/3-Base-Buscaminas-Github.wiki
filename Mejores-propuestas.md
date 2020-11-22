# **Método calculoMinasAdjuntas()**

* Este método recorre todas las casillas que se encuentras alrededor de la casilla que se encuentra en la posición i,j del tablero.

* Al no poder salirnos del tablero para comprobar utilizaremos el lado del tablero como referencia para el inicio y el final de las posiciones.

* Si se encuentra con una mina en una de esas casillas (guarda un entero que vale -1), le suma 1 al contadorDeMinasAlrededor de esa casilla.

* Devuelve el contadorDeMinasAlrededor para poder usarlo luego.