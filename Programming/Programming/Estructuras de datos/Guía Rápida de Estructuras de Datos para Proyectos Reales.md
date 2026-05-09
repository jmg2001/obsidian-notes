
---

# 1.- Array - Lista

## Idea Mental

Una fila de cajones consecutivos en memoria.

```
carros = ["Subaru", "Toyota", "Honda"]
```

---
## Características

| Operación         | Complejidad     |
| ----------------- | --------------- |
| Acceso por índice | O(1)            |
| Insertar al final | O(1) amortizado |
| Insertar en medio | O(n)            |
| Buscar            | O(n)            |

---
## Cuándo usarlo

✅ Cuando necesitas acceder rápido por índice.

✅ Cuando lees MUCHAS veces y modificas poco.

✅ Cuando el orden importa.

---

## Casos reales

### Señales industriales

```
temperaturas[500]
```

Leer una muestra específica instantáneamente.

---
### Imágenes

Cada pixel se almacena en arrays.

```
imagen[y][x]
```

---
### Buffers de adquisición

Muy común en:

- PLCs
- SCADA
- cámaras industriales
- adquisición DAQ

---
### Series de tiempo

```
presiones[1200]
```

---

## Cuándo NO usarlo

❌ Si insertas/elimininas constantemente en medio.

❌ Si el tamaño cambia muchísimo.

---

## Ejemplo mental rápido

> “Quiero acceder rápido por posición.”


---

# 2.- Linked List - Lista Enlazada

## Idea Mental

Una cadena de nodos conectados.

```
[10] -> [20] -> [30]
```

Cada nodo sabe quién sigue.

---
## Características

|Operación|Complejidad|
|---|---|
|Acceso aleatorio|O(n)|
|Insertar inicio|O(1)|
|Insertar medio|O(1)|
|Buscar|O(n)|

---
## Cuándo usarlo

✅ Cuando insertas y eliminas MUCHÍSIMO.

✅ Cuando el tamaño cambia constantemente.

---
## Casos reales

### Sistemas embebidos

Administración de memoria dinámica.

---
### Playlists

Agregar/quitar canciones rápido.

---
### Historial de navegación

Moverte adelante/atrás.

---
### Sistemas de tareas

Schedulers internos.

---
## Cuándo NO usarlo

❌ Cuando necesitas acceso rápido por índice.

❌ Cuando haces muchas búsquedas.

---
## Ejemplo mental rápido

> “Necesito insertar/eliminar rápido.”

---

# 3.- Stack / Pila

## LIFO

Last In First Out.

```
Platos apilados.
```

---

## Características

|Operación|Complejidad|
|---|---|
|Push|O(1)|
|Pop|O(1)|
|Peek|O(1)|

---

## Casos reales

### CTRL + Z

Undo/Redo.

---

### Call Stack

Cada función entra en la pila.

```
main() └── procesar()      └── guardar()
```

---

### Parsing

Compiladores.

---

### Navegación DFS

Depth First Search.

---

### Expresiones matemáticas

Paréntesis balanceados.

---

## Cuándo usarlo

✅ Cuando el último en entrar debe salir primero.

---

## Cuándo NO usarlo

❌ Si necesitas acceso aleatorio.

---

## Ejemplo mental rápido

> “Lo último agregado es lo primero que necesito.”

---
# 4.- Queue / Cola

## FIFO

First In First Out.

---

## Idea Mental

Fila del banco.

---

## Características

|Operación|Complejidad|
|---|---|
|Enqueue|O(1)|
|Dequeue|O(1)|

---

## Casos reales

### Procesamiento industrial

Lecturas pendientes.

---

### Comunicación serial

Buffer RX/TX.

---

### Impresoras

Trabajos pendientes.

---

### Servidores

Requests HTTP.

---

### Sistemas de eventos

Eventos UI.

---

## Cuándo usarlo

✅ Cuando el orden de llegada importa.

---

## Cuándo NO usarlo

❌ Si las prioridades importan.

---

## Ejemplo mental rápido

> “El primero en llegar debe ser atendido primero.”

---

---

# 5.- Hash Table / Dictionary / Map

## Idea Mental

Una libreta telefónica ultra rápida.

```
usuarios["carlos@email.com"]
```

---

## Características

|Operación|Complejidad|
|---|---|
|Insertar|O(1)|
|Buscar|O(1)|
|Eliminar|O(1)|

---

## Casos reales

### Cache

```
cache[id]
```

---

### Configuración

```
settings["ip"]
```

---

### APIs JSON

```
{  "name": "Carlos"}
```

---

### Bases NoSQL

MongoDB internamente usa conceptos similares.

---

### Sistemas IoT

Mapeo rápido de tags.

```
tags["PT-101"]
```

---

## Cuándo usarlo

✅ Cuando buscas por clave.

✅ Cuando la velocidad importa.

---

