* El jugador maneja un grifo que quiere moverse en cualquier dirección a través de toda la pantalla.
  * Se creará la clase grifo, está será la utilizada por el jugador.
  * Se creará una interfaz donde este podrá moverse para arriba, abajo y hacia los lados.
* El jugador quiere escupir fuego para atacar a los dragones.
  * En pantalla se creará y mostrará un proyectil que saldrá del dragón.
  * Se verificará cuando este impacte a los dragones.
* Los enemigos quieren aparecer inicialmente en una oleada desordenada.
  * Se crearán automáticamente los enemigos en una clase crearOleadaDragones.
  * Sus atributos se generarán aleatoriamente en el creador.
  * Los dragones se guardarán en una lista enlazada.
  * En la interfaz, los dragones aparecerán empezando con 10 unidades y aumentando 20% cada oleada.
* Los dragones quieren lanzar fuego hacia la izquierda para derribar al caballero.
  * De los dragones también se crearán y mostrarán proyectiles saliendo de ellos.
  * Se verificará cuando impacte al dragón mientras su vida decrece.
* Los dragones quieren moverse hacia el jugador para matarlo.
  * Los dragones avanzarán hacia la izquierda con cierta velocidad.
  * No se desacomodarán de las oleadas ordenadas.
* El jugador quiere evitar que los dragones lo esquiven para no perder la partida.
  * Se verificará la posición de los dragones con respecto la del grifo, si llega al otro costado de donde salen, el jugador pierde la partida.
  * Se creará un mensaje de finalizado.
* El jugador desea darle click a los dragones para conocer las características de cada uno.
  * Se creará un eventHandler para el click en los dragones.
  * Se creará un espacio al costado derecho de la pantalla donde se podrá ver información del juego.
  * Se mostrarán todos sus atributos en el espacio designado después del click. 
* El juego avanza de nivel para incluir más dragones en cada oleada.
  * Se verificará cuando todos los dragones de la oleada actual sean derribados.
  * Al verificarse, una nueva oleada será creada con la clase creadorOleadaDragones con un 20% más de dragones que la oleada anterior.
* Los dragones desean cambiar de alineación cada vez que un miembro de la oleada es derribado.
  * Al ya haberse verificado cuando se derriba un dragón, se enviará un mensaje que está listo para ordenar.
  * Se creará un método diferente para cada algoritmo de ordenamiento necesario.
  * Se crearán las estructuras de datos de arboles necesarios para ordenar los dragones también.
* El juego quiere reiniciar la alineación por Selection Sort cuando se llega a la última.
  * Al pasar por todos los ordenamientos posibles, se reiniciará el orden de ordenamiento al primero que se utilizó.
* El jugador quiere ver, en tiempo real, un árbol B con los dragones contenidos en la oleada.
  * Se creará la estructura de datos de un árbol b para contener a la oleada actual también.
  * Se ordenará de una manera específica según uno de sus atributos.
  * Se mostrará en todo momento en la interfaz en el espacio designado, a la derecha, con las demás características del juego.
* El servidor quiere generar y ordenar la oleada para recibir y retornarlo como XML.
  * Cuando se envía el mensaje que la oleada está lista para ser reordenada, se creará un archivo XML con esta para ser enviada al servidor.
  * El servidor se encargará de verificar cual ordenamiento es el siguiente.
  * Se ordenará la oleada con los métodos previamente creados y el servidor enviará de vuelta un XML para que se muestre en pantalla el cambio de alineación.
