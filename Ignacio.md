* 8/11/2019

Se realizo algunas prácticas de Sigma JS para entender como funciona y como tiene que entrar los Nodos y edges para que se grafiquen y funcionen correctamente
* 9/11/2019

Realice una investigación sobre el estilo de arquitectura REST y también sobre API, viendo ejemplos de códigos API que utilizan aplicaciones de grandes empresas, como Facebook entre otras.
* 13/11/2019

 Se incio las rutas para el API y todas su funciones
Hubo un error al utilizar las Urls de los APIS ya que utilizaba funciones de otras URLS cuales no le correspondían y funciones tipo DELETE, PUT siendo la url específicamente para GET
Se arreglo el problema, con ayuda de códigos que hacen API y enseñan como montar un API en Java eclipse, entendiendo así como funcionan las Urls del API y GET...etc.
* 16/11/2019

Se inicio a implementar el grafo al API, cambiando la clase persona por un grafo con GraphNode y Edges, para luego poder graficarlo en la web con sigma JS y se empezo a modificar el API para que funcione correctamente con el grafo

* 18/11/2019

Se añadió los errores de búsqueda para grafos con ID invalido y también para los Nodos y edges con ID invalido o que el ID no exista, esto para evitar que las funciones tengan error al buscar con un ID que no existe dentro de las funciones GET,PUT,DELETE.}
Se encontro un error donde no se puede añadir un nuevo grafo desde postman (con el formato JSON) debido a como esta creado Graph, GraphNode, Edge, ya que primero se tienen que crear los GraphNodes para poder enlazar los Edge y luego utilizar un metodo de Graph para poder añadir los nodos y que el grafo no se encuentre vacío

