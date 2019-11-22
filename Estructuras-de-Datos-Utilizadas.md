## Graph
`Graph` es un grafo dirigido en el cual las aristas tienen un peso asignado. Contiene los nodos y las aristas.

### Atributos:
* `id`: Número único asignado al grafo como identificación.
* `nodes`: Array de objetos tipo Node que contiene los nodos del grafo.
* `edges`: Array de objetos tipo Edge que contiene las aristas del grafo.
* `nodeCounter`: Número entero, permite asignar un ID único a los nodos.
* `edgeCounter`: Número entero, permite asignar un ID único a las aristas.

### Métodos:
* `addNode`: Agrega un nuevo nodo al grafo.
* `containsNode`: Verifica si el grafo contiene el nodo especificado.
* `containsEdge`: Verifica si el grafo contiene la arista especificada.
* `getNode`: Obtiene el nodo especificado.
* `removeNode`: Remueve el nodo especificado.
* `removeEdge`: Remueve la arista especificada.
* `addEdge`: Agrega una nueva arista al grafo.
* `sortedNodes`: Retorna un array de tipo Node que contiene los nodos del grafo, ordenados de forma ascendente o descendente según su promedio de grado de inputs y outputs.


## Node
`Node` corresponde a los nodos del grafo `Graph`

### Atributos:
* `id`: Número único asignado al nodo como identificación
* `inDegree`: Corresponde al grado de inputs del nodo.
* `outDegree`: Corresponde al grado de outputs del nodo.
* `avgDegree`: Corresponde al promedio de grado de inputs y outputs del nodo.
* `entity`: Número telefónico asignado al nodo

### Métodos:
* `getAvgDegree`: Calcula y retorna `avgDegree`.
* `addIn`: Incrementa el valor de `inDegree`
* `substractIn`: Disminuye el valor de `inDegree`
* `addOut`: Incrementa el valor de `outDegree`
* `substractOut`: Disminuye el valor de `outDegree`


## Edge
`Edge` corresponde a las aristas del grafo `Graph`

### Atributos:
* `id`: Número único asignado a la arista como identificación.
* `startId`: Número que corresponde al `id` del nodo origen.
* `endId`: Número que corresponde al `id` del nodo destino.
* `weight`: Peso asignado a la arista.
* `sEntity`: String que corresponde a `entity` del nodo origen.
* `eEntity`: String que corresponde a `entity` del nodo destino.

### Métodos:
* `addWeight`: Agrega la cantidad indicada al peso actual de la arista.

## Lista
`Lista` es una lista enlazada que almacena nodos `NodoL`.

### Atributos:
* `head`: Corresponde al nodo inicial de la lista.
* `largo`: Corresponde al tamaño de la lista.

### Métodos:
* `add`: Añade un nuevo nodo a la lista.
* `modificarNodo`: Modifica el nodo en el indice indicado con el dato ingresado.
* `verificar`: Verifica si la lista contiene el objeto indicado.
* `getPos`: Retorna la posición en la lista del objeto indicado.
* `buscar`: Retorna el nodo en la posición indicada.
* `reset`: Elimina los contenidos de la lista.
* `eliminar`: Elimina el nodo en la posición indicada.

## NodoL
`NodoL` corresponde a los nodos de la lista enlazada `Lista`.

### Atributos:
* `dato`: Corresponde al dato contenido en el nodo.
* `next`: Referencia hacia el siguiente nodo en la lista.
