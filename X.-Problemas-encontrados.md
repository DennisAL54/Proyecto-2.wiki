A continuación se presentan los problemas que fueron encontrados durante el desarrollo del proyecto.

* La herramienta que se debía utilizar para el proyecto era Tomcat, la cual funciona para crear servidores Web, y que nunca había sido utilizada. Para solucionar dicho problema, se debió investigar a fondo la implementación de este.

* El manejo de archivos XML para la comunicación fue difícil ya que no se había trabajado previamente con este tipo de archivos y se tuvo que investigar a fondo para generarlos, enviarlos y leerlos al servidor para el correcto funcionamiento del juego.

* La implementación de la interfaz y conectarla con el servidor fue uno de los mayores problemas, ya que fue difícil que se mostraran tanto los dragones como su ordenamiento a la hora de eliminar a alguno de estos.

* Adaptar algoritmos de ordenamiento originalmente diseñados para el manejo de Arrays fue un problema, ya que para adaptar los métodos de ordenamiento a listas enlazadas se debía considerar que los dragones en si no fueran alterados.

* El método de ordenamiento QuickSort fue especialmente difícil de implementar, debido a que, si bien es bastante eficiente, su implementación es mas compleja que los otros métodos utilizados.

* No fue posible implementar un método para darle click a un dragón y ver en una esquina sus características, debido a que, no se consiguió la forma de comunicar donde se daba el click con la imagen deseada. En una esquina se muestra las características del Dragon que está a la cabeza. 