* Sistema de validacion de palabras
** 13.
*** Crear una funcion que al recibir una palabra busque si pertenece al diccionario y retorne un booleano.
* Sistema de administracion de fichas
** 2.
*** Cuando el cliente solicita al servidor asignar n fichas a un jugador
*** Crear un mensaje que se pueda enviar al cliente mediante el servidor con las fichas asignadas
*** Enviar el mensaje :)
** 6.
*** Crear función que recibe una lista de fichas en el servidor y retornarla aleatorizada a
* Sistema de reconocimiento de palabras
** 3.
***  Hacer función que reconozca todos los grupos de palabras hechos cada vez que se presiona el botón scrabble
** 5. 
*** Agregar la funcionalidad a la función del user story 3 de se puedan reconocer las palabras vertical y horizontalmente
**10.  (? Solo si hay fichas universales
*** Crear clase lista de fichas
*** Crear instancia fichas totales
*** verificar cantidad de fichas totales
*** Enviar indicador de juego finalizado al sistema de puntaje
** 11.
*** Crear clase ficha con sus respectivos atributos y métodos
* Sistema de puntaje
** 8.
*** Hacer una función que reciba una palabra, la descomponga en letras y retorne los puntos de dicha palabra
*** Hacer una función que otorgue n puntos a un jugador
** 9.
*** Agregar funcionalidad a la función del user story 8 para tomar en cuenta la posición del tablero donde se encuentra la palabra y aumentar la cantidad de puntos según la misma.
** 12.
*** Hacer clase jugador tomando en cuenta el puntaje
*** Por solicitud aumentar n el puntaje de un jugador
** 27.  (? Solo si hay fichas personales
*** Agregar atributo cantidad de fichas a la clase jugador (? / o 
* Sistema multijugador
** 14. 
*** Crear los canales de comunicación por sockets
*** Crear función enviar sentido cliente-servidor, servidor-cliente
*** Crear función recibir sentido cliente-servidor, servidor-cliente
*** Implementación de JSON
*** Del lado del cliente, cuando la GUI lo requiera, esperar nuevas conexiones
*** Del lado del cliente, cuando la GUI lo requiera, dar notificación de inicio al server
*** El server da notificación de inicio a cada cliente e inicia el juego
** 15. 
*** Cuando la GUI lo requiera conectar a un cliente con un juego en espera de iniciar 
** 17.
*** Servidor genera un codigo cada vez que se inicia una partida
*** Solicitar el codigo respectivo cada vez que se requiera ingresar a una sala
*** Servidor valida solicitudes de ingreso a partida 
** 4.
*** Establecer un maximo de personas para jugar = 4
*** Establecer un mínimo de personas para jugar = 2
* Sistema de comunicación
** 22. 
*** Eliminada
** 24.
*** Implementar función de enviar SMSs desde la app
** 25. 
*** Esperar el SMS de vuelta
*** Analizar respuesta
* GUI
** 1. 
*** Crear clase matriz gráfica de 15x15
*** Embellecer la matriz gráfica
*** Mostrar espacios especiales
*** Mostrar puntajes actuales
*** Mostrar cantidad de fichas restantes
** 7.
*** Crear clase ficha gráfica
*** Diseñar e implementar estilo de la ficha
*** Implementar el poder arrastras fichas y dejarlas en un sitio
** 16.
*** Diseñar la sala de espera
*** Mostrar los nombres de cada jugador en la sala al unirse
*** Implementar botón para iniciar el juego
** 18.
***  Mostrar notificación de sala llena
*** Retornar a menú
** 20.
*** Crear botón de Scrabble! para indicar finalización de turno
*** Llamar un metodo que pase los datos necesarios al server
** 21.
*** Mostrar notificación de intento fallido con la opción de consultar al experto o reintentar
*** Ejecutar la acción solicitada por el usuario
** 26
*** Actualizar la matriz gráfica cada solicitud del servidor
** 29.
*** Diseñar menu
*** Implementar botones de crear sala e ingresar a sala creada
* Base de datos
** 19.
*** Crear el properties file necesario
*** Implementar funciones que lean el properties file
** 23.
*** Crear base de datos
*** Crear diccionario estándar en .txt
*** Implementar función de búsqueda  
*** Implementar función de añadir palabras al diccionario

