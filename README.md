# Grafos

[![C++17](https://img.shields.io/badge/C%2B%2B-17-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)](https://isocpp.org/)
[![GCC](https://img.shields.io/badge/GCC-g%2B%2B-A42E2B?style=for-the-badge&logo=gnu&logoColor=white)](https://gcc.gnu.org/)
![Templates](https://img.shields.io/badge/Plantillas-Grafo%3CT%3E-6A1B9A?style=for-the-badge)
![Grafo](https://img.shields.io/badge/Grafo-Dirigido%20%7C%20No%20dirigido-37474F?style=for-the-badge)
![Estado](https://img.shields.io/badge/Estado-Finalizado-brightgreen?style=for-the-badge)

![Recorridos](https://img.shields.io/badge/Recorridos-BFS%20%7C%20DFS%20%7C%20Niveles-0277BD?style=for-the-badge)
![Caminos mínimos](https://img.shields.io/badge/Caminos%20m%C3%ADnimos-Dijkstra%20%7C%20Floyd--Warshall-EF6C00?style=for-the-badge)
![Expansión mínima](https://img.shields.io/badge/Expansi%C3%B3n%20m%C3%ADnima-Prim%20%7C%20Kruskal-2E7D32?style=for-the-badge)
![Caminos](https://img.shields.io/badge/Caminos-Euler%20%7C%20Hamilton-AD1457?style=for-the-badge)

Este proyecto implementa una estructura de grafo genérico en C++ con algoritmos de recorrido determinados en el grafo.

## Estructura del proyecto

- `includes/Grafo.h`: declaracion de la clase `Grafo` y sus métodos.
- `includes/Nodo.h`: declaracion de la clase `Nodo` y la estructura `Arista`.
- `src/Grafo.hxx`: implementacion de los algoritmos del grafo.
- `src/Nodo.hxx`: implementacion de la clase `Nodo`.

## Algoritmos soportados
### Recorridos

- `recorridoBFS(T inicio)`: busca en anchura desde el nodo de inicio.
- `recorridoDFS(T inicio)`: busca en profundidad desde el nodo de inicio.
- `recorridoPorNiveles(T inicio)`: recorre por niveles (nivel 0, nivel 1, etc.).
- `recorridoPlano()`: imprime todos los nodos guardados en el grafo sin un orden determinado .

### Consultas y propiedades
- `buscarNodo(T valor)`: devuelve el nodo que contiene el valor dado.
- `existeNodo(T valor)`: verifica si existe un nodo con ese valor.
- `existeArista(T origen, T destino)`: verifica si existe una arista entre dos nodos.
- `pesoArista(T origen, T destino)`: retorna el peso de la arista entre origen y destino.
- `gradoSalida(T valor)`: grado de salida de un nodo.
- `gradoEntrada(T valor)`: grado de entrada de un nodo.
- `gradoTotal(T valor)`: grado total del nodo.
- `nivelDeNodo(T inicio, T objetivo)`: calcula la distancia en niveles entre dos nodos.

### Caminos y algoritmos de optimizacion
- `dikjstra(T origen, T destino)`: implementa Dijkstra para encontrar el camino de menor peso entre dos nodos.
- `floydWarshall()`: ejecuta el algoritmo de Floyd-Warshall para distancias entre todos los pares de nodos.
- `prim(T inicio)`: construye un árbol de expansión mínima usando Prim.
- `kruskal()`: construye un árbol de expansión mínima con Kruskal.
- `euler(T inicio)`: busca un camino euleriano a partir de un nodo inicial.
- `hamilton(T inicio)`: busca un camino Hamiltoniano usando un recorrido iterativo con pila.

## Cómo usar
1. Incluye `includes/Grafo.h` en tu programa.
2. Crea un grafo: `Grafo<int> g(false);` o `Grafo<string> g(true);`.
3. Agrega nodos y aristas:
   ```cpp
   g.agregarNodo(1);
   g.agregarNodo(2);
   g.agregarArista(1, 2, 5);
   ```
4. Ejecuta los recorridos:
   ```cpp
   g.recorridoBFS(1);
   g.recorridoDFS(1);
   g.recorridoPorNiveles(1);
   g.recorridoPlano();
   ```
5. Ejecuta algoritmos especiales:
   ```cpp
   g.prim(1);
   g.kruskal();
   g.dikjstra(1, 2);
   g.floydWarshall();
   g.euler(1);
   g.hamilton(1);
   ```

## Compilacion

Compila con C++17 desde la raíz del proyecto:

```bash
g++ -std=c++17 main.cpp -o main
./main
```

Asegúrate de que tu archivo principal incluya `includes/Grafo.h`.

## Notas

- El código usa plantillas para permitir distintos tipos de datos en los nodos.
- El grafo puede ser dirigido o no dirigido según el valor pasado al constructor.
- Las implementaciones de `kruskal()` y `hamilton()` usan estrategias iterativas.