## Cuándo NO usarlo

❌ Cuando necesitas orden natural.

❌ Cuando haces búsquedas por rango.

---

## Ejemplo mental rápido

> “Quiero encontrar algo instantáneamente.”

---

---

# 6.- Binary Search Tree (BST)

## Idea Mental

Todo menor va izquierda.  
Todo mayor va derecha.

---

## Características

|Operación|Complejidad promedio|
|---|---|
|Buscar|O(log n)|
|Insertar|O(log n)|
|Eliminar|O(log n)|

---

## Casos reales

### Sistemas de archivos

Carpetas/subcarpetas.

---

### Bases de datos

Índices.

---

### Datos ordenados

Mantener datos siempre ordenados.

---

### Rangos

Buscar valores entre límites.

---

## Cuándo usarlo

✅ Cuando necesitas:

- ordenar
- buscar
- insertar

al mismo tiempo.

---

## Cuándo NO usarlo

❌ Si solo necesitas acceso directo.

---

## Problema importante

Un BST mal balanceado puede convertirse en:

```
1 -> 2 -> 3 -> 4
```

y perder eficiencia.

Por eso existen:

- AVL
- Red-Black Trees

---

## Ejemplo mental rápido

> “Necesito datos ordenados y búsquedas rápidas.”

---

---

# 7.- Heap / Priority Queue

## Idea Mental

Siempre sale primero el más importante.

---

## Características

|Operación|Complejidad|
|---|---|
|Insertar|O(log n)|
|Obtener máximo/mínimo|O(1)|
|Extraer prioridad|O(log n)|

---

## Casos reales

### Sistemas operativos

Scheduler de procesos.

---

### Hospitales

Urgencias.

---

### Waze / Google Maps

Dijkstra y A*.

---

### Trading

Órdenes prioritarias.

---

### PLCs críticos

Alarmas prioritarias.

---

## Cuándo usarlo

✅ Cuando necesitas prioridades dinámicas.

---

## Cuándo NO usarlo

❌ Si necesitas orden completo.

---

## Ejemplo mental rápido

> “No importa quién llegó primero, importa quién es más urgente.”

---

---

# 8.- Graph / Grafo

## Idea Mental

Todo está conectado con todo.

---
## Características

Extremadamente flexible.

---
## Casos reales

### Redes sociales

```
Persona -> amigos
```

---
### GPS

```
Ciudad -> carreteras
```

---
### Redes industriales

```
PLC -> Switch -> SCADA
```

---
### Dependencias de software

```
Proyecto -> librerías
```

---
### IA y Machine Learning

Redes neuronales.

---
### Automatización

Secuencias de estados.

---
## Algoritmos importantes

|Algoritmo|Uso|
|---|---|
|BFS|Caminos cortos|
|DFS|Exploración|
|Dijkstra|Ruta mínima|
|A*|Navegación|
|Topological Sort|Dependencias|

---
## Cuándo usarlo

✅ Cuando existen relaciones complejas.

---
## Cuándo NO usarlo

❌ Para datos simples lineales.

---
## Ejemplo mental rápido

> “Todo está conectado.”

---


# Tabla Mental Súper Rápida

|Estructura|Úsala cuando...|
|---|---|
|Array|Necesitas acceso rápido por índice|
|Linked List|Insertas/elimininas constantemente|
|Stack|Necesitas undo/retroceso|
|Queue|Importa el orden de llegada|
|Hash Table|Necesitas búsquedas instantáneas|
|BST|Necesitas datos ordenados|
|Heap|Existen prioridades|
|Graph|Hay relaciones complejas|

---
# Relación con Sistemas Reales

|Sistema|Estructura principal|
|---|---|
|SCADA|Arrays + Queues + Hash Maps|
|Base de datos|B-Trees|
|Navegador|Stack|
|Scheduler SO|Heap|
|GPS|Graph|
|Compilador|Stack + Trees|
|Redes sociales|Graph|
|Cámaras industriales|Arrays|
|MQTT Broker|Queues|
|Cache Redis|Hash Tables|

---
# Regla práctica de ingeniería

## Pregúntate siempre:

### 1. ¿Cómo voy a acceder a los datos?

- Índice → Array
- Clave → Hash
- Prioridad → Heap
---
### 2. ¿Qué operación ocurre más?

- Leer → Array
- Insertar/eliminar → Linked List
- Buscar → Hash/BST
---
### 3. ¿Importa el orden?

- Sí → Queue/BST
- No → Hash
---
### 4. ¿Hay relaciones?

- Sí → Graph

---
# Consejo importante

La mayoría de sistemas reales NO usan una sola estructura.

Usan combinaciones.

Ejemplo:

```
SCADA:
  - Queue para eventos
  - HashMap para tags
  - Arrays para históricos
  - Heap para alarmas
```

Eso es lo verdaderamente importante en proyectos reales.