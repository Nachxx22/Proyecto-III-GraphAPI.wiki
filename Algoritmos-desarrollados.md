# Servidor 📡


### DB 
Crear un hashmap del ID y la persona

### GraphResurce 
Funciones auxiliares del GraphsResources

### GraphsResource

Comunicaciones del servidor y creación de archivos Json. Contienen los métodos:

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
Matricular funciones en un REST API



# Grafos 🔂

### Edge
Crea las uniones entre nodos.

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
