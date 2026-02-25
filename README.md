# poligono
poligono
---

# Importación de librerías

```python
import bpy
import math
```

### ¿Qué hace?

* `bpy` → Permite manipular Blender con Python.
* `math` → Se usa para funciones matemáticas como seno, coseno y π.

---

# Definición de la función

```python
def crear_poligono_2d(nombre, lados, radio):
```

### ¿Qué hace?

Define una función que creará un polígono regular en 2D.

Parámetros:

* `nombre` → nombre del objeto.
* `lados` → número de lados del polígono.
* `radio` → tamaño del polígono (distancia del centro a cada vértice).

---

# Crear malla y objeto

```python
malla = bpy.data.meshes.new(nombre)
objeto = bpy.data.objects.new(nombre, malla)

bpy.context.collection.objects.link(objeto)
```

### ¿Qué hace?

1. Crea una nueva malla vacía.
2. Crea un objeto usando esa malla.
3. Agrega el objeto a la escena actual para que sea visible.

---

# Crear listas de vértices y aristas

```python
vertices = []
aristas = []
```

### ¿Qué hace?

* `vertices` almacenará las coordenadas de los puntos.
* `aristas` almacenará las conexiones entre puntos (líneas del polígono).

---

# Calcular los vértices

```python
for i in range(lados):
    angulo = 2 * math.pi * i / lados 
    x = radio * math.cos(angulo)
    y = radio * math.sin(angulo)
    vertices.append((x, y, 0))
```

### ¿Qué hace?

1. Recorre desde 0 hasta el número de lados.
2. Calcula el ángulo correspondiente a cada vértice.
3. Usa:

   * `cos` → calcula la coordenada X.
   * `sin` → calcula la coordenada Y.
4. Guarda cada punto en la lista.

Esto coloca los puntos uniformemente alrededor de un círculo → formando un polígono regular.

---

# Crear las aristas (conectar puntos)

```python
for i in range(lados):
    aristas.append((i, (i + 1) % lados))
```

### ¿Qué hace?

* Conecta cada vértice con el siguiente.
* El operador `% lados` permite que el último vértice se conecte con el primero.
* Esto cierra el polígono.

---

# Construcción de la malla

```python
malla.from_pydata(vertices, aristas, [])
malla.update()
```

### ¿Qué hace?

* `from_pydata` crea la geometría usando:

  * Lista de vértices
  * Lista de aristas
  * Lista de caras (vacía, por eso es 2D sin relleno)
* `update()` actualiza la malla en Blender.

---

# Limpiar la escena

```python
bpy.ops.object.select_all(action='SELECT') 
bpy.ops.object.delete()
```

### ¿Qué hace?

* Selecciona todos los objetos existentes.
* Los elimina.
* Deja la escena limpia antes de crear el nuevo objeto.


---

# Llamar la función

```python
crear_poligono_2d("Poligono2D", lados=6, radio=5)
```

### ¿Qué hace?

Crea:

* Un polígono llamado `"Poligono2D"`
* Con 6 lados (hexágono)
* Con radio 5
