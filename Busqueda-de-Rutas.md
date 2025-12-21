Para la busqueda de rutas se propone implementar el algoritmo de busqueda A* para obtener caminos de una forma rapida, dado que solo se necesita obtener un camino **valido** cuando se necesitan encontrar rutas - no es necesario encontrar **el** camino mas corto del punto A al punto B. Se puede encontrar mas informacion sobre los algoritmos propuestos aqui [(1)](https://www.redblobgames.com/pathfinding/a-star/introduction.html)

# A*
A terminos resumidos, A* es un algoritmo que se basa en tomar la distancia de taxista entre el punto actual al punto de inicio, y el punto objetivo, para sumarlas y obtener el valor heuristico del "costo" de moverse a cada punto en un grafo (en nuestro caso, una grilla, la cual es un caso especial de grafo) y tomar decisiones en base a este costo.

Notar que este algoritmo normalmente tambien incluye "costos" de movimiento (como por ejemplo, que moverse a traves de la nieve cuesta mas que moverse en el pasto), sin embargo, para nuestro caso de uso, esto no es necesario debido a que todo movimiento cuesta lo mismo (moverse de un modulo a otro siempre  cuesta un solo turno). Una optimizacion para este caso se puede encontrar aqui [(2)](https://www.redblobgames.com/pathfinding/grids/algorithms.html)

<img width="333" height="349" alt="image" src="https://github.com/user-attachments/assets/955a3a7c-5bfd-4873-b99b-4f72973d44c5" />

Sin embargo, a pesar de que este algoritmo es mas rapido, es uno que probablemente tomaria un poco mas de tiempo en implementar dado su complejidad, por lo que se propone primero implementar el algoritmo de Breadth First Search dada su menor complejidad de implementacion.

<img width="696" height="540" alt="image" src="https://github.com/user-attachments/assets/337ef00a-76e9-42c5-a00e-00f58276af46" />


# Breadth First Search
La primera busqueda de Breadth es un algoritmo que se expande de forma uniforme, agregando a una cola cada una de las casillas que explora mirando sus casillas adyacentes si es que no se han explorado ya.

<img width="680" height="348" alt="image" src="https://github.com/user-attachments/assets/7b15db00-dde2-434f-bdb3-810e89f2ac9c" />

Este algoritmo, al ser mas simple pero mas costoso en recursos del sistema que A*, se propone como solucion temporal o primera para tener un prototipo funcional mientras que todavia no se implementa el algoritmo A*.

<img width="693" height="301" alt="image" src="https://github.com/user-attachments/assets/4b75da08-3ec7-4908-bc7c-824bc0eb0cef" />

Para volver desde el punto objetivo hasta el punto de inicio, solo se sigue el camino en reversa desde el punto objetivo:

<img width="675" height="347" alt="image" src="https://github.com/user-attachments/assets/326c24a5-3052-47d7-ab70-3d2d3041c37a" />

<img width="681" height="200" alt="image" src="https://github.com/user-attachments/assets/faa870ce-e86c-40d8-8335-986325d5eee9" />


# Bibliografia
[1] Introduccion al A* - https://www.redblobgames.com/pathfinding/a-star/introduction.html

[2] Optimizaciones de Busqueda de Rutas en una Grilla - https://www.redblobgames.com/pathfinding/grids/algorithms.html