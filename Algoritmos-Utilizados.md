## Algoritmo de Dijkstra  
_Dijkstra_ es un algoritmo que encuentra el camino más corto de un nodo hacia cualquier otro nodo.

En esta aplicación, el algoritmo es implementado en la clase `Dijkstra` mediante el uso de `HashMap`,`HashSet` y `Lista`, siguiendo el siguiente procedimiento:

1. Se instancia la clase `Dijkstra`, tomando como parámetro el grafo sobre el que se estará trabajando.
2. Se llama el método `execute`, pasando como parámetro el nodo inicial.
3. Utilizando el método `getPath`, tomando como parámetro el nodo objetivo, se obtiene un objeto `Path`, que contiene un array de objetos Node[] y un numero entero, que corresponden al camino más corto entre los nodos indicados y el peso total de dicho camino, respectivamente.


***


### `execute`:  
Este método recibe como parámetro el id del nodo inicial, a continuación crea varias instancias de `HashSet` y `HashMap`:  
* `settledNodes`: `HashSet`, almacena los nodos a los que ya se ha encontrado el camino más corto.  
* `unsettledNodes`: `HashSet`, almacena los nodos cuyo camino no se ha determinado.  
* `distance`: `HashMap`, almacena a los nodos como llave, y la distancia del camino para llegar a ellos como valor.  
* `predecessors`: `HashMap`, almacena al nodo destino como llave, y al nodo origen como valor.  

Este método calcula los caminos más cortos mediante el siguiente procedimiento:  
1. Se agrega el nodo inicial a `distance` con un valor de 0 y a `unsettledNodes`.
```java
distance.put(source, 0);
unsettledNodes.add(source);
```
2. Mediante un bucle `while`, que se ejecuta mientras el tamaño de `unsettledNodes` sea mayor a 0, se realizan los pasos: 3,4 y 5.  
```java
while(unsettledNodes.size() > 0){
            Node node = getMinimum(unsettledNodes);  // Paso 3
            settledNodes.add(node);                  // Paso 4
            unsettledNodes.remove(node);             // Paso 4
            findMinimalDistance(node);               // Paso 5
        }
```
3. Se escoge el nodo con hacia con la menor distancia en `unsettledNodes`.  
4. Se añade el nodo del paso 3 a `settledNodes` y se elimina dicho nodo de `unsettledNodes`.  
5. Utilizando el nodo como referencia, se obtienen agregan los nodos hacia los que hay camino a `distance` con su valor respectivo, a `predecessors` utilizando como llave el nodo de referencia, y a `unsettledNodes`.


### `getPath`:
Este método recibe como parámetro el id del nodo objetivo, a continuación crea una instancia de `Lista`:  
* `path`: `Lista`, almacena los nodos que van conformando el camino del nodo objetivo al nodo inicial.

Este método obtiene el camino más corto y lo retorna en un objeto `Path` que incluye el peso total del camino mediante el siguiente procedimiento:  
1. Verifica si el nodo objetivo tiene algún valor asignado en `predecessors`, de no tenerlo, significa que no existe ningún camino y retorna `null`.  
```java
if (predecessors.get(step) == null){
            return null;
        }
```
2. Dentro de un bucle `while`, mientras la el valor del nodo actual sea diferente de `null` en `predecessors`, agrega el nodo a `path` y obtiene el siguiente predecesor.  
```java
while(predecessors.get(step) != null){
            step = predecessors.get(step);
            path.add(step);
        }
```
3. Una vez terminado el paso 2, se transforma `path` en un array de objetos tipo Node[].  
4. Se invierte el array creado en el paso 3, de forma que el nodo en la primera posición del array sea el nodo inicial, y el nodo en la última posición sea el nodo final.  
5. Se calcula el peso total del camino sumando el peso de las aristas entre cada nodo.  
6. Finalmente, se crea un objeto `Path` que contiene el array de objetos tipo Node[] que corresponde al camino más corto entre el nodo inicial y el nodo objetivo, así como el peso total de dicho camino.  

