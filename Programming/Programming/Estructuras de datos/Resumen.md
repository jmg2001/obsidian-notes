
## 1.- Array

Accedo directo a los elementos mediante sus indices. Acceder es instantáneo. Insertar en medio es lento. **Se usa cuando lees mas de lo que modificas.** 

```python
carros = ["Subaru", "Toyota", "Honda", "Mazda"]

print(carros[1])

# Agregar al final
carros.append("Tesla")
print(carros)

# Insertar en el medio (costoso)
carros.insert(1,"BMW")
print(carros)
```

## 2.- Linked List

Es una seria de datos en donde todos están conectados en serie y el actual te indica en donde esta el siguiente. Cada elemento se llamada nodo, cada nodo tiene dos valores, el valor mismo y la referencia al siguiente nodo. Si se necesita meter un nodo en medio, solo se cambian dos referencias. Pero la contra es que si necesitas llegar al ultimo valor, tendrás que recorrer toda la lista. Se utiliza cuando insertas y eliminas constantemente pero no necesitas saltar a posiciones especificas. 

``` python
class Nodo:
	def __init__(self, valor):
		self.valor = valor
		self.siguiente = None
	

class ListaEnlazad:
	def __init__(self):
		self.cabeza = None
		
	def agergarAlInicio(self, valor):
		nuevo = Nodo(valor)
		nuevo.siguiente = self.cabeza
		self.cabeza = nuevo
		

lista = ListaEnlazada()
lista.agregarAlInicio(1)
lista.agregarAlInicio(2)
lista.agregarAlInicio(3)
```

## 3.- Stack o Pila

### LIFO

Last In First Out: El ultimo elemento en entrar es el primer elemento en salir. Funciona como el CTRL - Z.

```python
# Podemos utilizar una lista como Pila
pila = []

# Push: Apilamos 3 acciones
pila.append("Primera Accion")
pila.append("Segunda Accion")
pila.append("Tercera Accion")

# Pop: Sacamos la de arriba (la ultima)
accion = pila.pop() # Tercera accion

```

## 4.- Queue

### FIFO

First In First Out: El primer elemento en entrar es el primer elemento en salir. Es como una fila de un banco.

```python
from collections import deque

# Podemos utilizar una lista como Pila
cola = deque()

# Push: Apilamos 3 acciones
cola.append("Ana")
cola.append("Maria")
cola.append("Juan")

# Sacar del principio
siguiente = cola.popleft() # Ana

```

## 5.- Hash Table (dictionary, map, etc...)

Cuando se guardan un valor como una clave, la tabla pasa el clave a una función hash y la convierte en numero para ahi guardar el valor, ahora cuando accedes a esa clave, se obtiene el mismo numero que es la dirección en donde esta guardado el valor.

``` python
# email -> datos del usuario
usuarios = {
	"carlos@email.com" : { "nombre" : "Carlos", "edad" : 22  },
	"ana@email.com" : { "nombre" : "Ana", "edad" : 19  },
}

# Acceso a la clave : O(1)
print(usuarios["carlos@email.com"])

# Agregar nueva entrada : O(1)
usuarios["jose@email.com"] = { "nombre" : "Jose", "edad" : 25 }

```

## 6.- Binary Search Tree

Tambien tenemos nodos los cuales solo tienen 2 nodos hijos, uno a la izquierda (menor) y uno a la derecha (mayor). Es como el sistema de archivos de la computadora.

``` python
class Nodo:
	def __init__(self, valor):
		self.valor == valor
		self.izquierdo = None
		self.derecho = None
	
class Arbol:
	def __init__(self):
		self.raiz = None
		
	def insertar(self, valor):
		self.raiz = self._insertar(self.raiz, valor)
		
	def _insertar(self, nodo, valor):
		if nodo is None:
			return Nodo(valor)
		if valor < nodo.valor:
			nodo.izquierdo = self._insertar(nodo.izquierdo, valor)
		else:
			nodo.derecho = self._insertar(nodo.derecho, valor)
			
arbol = Arbol()
for v in [1,2,3,4,5,6,7,8,9]:
	arbol.insertar(v)
	
```

## 7.- Heap

Se atiende por gravedad, siempre el mas urgente primero, es como el arbol pero tiene prioridades, en donde el de mayor prioridad esta en la raíz siempre. Google Maps y Waze utiliza Heaps para encontrar la ruta mas rápida entre dos puntos.

``` python
import heapq

# Cola de prioridad (min-heap)
heap = []

# Metemos pacientes en desorden
heapq.heappush(heap, (3, "dolor de cabeza"))
heapq.heappush(heap, (1, "infarto"))
heapq.heappush(heap, (2, "fractura"))
heapq.heappush(heap, (5, "resfriado"))

# Sacamos por urgencia: prioridad menor primero
while heap:
	print(heapq.heappop(heap))
```

##  8.- Graph o Grafo

Son muy poderosos, las redes sociales son un ejemplo bueno, tu tienes amigos, esos amigos tienen amigos, todos están conectados. Existen las listas de adyacencias, un diccionario en donde cada clave es un nodo y los valores son listas de los nodos a los que están conectados. Hay grafos dirigidos, en donde las conexiones tiene direcciones, solo hacia un lado y hay grafos no dirigidos, en donde la conexión es en ambas direcciones.

``` python
## BFS - Busqueda en anchura, es una version simplificada
from collections import deque

grafo {
 "Carlos" : ["Ana", "Luis"],
 "Ana" : ["Carlos","Maria","Sofia"],
 "Luis" : ["Carlos",],
 "Maria" : ["Ana"],
 "Sofia" : ["Ana", "Juan"],
 "Pedro" : ["Luis"],
 "Juan" : ["Sofia"],
}

def bfs(grafo, inicio):
	visitados = {inicio}
	cola = deque([inicio])
	
	while cola:
		nodo = cola.popleft()
		print(nodo)
		for vecino in grafo[nodo]:
			if vecino not in visitados:
				visitados.add(vecino)
				cola.append(vecino)
				
bfs(grafo, "Carlos")
```

