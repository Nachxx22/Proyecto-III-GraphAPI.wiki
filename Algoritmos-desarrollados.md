# Servidor 📡


### DB 
Crear un hashmap del ID y la persona

### GraphResurce 
Esta clase crea funciones auxiliares del GraphsResources

### GraphsResource

Comunicaciones del servidor y creación de archivos Json. Además, se encarga de la tarea de actualizar, eliminar y agregar datos al grafo. Contienen los métodos:

  - **VerGrafos**: Observación de grafos con su respectivo estatus en el servidor.
  - **AnadirGrafo**: se envía como respuesta de la solicitud de añadirgrafos.
  - **InfoDeGrafo**: devolver la información del grafo,nodos, edges y UUID del grafo.
  - **EliminarInfoGrafo**:  Eliminar el grafo con toda su información.
  - **NuevoNodo**: Creación de un nuevo nodo en el grafo.
  - **EliminarNodos**: eliminación de todos los nodos en el grafo.
  - **VerNodo**: Respuesta a la solicitud de observar datos en el grafo.
  - **Eliminar Nodo**: eliminación de un nodo en el grafo según su ID.
  - **ActualizarNodo**: Actualiza información contenida en el nodo.
  - **VerEdges**: Ver todos los edges del grafo.
  - **EliminarEdges**: Eliminar todos los edges del grafo.
  - **AgregarEdges:** Agrega edges a los grafos.
  - **EliminarEdge**: Eliminar un edge identificado por su ID.
  - **Degree**: Ordenamiento de los nodos por su peso.
  - **dijktra**: Encuentra las rutas más cortas.

### RESTApplication
Esta funcion se encarga de matricular funciones en un REST API

# Grafos 🔂

### Edge
 Esta clase es la encargada de crear las uniones entre nodos. Esto se le es posible porque tiene los atributos origen destino y distancia.

### Graph
Crea un grafo donde se pueden agregar nodos y hace la búsqueda de los edges y los nodos.

### GraphNode
Genera los nodos del grafo y añade edges a los grafos.

### Lista
Lista simplemente enlazada.

### Nodo
Nodos para la lista enlazada.

### Representation

Se crean todo los objetos y llamadas.
